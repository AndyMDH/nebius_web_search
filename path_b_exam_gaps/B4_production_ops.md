# B4 — Production operations and reliability (exam domain 4, ~25%)

> **Source:** the Tavily docs, which the exam page recommends. Sections marked *(also in the course)* repeat a course lesson. All other sections are **not in the course module**.

A prototype calls Tavily ten times a day. A production agent calls it ten thousand times, from many workers, with a real budget. This domain tests what changes at that scale: authentication, credits, cost forecasts, rate limits and key safety. The course covers only the first step (lesson A2: get a key, keep it in `.env`). This file starts from zero.

## Glossary

| Term | Meaning |
|---|---|
| API key | Your secret Tavily credential. It starts with `tvly-`. |
| Bearer token | The HTTP header form of the key: `Authorization: Bearer tvly-...`. |
| Rate limit | The maximum requests per minute (RPM) that Tavily accepts. |
| RPM | Requests per minute. |
| HTTP 429 | "Too Many Requests". You went over the rate limit. |
| `Retry-After` | A response header that says how many seconds to wait before a retry. |
| Exponential backoff | Wait 1 s, then 2 s, then 4 s, and so on, between retries. |
| Concurrency | How many requests are in flight at the same time. |
| Plan limit | The credits your plan allows each month. |
| Pay-as-you-go (PAYG) | Billing per credit after the plan limit is used up. |
| Key rotation | Replace a key with a new one on a schedule. |
| Project ID | A tag on requests to track usage per project under one key. |

## §1 Authentication *(key setup is in the course: lesson A2)*

Every REST call sends the key as a Bearer token:

```bash
curl -X POST https://api.tavily.com/search \
  -H "Authorization: Bearer $TAVILY_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "latest AI news", "max_results": 3}'
```

In Python, read the key from the environment. Never write it in the code:

```python
import os
from tavily import TavilyClient

client = TavilyClient(api_key=os.environ["TAVILY_API_KEY"])
```

A missing, wrong or revoked key returns **HTTP 401 Unauthorized**.

**Keyless access** lets you try Search and Extract with no key. You send the header `X-Tavily-Access-Mode: keyless`. It is free but has its own rate limits. Map, Crawl and Research always need a key. If a request sends both the keyless header and a valid key, the key wins.

> **Quick check:** A new service gets 401 on every call, but the key works on your laptop. Name two likely causes.

<details>
<summary>Answer</summary>

The service does not receive the key (for example the `TAVILY_API_KEY` environment variable is not set in the deployment), or it has an old key that was revoked during a rotation. 401 means a missing, invalid or expired key.

</details>

## §2 Rate limits and HTTP 429

Example: your agent runs 300 searches in parallel on the free plan. The free plan allows 100 RPM. About 200 calls come back with **429 Too Many Requests**.

Four facts decide the right answer:

1. **The limit is per organization** (or per user for a personal account). **All keys in the organization share one limit.** A second key does not give you more capacity.
2. Each request counts once, whatever its parameters. An `advanced` search and a `basic` search both count as one request.
3. `/crawl` and `/map` have their own lower limit of **100 RPM** on every plan. `/research` has 20 RPM.
4. The 429 response can include a `Retry-After` header. Wait that many seconds.

| Plan | RPM |
|---|---|
| Researcher (free) | 100 |
| Pay-as-you-go enabled, Project, Bootstrap, Startup | 1,000 |
| Growth, Scale | 1,500 |

So the correct handling of 429 is:

- If `Retry-After` is present, wait that long.
- Otherwise retry with exponential backoff.
- Cap concurrency so that you stay under the limit.
- Retry only the failed calls. Do not let one 429 fail the whole batch.
- Use the HTTP status and header, not the error message text. The text can change.

Tavily's formula for the concurrency cap:

```
concurrency ≈ (RPM / 60) × average latency in seconds
```

Worked example: 100 RPM and 3 seconds average latency → (100 / 60) × 3 ≈ **5** requests in flight. Start there and tune while you watch the 429 rate.

```python
import asyncio
from tavily import AsyncTavilyClient

client = AsyncTavilyClient(api_key=os.environ["TAVILY_API_KEY"])
sem = asyncio.Semaphore(5)  # concurrency cap from the formula

async def search_one(query):
    async with sem:
        for attempt in range(5):
            try:
                return {"query": query, "ok": True, "data": await client.search(query)}
            except Exception as error:
                if attempt == 4:
                    return {"query": query, "ok": False, "error": str(error)}
                await asyncio.sleep(2 ** attempt)  # 1, 2, 4, 8 seconds
```

> **Quick check:** A teammate says "We hit 429. Let us create three more API keys and round-robin them." Why does that not work?

<details>
<summary>Answer</summary>

The rate limit is per organization, and all keys in the organization share it. More keys give the same total RPM. The fix is backoff, a concurrency cap, or a plan with a higher RPM.

</details>

## §3 The other HTTP errors

Each status code needs a different reaction. The key question: **does a retry help?**

| Code | Meaning | Retry? | Action |
|---|---|---|---|
| 400 | Bad request (invalid parameter, for example `include_domains_mode` without `include_domains`) | No | Fix the request |
| 401 | Missing or invalid API key | No | Fix the key |
| 429 | Too many requests | **Yes**, after a wait | `Retry-After`, backoff, lower concurrency |
| 432 | Plan's usage limit exceeded | No | Upgrade the plan |
| 433 | Pay-as-you-go limit exceeded | No | Raise the PAYG limit in the dashboard |
| 434 | Flex tier capacity exceeded (free plans with `max_age_hours`, under heavy load) | Yes, shortly | Retry, or remove `max_age_hours` to use the cache |
| 500 | Tavily server error | Yes, after a few minutes | Contact support if it continues, with the `request_id` |

```mermaid
flowchart TD
    A[Tavily call fails] --> B{Status code}
    B -- 429 --> R[Wait Retry-After, then backoff]
    B -- 434 or 500 --> S[Retry shortly]
    B -- 400 --> F[Fix the request]
    B -- 401 --> K[Fix the key]
    B -- 432 or 433 --> P[Plan or PAYG limit]
```

> **Quick check:** Your retry loop retries every error five times. One night the account runs out of plan credits. What goes wrong, and what is the fix?

<details>
<summary>Answer</summary>

The calls return 432, and a retry cannot fix a used-up plan. The loop wastes time and floods the logs. Retry only 429, 434 and 5xx. Fail fast on 400, 401, 432 and 433, and alert someone.

</details>

## §4 Credits: what each call costs

| Operation | Cost |
|---|---|
| Search `ultra-fast`, `fast`, `basic` | 1 credit |
| Search `advanced` | 2 credits |
| Extract `basic` | 1 credit per 5 successful URLs |
| Extract `advanced` | 2 credits per 5 successful URLs |
| Map | 1 credit per 10 successful pages |
| Map with `instructions` | 2 credits per 10 successful pages |
| Crawl | Map cost + Extract cost |
| Research | `mini`: 4–110 credits, `pro`: 15–250 credits |

Failed extractions and failed map requests cost nothing.

| Plan | Credits per month | Price per month |
|---|---|---|
| Researcher | 1,000 | Free |
| Project | 4,000 | $30 |
| Bootstrap | 15,000 | $100 |
| Startup | 38,000 | $220 |
| Growth | 100,000 | $500 |
| Pay-as-you-go | Per credit | $0.008 per credit |

Monthly credits reset on the **first day of each month**, whatever your billing date. When you use up the plan limit, calls get 432, unless pay-as-you-go is on.

## §5 Monitoring credits and forecasting cost

Three ways to see credit use:

| Tool | What it gives |
|---|---|
| `include_usage=True` on a call | `usage.credits` for that call. Sum it over a batch. |
| `GET /usage` endpoint | Key and account usage. Optional `X-Project-ID` header to scope it to one project. Its own rate limit: 10 requests per 10 minutes. |
| Dashboard | Usage by key and by project |

To track usage per project under one key, set a **Project ID**: `TavilyClient(api_key, project_id="...")` or the `TAVILY_PROJECT` environment variable.

To link the calls of one agent task, pass the same `session_id` on each call. If many end users share one key, also pass a stable `human_id` per user. Tavily hashes human IDs before it stores them.

**Worked forecast.** An agent handles 2,000 user questions per day. Each question runs 2 `basic` searches and 1 `basic` extract of 5 URLs.

| Step | Calculation | Credits |
|---|---|---|
| Searches | 2,000 × 2 × 1 credit | 4,000 per day |
| Extracts | 2,000 × 1 credit (5 URLs = 1 credit) | 2,000 per day |
| Day total | | 6,000 |
| Month total | 6,000 × 30 | 180,000 |

That is more than the Growth plan's 100,000 credits. Options: switch searches that do not need it away from `advanced`, cut the number of searches per question, use Enterprise pricing, or accept pay-as-you-go on top. Then check the RPM: 2,000 questions × 3 calls spread over a day is low, but peaks matter. Size concurrency from the peak, not the average.

**Budget controls:**

- Set `search_depth` explicitly. `auto_parameters` can choose `advanced`.
- Set `limit` on every Crawl and Map.
- Filter by `score` before Extract.
- Use `chunks_per_source` instead of `include_raw_content`.
- Set a PAYG limit in the dashboard. When the limit is reached, calls get 433, so you cannot overspend.

> **Quick check:** Switching all searches in the forecast to `advanced` changes the monthly total to what?

<details>
<summary>Answer</summary>

Searches cost 2 credits each: 2,000 × 2 × 2 = 8,000 per day. Plus 2,000 for extracts = 10,000 per day, so 300,000 per month.

</details>

## §6 Key rotation and secret handling

**Rules:**

- Never hardcode keys. Use environment variables or a secrets manager.
- Never put a key in client-side code (browser JavaScript, mobile app). Call Tavily from your backend.
- Rotate keys periodically. Tavily suggests every 90 days as an example.

**Rotate without downtime** — the order matters:

1. Create the new key. Keep the old one active.
2. Deploy the application with the new key.
3. Verify that the application works with the new key.
4. Revoke the old key.

**If a key leaks** (public repo, screenshot, client-side code):

1. Log in to the Tavily dashboard.
2. Revoke the leaked key immediately.
3. Create a new key.
4. Update every environment and secret store.
5. Contact support@tavily.com if you saw unusual usage.

> **Quick check:** During a rotation, a teammate revokes the old key first, then deploys the new one. What happens between the two steps?

<details>
<summary>Answer</summary>

Every call gets 401 until the deploy finishes, so the service is down. The safe order is create new, deploy, verify, then revoke old.

</details>

> **Teach it back:** Explain to Claude in two or three sentences how you handle a 429 compared with a 432, and why extra API keys do not raise your rate limit.

Next: take the practice exam (`../practice_exam.md`).
