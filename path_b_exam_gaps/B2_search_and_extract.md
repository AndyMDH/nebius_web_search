# B2 — Tavily Search and Extract (exam domain 2, ~35%)

> **Source:** the Tavily docs, which the exam page recommends. Sections marked *(also in the course)* repeat a course lesson. All other sections are **not in the course module**.

This is the biggest domain: about 8 of the 24 questions. The questions are concrete: "which parameter fixes this?", "what does this field contain?", "what happens when a URL fails?". Learn the parameter names and their effects. The exact ranges are in the reference file.

## Glossary

| Term | Meaning |
|---|---|
| `search_depth` | Speed versus relevance setting for Search. Also sets the cost. |
| `chunks_per_source` | Maximum number of chunks returned per source. |
| `max_results` | Maximum number of results from Search. |
| `topic` | Search category: `general`, `news` or `finance`. |
| `include_answer` | Adds an LLM-written answer to the Search response. |
| `include_raw_content` | Adds the full cleaned page text to each Search result. |
| `auto_parameters` | Tavily picks Search parameters from the query. |
| `exact_match` | Only return results that contain a quoted phrase exactly. |
| `extract_depth` | `basic` or `advanced` extraction for Extract and Crawl. |
| `failed_results` | The list of URLs that Extract could not process, with an error for each. |
| Partial result | A response where some URLs succeeded and some failed. |

## §1 A Search call, line by line *(basics in the course: lesson A3)*

Here is the plain idea first: "find up to 5 recent news pages about the ECB, and give me the best snippets from each."

```python
from tavily import TavilyClient

client = TavilyClient(api_key=os.environ["TAVILY_API_KEY"])

response = client.search(
    query="ECB interest rate decision",  # short and focused
    topic="news",                         # news sources, adds published_date
    time_range="week",                    # published in the last week
    search_depth="basic",                 # 1 credit
    max_results=5,                        # up to 5 sources
    chunks_per_source=3,                  # up to 3 snippets per source
    include_usage=True,                   # report credits used
)
```

What comes back (shortened):

```python
{
  "query": "ECB interest rate decision",
  "results": [
    {
      "title": "ECB holds rates ...",
      "url": "https://www.reuters.com/...",
      "content": "<chunk 1> [...] <chunk 2> [...] <chunk 3>",
      "score": 0.83,
      "published_date": "...",
    },
    # ... up to 5 results, sorted by relevance
  ],
  "response_time": 1.4,
  "usage": {"credits": 1},
  "request_id": "123e4567-...",
}
```

Read the response fields like this:

| Field | What you do with it |
|---|---|
| `results[].content` | The best chunks from the page, joined with `[...]`. This goes into the prompt. |
| `results[].score` | Filter or rerank results. |
| `results[].raw_content` | Full page text. Present only with `include_raw_content`. |
| `answer` | LLM answer. Present only with `include_answer`. |
| `usage.credits` | Credits for this call. Present only with `include_usage`. |
| `request_id` | Give it to Tavily support when a call goes wrong. |

> **Quick check:** You set `include_raw_content=True` and `max_results=20`. Your LLM call now fails with a context-length error. Which two parameters do you change first?

<details>
<summary>Answer</summary>

Lower `max_results`, and turn off `include_raw_content` (use `content` with `chunks_per_source` instead). Raw content is the full page for every result, so 20 full pages overflow the context window.

</details>

## §2 `search_depth`: speed, relevance and cost

| Depth | Latency | Relevance | `content` holds | Credits |
|---|---|---|---|---|
| `ultra-fast` | Lowest | Lower | One summary per page | 1 |
| `fast` | Low | Good | Ranked chunks | 1 |
| `basic` (default) | Medium | High | Ranked chunks | 1 |
| `advanced` | Highest | Highest | Ranked chunks | **2** |

Use `advanced` when coverage matters: niche topics, very new pages, questions with several parts, or long detailed queries. Use `basic` as the default. Use `fast` or `ultra-fast` when latency matters most, for example a voice assistant.

Two traps:

- `auto_parameters=True` can switch `search_depth` to `advanced`, so the call costs 2 credits. To control cost, set `search_depth="basic"` yourself. Your explicit values always override the automatic ones.
- `auto_parameters` never sets `include_answer`, `include_raw_content` or `max_results`. You must set those yourself, because they change the response size.

> **Quick check:** Your bill doubled after a teammate turned on `auto_parameters`. Why, and what is the one-line fix?

<details>
<summary>Answer</summary>

`auto_parameters` sometimes chooses `advanced` depth, which costs 2 credits instead of 1. Set `search_depth="basic"` explicitly. An explicit value overrides the automatic one.

</details>

## §3 Filtering parameters

**Domains.** `include_domains` is a hard filter by default (`include_domains_mode="restrict"`). With `include_domains_mode="prefer"`, Tavily prefers the listed domains but can still return other sites. Use `prefer` when your trusted list might not cover the query, because `restrict` can return nothing. `exclude_domains` removes domains. Setting `include_domains_mode` without `include_domains` returns a 400 error.

**Dates and freshness.** The foundations file covers the two knobs. Two extra details:

- By default, a date filter keeps results that have no detectable publish date. `filter_by_published_date=True` removes them too.
- `max_age_hours=0` always fetches live. `-1` never fetches live. A low value costs no extra credits, but it adds latency and can return fewer than `max_results`.

**Topic.** `news` targets mainstream news and turns on `published_date`. `finance` targets financial sources. `general` is the default.

**Country and language.** `country` boosts results from one country, and works only with `topic="general"`. `language` boosts results in one language. `filter_by_language=True` makes it a strict filter, and requires `language`.

**Exact phrases.** `exact_match=True` with a quoted phrase in the query (`"John Smith" CEO Acme`) returns only pages that contain the phrase. It can return few or no results. Use it for due diligence on a named person or company.

> **Quick check:** You set `include_domains=["sec.gov"]` for a question that sec.gov does not cover. The agent gets zero results. What do you change?

<details>
<summary>Answer</summary>

Set `include_domains_mode="prefer"`. Tavily then prefers sec.gov but can still return other sources, so the result list is not empty.

</details>

## §4 Extract: content from URLs you already have *(basics in the course: lesson A3)*

Plain idea: "here are three URLs, give me the parts about diagnostic accuracy."

```python
response = client.extract(
    urls=[
        "https://example.com/ml-healthcare",
        "https://example.com/ai-diagnostics",
        "https://example.com/blocked-page",
    ],                                 # up to 20 URLs per call
    query="AI diagnostic accuracy",    # rerank chunks by this intent
    chunks_per_source=2,               # only works with query, range 1-5
    extract_depth="basic",             # "advanced" for tables, JS, embedded content
)
```

What comes back:

```python
{
  "results": [
    {"url": "https://example.com/ml-healthcare", "raw_content": "<chunk> [...] <chunk>"},
    {"url": "https://example.com/ai-diagnostics", "raw_content": "<chunk> [...] <chunk>"},
  ],
  "failed_results": [
    {"url": "https://example.com/blocked-page", "error": "..."},
  ],
  "response_time": 2.1,
}
```

Note the field names. In Search, the snippet text is in `content`. In Extract, the text is in `raw_content`.

Key facts:

- **Up to 20 URLs** in one request. Options apply to every URL in the batch.
- `query` reranks the extracted chunks. `chunks_per_source` only works when `query` is set.
- `extract_depth="advanced"` gets tables, embedded content and harder pages, with a higher success rate. It is slower and costs twice as much.
- `format` is `markdown` (default) or `text`.
- `timeout` is 1 to 60 seconds. The defaults are 10 seconds for `basic` and 30 seconds for `advanced`.

> **Quick check:** Extract on a product page returns text, but the spec table is missing. Which parameter do you change?

<details>
<summary>Answer</summary>

Set `extract_depth="advanced"`. Advanced extraction gets tables and embedded content. It costs 2 credits per 5 successful URLs instead of 1.

</details>

## §5 Failed extraction and partial results

This is a favorite exam topic. **HTTP 200 does not mean that every URL worked.** Extract returns 200 when the request was valid, even if some URLs, or all of them, failed. The failures are in `failed_results`, each with a `url` and an `error`. The order of results is not guaranteed, so match by `url`, not by position.

You pay only for successful extractions. A failed URL costs nothing.

A recovery flow for a partial result:

```mermaid
flowchart TD
    A[Extract call] --> B{failed_results empty?}
    B -- Yes --> D[Use results]
    B -- No --> C[Retry failed URLs with advanced depth]
    C --> E{Still failing?}
    E -- No --> D
    E -- Yes --> F[Search for another source]
    F --> D
```

Worked trace with 3 URLs, `basic` depth:

| Step | Input | Output |
|---|---|---|
| 1 | Extract 3 URLs, basic | HTTP 200. 2 in `results`, 1 in `failed_results` (JavaScript-heavy page) |
| 2 | Retry the 1 failed URL with `extract_depth="advanced"` | HTTP 200. 1 in `results` |
| 3 | Merge by `url` | 3 pages of content |

Credits: step 1 has 2 successes, step 2 has 1 success. Billing is per 5 successful URLs, so small batches can show `usage.credits` of 0 until the count reaches 5.

Errors that are not per URL, such as a bad API key or a network failure, raise an exception in the SDK. Handle those separately. The production operations file covers them.

> **Quick check:** Your pipeline checks only `response.status_code == 200` and then reads `results[0]`. Sometimes the LLM gets the wrong page. Name the two bugs.

<details>
<summary>Answer</summary>

First, HTTP 200 can come with failed URLs, so the code must check `failed_results`. Second, result order is not guaranteed, so the code must match results by `url`, not by index.

</details>

## §6 Search → Extract pipeline *(the pattern is in the course: lessons A1 and A3)*

Tavily's recommended flow:

1. Search to find candidate URLs. Split complex topics into sub-queries.
2. Filter by `score`, domain or snippet.
3. Deduplicate the URLs.
4. Extract from the top URLs (at most 20 per call) with `query` and `chunks_per_source`.
5. Check `failed_results` and validate the content.
6. Pass the content to your RAG or agent step.

Why not just `include_raw_content` on Search? It extracts every result, including the weak ones. Search → Extract lets you pay only for the URLs that you choose, and lets you target the chunks with `query`.

> **Quick check:** Search returns 20 results. Ten have `score > 0.5`. How many URLs do you send to Extract, and what is the basic-depth cost if all succeed?

<details>
<summary>Answer</summary>

Send the 10 good URLs. Basic extract costs 1 credit per 5 successful URLs, so 10 successes cost 2 credits. The search itself cost 1 or 2 credits on top.

</details>

> **Teach it back:** Explain to Claude in two or three sentences what an Extract response with HTTP 200 can still contain, and how your code must handle it.

Next: the Map, Crawl and MCP file (`B3_map_crawl_mcp.md`).
