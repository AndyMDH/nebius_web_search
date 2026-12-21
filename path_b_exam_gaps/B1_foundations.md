# B1 — Foundations of agentic web search (exam domain 1, ~15%)

> **Source:** the Tavily docs, which the exam page recommends. Sections marked *(also in the course)* repeat a course lesson. All other sections are **not in the course module**.

An agent with web access must decide three things: when to search, which operation to use, and which results to trust. This domain tests those decisions. It has fewer product details than the other domains, so it is the cheapest 15% of the exam.

## Glossary

| Term | Meaning |
|---|---|
| Agentic web search | An agent decides by itself when and how to use the web, as one tool among others. |
| Search | Find pages that answer a query. Tavily `/search`. |
| Extract | Get clean content from URLs you already have. Tavily `/extract`. |
| Map | List the URLs of a site, without content. Tavily `/map`. |
| Crawl | Walk a site and extract content from each page. Tavily `/crawl`. |
| Research | A Tavily endpoint that runs a multi-step research task and returns a report. |
| Relevance | How well a result matches the query. Tavily gives a `score`. |
| Recency | How new the content is. |
| Credibility | How much you can trust the source. |
| Blended RAG | One pipeline that retrieves from your own data and from the web, then ranks both together. |

## §1 Why agents need real-time search *(also in the course: lesson A1)*

An LLM knows only its training data. Ask it "What did the ECB decide yesterday?" and it can only guess. A real-time search tool gives the agent facts that are newer than the model.

Tavily differs from a classic search API (Google, Bing, SerpAPI). A classic API returns links and short snippets. You must then scrape each page, clean the HTML and cut it to fit the context window. Tavily does those steps for you and returns ranked text that an LLM can read.

Tavily also differs from an "answer engine" API, such as Perplexity Sonar. An answer engine returns a finished answer. Tavily is search-first: it returns sources that you control, and the LLM answer (`include_answer`) is optional.

> **Quick check:** Your agent writes answers that cite sources, and your compliance team must check each source. Why is a search-first API a better fit than an answer engine here?

<details>
<summary>Answer</summary>

A search-first API returns the sources themselves, with URLs and scores. Your agent writes the answer from sources that the compliance team can open and check. An answer engine hides the source selection behind a finished answer.

</details>

## §2 The four operations, and which one to choose *(Search and Extract are in the course. Map, Crawl and Research are not.)*

Example: you build a support agent for a software product.

- A user asks "Is there an outage at GitHub right now?" The agent does not know which page has the answer. → **Search**.
- The user pastes a link and asks "Summarize this page." The agent has the URL. → **Extract**.
- You want to know which pages exist under `docs.example.com`. You need URLs only. → **Map**.
- You want the text of all pages under `docs.example.com/api/` for your RAG index. → **Crawl**.

The general rule: **do you know the URL? Do you need content or only URLs? One page or many?**

```mermaid
flowchart TD
    A[Agent needs web info] --> B{Know the URLs?}
    B -- No --> C{Need a whole site?}
    C -- No --> S[Search]
    C -- Yes --> D{Need page content?}
    D -- No, URLs only --> M[Map]
    D -- Yes --> CR[Crawl]
    B -- Yes --> E[Extract]
```

Two combinations appear often:

| Pattern | When |
|---|---|
| **Search → Extract** | Search finds candidate URLs. You filter them by `score` or domain. Extract gets full content from the best ones only. |
| **Map → Crawl** | Map shows the site structure. You pick path patterns. Crawl reads only those paths. |

A fifth endpoint, **Research**, runs a whole multi-step research task and returns a report. It costs much more (4 to 250 credits per request), so use it only when you want Tavily to do the research loop instead of your agent.

Search can also return full page text with `include_raw_content`. That is one call, good for prototypes. Search → Extract gives you control over which URLs you pay to extract.

> **Quick check:** An agent must compare the pricing pages of three competitors. It has the three URLs. Which operation fits, and why not Crawl?

<details>
<summary>Answer</summary>

Extract. The agent knows the exact URLs and needs only those pages. Crawl starts at a root URL and follows links, so it reads and bills pages that the agent does not need.

</details>

## §3 Relevance, recency and credibility

Each Tavily result has a `score`. A higher score means more relevant to the query. There is no universal threshold. The Tavily docs use examples such as `score > 0.5` or `score > 0.7`, and you tune the number for your use case.

**Recency has two separate knobs.** This is the most tested idea in this domain.

| Knob | What it checks | Use it for |
|---|---|---|
| `time_range`, `start_date`, `end_date` | When the page was **published** | News, announcements, "what happened last week" |
| `max_age_hours` | How old Tavily's **cached copy** is | Pages that change in place: prices, weather, scores, status pages |

Example: a weather forecast page was published in 2019 and updates every hour. A `time_range="day"` filter drops it, because its publish date is old. `max_age_hours=1` keeps it and makes sure that the copy is fresh.

**Credibility** is your decision, not Tavily's. The main tools:

- `include_domains` limits or prefers trusted sources.
- `exclude_domains` removes known bad sources.
- `topic="news"` favors mainstream news sources.

> **Quick check:** An agent answers "What is the current price of the iPhone at Best Buy?" Which recency knob do you set, and why not `time_range="day"`?

<details>
<summary>Answer</summary>

Set `max_age_hours` (for example `6`). A product page keeps its old publish date while the price changes. `time_range="day"` filters by publish date, so it drops the page that has the answer.

</details>

## §4 Agent tool selection

An agent gets Tavily as one or more tools. The model then picks a tool for each step. Good tool selection follows the §2 rule, plus three habits from the Tavily docs:

1. **Keep queries short.** The docs say **under 1,500 characters**. Write a search query, not a prompt.
2. **Split complex questions.** "Competitors, financials and news of company ABC" becomes three separate searches.
3. **Search only when needed.** If the answer is stable knowledge, the model needs no search, and you save credits.

> **Quick check:** An agent sends one 3,000-character query that contains the whole user conversation. Results are poor. What are the two fixes?

<details>
<summary>Answer</summary>

Shorten the query to the real information need, under 1,500 characters. If the need has several parts, split it into several focused searches.

</details>

## §5 Blended RAG

A blended (hybrid) RAG pipeline retrieves from two places: your own data and the live web. It then ranks all results together, so the LLM gets the best context from both.

Example: an HR bot answers "What is the new Dutch minimum wage?" The internal policy database has last year's number. A web search finds the government's new number. The pipeline ranks both, and the newer, more relevant source wins.

Tavily has a client for this in its Python SDK: `TavilyHybridClient`. It searches a database collection (the docs use MongoDB) and the web, and reranks the merged results (Cohere Rerank by default). Its main options:

| Option | Effect |
|---|---|
| `max_local` | How many results come from your database |
| `max_foreign` | How many results come from the web |
| `save_foreign` | Store web results in your database for next time |

> **Quick check:** Your bot keeps returning a stale internal answer when the web has a newer one. Which part of a blended pipeline is the likely cause?

<details>
<summary>Answer</summary>

The ranking step. Both sources were retrieved, but the ranker put the internal result first. Fix the ranking (or the number of web results), not the search call.

</details>

> **Teach it back:** Explain to Claude in two or three sentences how an agent chooses between Search, Extract, Map and Crawl, and when it uses `max_age_hours` instead of `time_range`.

Next: the Search and Extract file (`B2_search_and_extract.md`).
