# Practice exam — 24 questions, 60 minutes

This exam has the same format as the real one: one correct answer and three distractors per question. The domain mix follows the exam guide: 4 questions on foundations, 8 on Search and Extract, 6 on Map, Crawl and integrations, 6 on production operations.

Each answer names its source: a course lesson (Path A) or a Path B file. Questions with only a Path B source test material that the course module does not cover.

Set a 60-minute timer. Answer all questions before you open any answer. Mark the questions that you guessed.

## Domain 1 — Foundations

**Q1.** A user asks your agent, "Summarize the article at this link," and pastes one URL. Which Tavily operation fits best?

- A. Search with the URL as the query
- B. Extract with the URL
- C. Crawl with the URL as the root
- D. Map with the URL as the root

<details>
<summary>Answer</summary>

**Answer: B**

The agent already knows the exact URL and needs that page only, so Extract fits. Crawl and Map start a site walk, and Search looks for unknown pages. Source: course lesson A1 §3, and Path B B1 §2.

</details>

**Q2.** An agent must report the current status of a cloud provider's status page. Results with `time_range="day"` miss the page. What is the best fix?

- A. Set `topic="news"`
- B. Raise `max_results` to 20
- C. Set `filter_by_published_date=True`
- D. Remove `time_range` and set a low `max_age_hours`

<details>
<summary>Answer</summary>

**Answer: D**

A status page has an old publish date and updates in place. `time_range` filters by publish date, so it drops the page. `max_age_hours` controls how fresh Tavily's copy is. Source: Path B B1 §3 (Tavily docs, not in the course).

</details>

**Q3.** What is the main difference between Tavily Search and a classic search API such as SerpAPI?

- A. Tavily returns cleaned, ranked page content that an LLM can use directly
- B. Tavily returns only an LLM-written answer, without sources
- C. Tavily only searches news sites
- D. Tavily needs no API key for any endpoint

<details>
<summary>Answer</summary>

**Answer: A**

A classic API returns links and short snippets, and you scrape the pages yourself. Tavily returns ranked, cleaned content. The LLM answer is optional, and Map and Crawl need a key. Source: Path B B1 §1 (Tavily docs, not in the course).

</details>

**Q4.** In a blended RAG pipeline with `TavilyHybridClient`, which option controls how many results come from the web?

- A. `max_results`
- B. `max_local`
- C. `max_foreign`
- D. `save_foreign`

<details>
<summary>Answer</summary>

**Answer: C**

`max_foreign` sets the number of web results. `max_local` sets the number from your database. `save_foreign` stores web results in your database. Source: Path B B1 §5 (Tavily docs, not in the course).

</details>

## Domain 2 — Search and Extract

**Q5.** Which `search_depth` costs 2 credits per request?

- A. `basic`
- B. `fast`
- C. `advanced`
- D. `ultra-fast`

<details>
<summary>Answer</summary>

**Answer: C**

Only `advanced` costs 2 credits. `ultra-fast`, `fast` and `basic` cost 1 credit. Source: course lesson A2 §3, and Path B B2 §2.

</details>

**Q6.** You turn on `auto_parameters=True` and want to keep every search at 1 credit. What do you do?

- A. Also set `search_depth="basic"` explicitly
- B. Set `max_results=5`
- C. Set `include_answer=False`
- D. Nothing, because `auto_parameters` never changes the cost

<details>
<summary>Answer</summary>

**Answer: A**

`auto_parameters` can choose `advanced`, which costs 2 credits. An explicit value overrides the automatic one. Source: Path B B2 §2 (Tavily docs, not in the course).

</details>

**Q7.** You set `include_domains=["who.int", "cdc.gov"]`. For some queries the agent gets zero results. You want those domains first, but not an empty list. What do you set?

- A. `exclude_domains=[]`
- B. `exact_match=True`
- C. `topic="general"`
- D. `include_domains_mode="prefer"`

<details>
<summary>Answer</summary>

**Answer: D**

The default mode `restrict` makes `include_domains` a hard filter. `prefer` favors the listed domains but still allows other results. Source: Path B B2 §3 (Tavily docs, not in the course).

</details>

**Q8.** An Extract call with 5 URLs returns HTTP 200. What must your code check next?

- A. Nothing, because HTTP 200 means all URLs succeeded
- B. The `failed_results` list, for URLs that could not be processed
- C. The `answer` field
- D. The `Retry-After` header

<details>
<summary>Answer</summary>

**Answer: B**

Extract returns 200 even when some or all URLs fail. Failures are in `failed_results`, each with a `url` and an `error`. Source: course lesson A3 §3, and Path B B2 §5.

</details>

**Q9.** In an Extract call, when does `chunks_per_source` take effect?

- A. Only when `query` is set
- B. Only when `extract_depth="advanced"`
- C. Always
- D. Only when `format="text"`

<details>
<summary>Answer</summary>

**Answer: A**

In Extract, `chunks_per_source` (1–5) works only with `query`, because the chunks are ranked by that query. Source: course lesson A3 §3, and Path B B2 §4.

</details>

**Q10.** Extract misses the price tables on a set of product pages. Which change is most likely to fix this?

- A. `format="text"`
- B. A longer `query`
- C. `extract_depth="advanced"`
- D. `chunks_per_source=1`

<details>
<summary>Answer</summary>

**Answer: C**

Advanced extraction retrieves tables and embedded content, with a higher success rate. It costs 2 credits per 5 successful URLs instead of 1. Source: course lesson A3 §3, and Path B B2 §4.

</details>

**Q11.** In a Search response, which field holds the ranked snippets from each page?

- A. `results[].raw_content`
- B. `results[].content`
- C. `answer`
- D. `results[].title`

<details>
<summary>Answer</summary>

**Answer: B**

`content` holds the best chunks, joined with `[...]`. `raw_content` is the full page and appears only with `include_raw_content`. Source: course lesson A3 §2, and Path B B2 §1.

</details>

**Q12.** You must find pages that mention "Jane Doe" together with "Acme Corp" exactly as written, for a due-diligence check. Which parameter fits?

- A. `include_answer="advanced"`
- B. `search_depth="ultra-fast"`
- C. `filter_by_language=True`
- D. `exact_match=True` with the names in quotes in the query

<details>
<summary>Answer</summary>

**Answer: D**

`exact_match` returns only results that contain the quoted phrases, without synonyms. It can return few results. Source: Path B B2 §3 (Tavily docs, not in the course).

</details>

## Domain 3 — Map, Crawl and integrations

**Q13.** You need only the list of URLs under a documentation site, to choose pages later. Which endpoint is cheapest and fastest?

- A. Crawl
- B. Search with `include_domains`
- C. Extract
- D. Map

<details>
<summary>Answer</summary>

**Answer: D**

Map returns URLs only, without extraction, so it is faster and cheaper than Crawl. Source: Path B B3 §1 (Tavily docs, not in the course).

</details>

**Q14.** A crawl of 10 pages uses `basic` extraction and no `instructions`. What does it cost?

- A. 1 credit
- B. 3 credits
- C. 5 credits
- D. 10 credits

<details>
<summary>Answer</summary>

**Answer: B**

Crawl cost = mapping cost + extraction cost. Mapping 10 pages = 1 credit. Basic extraction of 10 pages = 2 credits. Total 3. Source: Path B B3 §2 (Tavily docs, not in the course).

</details>

**Q15.** A crawl returns many irrelevant pages and runs very long. Which parameter has the largest effect on crawl time?

- A. `format`
- B. `allow_external`
- C. `max_depth`
- D. `include_favicon`

<details>
<summary>Answer</summary>

**Answer: C**

Each depth level increases crawl time exponentially. Start at `max_depth=1` and raise it only if needed. Source: Path B B3 §3 (Tavily docs, not in the course).

</details>

**Q16.** Your crawl must read only pages under `/docs/` on a site. Which parameter do you use?

- A. `select_paths=["/docs/.*"]`
- B. `include_domains=["/docs/"]`
- C. `instructions="/docs/"`
- D. `max_breadth=1`

<details>
<summary>Answer</summary>

**Answer: A**

`select_paths` takes regex patterns on the URL path. `include_domains` is a Search parameter for domains, not paths. Source: Path B B3 §3 (Tavily docs, not in the course).

</details>

**Q17.** Your company's MCP client can only start local stdio servers. How do you connect it to Tavily's remote MCP server?

- A. Use the `mcp-remote` bridge
- B. Use the REST API instead, because MCP needs HTTP
- C. Add `X-Tavily-Access-Mode: keyless`
- D. Set `allow_external=True`

<details>
<summary>Answer</summary>

**Answer: A**

`mcp-remote` runs locally over stdio and forwards to the remote server over HTTP. Source: Path B B3 §4 (Tavily docs, not in the course).

</details>

**Q18.** In the `langchain-tavily` `TavilySearch` tool, which parameter can the agent NOT change when it invokes the tool?

- A. `search_depth`
- B. `time_range`
- C. `include_raw_content`
- D. `include_domains`

<details>
<summary>Answer</summary>

**Answer: C**

`include_answer` and `include_raw_content` change the response size, so they are fixed when you create the tool. This protects the context window. Source: Path B B3 §5 (Tavily docs, not in the course).

</details>

## Domain 4 — Production operations

**Q19.** Your batch job gets HTTP 429 responses. One response includes `Retry-After: 30`. What do you do?

- A. Switch to a second API key at once
- B. Wait 30 seconds before you retry, and lower the concurrency
- C. Upgrade the plan, because credits are used up
- D. Retry immediately in a tight loop

<details>
<summary>Answer</summary>

**Answer: B**

429 means too many requests. Wait the `Retry-After` time, use backoff, and cap concurrency. Credits used up is 432, not 429. Source: Path B B4 §2 (Tavily docs, not in the course).

</details>

**Q20.** Your organization has three API keys, on a plan with 1,000 RPM. What is the total search rate limit?

- A. 3,000 RPM
- B. 333 RPM per key
- C. 1,000 RPM per key
- D. 1,000 RPM shared by all three keys

<details>
<summary>Answer</summary>

**Answer: D**

The limit is per organization, and all keys share it. Extra keys do not add capacity. Source: Path B B4 §2 (Tavily docs, not in the course).

</details>

**Q21.** A call returns HTTP 432. What does it mean?

- A. The API key is invalid
- B. Too many requests per minute
- C. The request exceeds the plan's usage limit
- D. The flex tier is over capacity

<details>
<summary>Answer</summary>

**Answer: C**

432 means that the plan's usage limit is exceeded. 401 is an invalid key, 429 is the rate limit, and 434 is flex tier capacity. A retry does not fix 432. Source: Path B B4 §3 (Tavily docs, not in the course).

</details>

**Q22.** What is the correct order to rotate an API key without downtime?

- A. Create the new key, deploy it, verify the service, revoke the old key
- B. Revoke the old key, create the new key, deploy it
- C. Create the new key, revoke the old key, deploy the new key
- D. Deploy the old key again, then create the new key

<details>
<summary>Answer</summary>

**Answer: A**

Keep the old key active until the new one is deployed and verified. Any other order leaves a window of 401 errors. Source: Path B B4 §6 (Tavily docs, not in the course).

</details>

**Q23.** Your plan allows 100 RPM and an average search takes 3 seconds. About how many requests do you run in parallel?

- A. 100
- B. 33
- C. 1
- D. 5

<details>
<summary>Answer</summary>

**Answer: D**

Concurrency ≈ (RPM / 60) × average latency = (100 / 60) × 3 ≈ 5. Source: Path B B4 §2 (Tavily docs, not in the course).

</details>

**Q24.** You want the credit cost of every call in a batch, to forecast monthly spend. What do you add to each call?

- A. `include_answer=True`
- B. `include_usage=True`, then sum `usage.credits`
- C. `auto_parameters=True`
- D. A `request_id` header

<details>
<summary>Answer</summary>

**Answer: B**

`include_usage=True` adds a `usage` object with the credits for that call. Sum it over the batch. `request_id` is for support tickets. Source: Path B B4 §5 (Tavily docs, not in the course).

</details>

## Score

| Score | Meaning |
|---|---|
| 21–24 | Book the exam. |
| 17–20 | Reread the files for the questions that you missed, then book. |
| Under 17 | Reread B2 and B4. Their exam domains are about 60% of the exam. |

Nebius does not publish the pass score.
