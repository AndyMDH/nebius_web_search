# B3 — Map, Crawl and agent integrations (exam domain 3, ~25%)

> **Source:** the Tavily docs, which the exam page recommends. Sections marked *(also in the course)* repeat a course lesson. All other sections are **not in the course module**.

Search and Extract work on single pages. Map and Crawl work on whole sites. The exam tests how you keep a site walk small, fast and cheap, and how you give Tavily to an agent through MCP or a framework.

## Glossary

| Term | Meaning |
|---|---|
| Root URL | The `url` where Map or Crawl starts. |
| `max_depth` | How many link levels away from the root URL the walk can go. |
| `max_breadth` | How many links to follow on each page. |
| `limit` | Total number of pages to process before stopping. |
| `instructions` | A natural-language goal that focuses Map or Crawl on relevant pages. |
| `select_paths` | Regex patterns. Only URLs with a matching path are kept. |
| `exclude_paths` | Regex patterns. URLs with a matching path are skipped. |
| `allow_external` | Whether links to other domains appear in the results. |
| Remote MCP server | Tavily's hosted MCP server at `https://mcp.tavily.com/mcp/`. |
| `mcp-remote` | A bridge that lets a stdio-only MCP client talk to a remote MCP server. |
| `langchain-tavily` | The official LangChain package for Tavily tools. |

## §1 Map: the URLs of a site

Plain idea: "list the Python SDK pages on docs.tavily.com."

```python
response = client.map(
    url="docs.tavily.com",
    instructions="Find all pages about the Python SDK",  # costs 2 credits per 10 pages instead of 1
    max_depth=2,
    limit=50,
)
# response["results"] is a plain list of URL strings:
# ["https://docs.tavily.com/sdk/python/quick-start", "https://docs.tavily.com/sdk/python/reference", ...]
```

Map starts at the root URL and returns URLs only, no content. That makes it faster and cheaper than Crawl. Use it to discover a site's structure, to build a sitemap, or to plan a Crawl.

## §2 Crawl: Map plus Extract

Crawl walks the site like Map, then extracts the content of each page. Each result has a `url` and `raw_content`.

```python
response = client.crawl(
    url="docs.example.com",
    max_depth=1,                    # start small: each level adds time exponentially
    max_breadth=20,                 # links per page
    limit=50,                       # hard cap on pages: always set it
    select_paths=["/api/.*"],       # regex on the path
    exclude_paths=["/api/legacy/.*"],
    instructions="Find authentication docs",
    chunks_per_source=3,            # only works with instructions, range 1-5
    extract_depth="basic",
)
```

The cost of a Crawl is **mapping cost + extraction cost**:

| Crawl of 10 pages | Mapping | Extraction | Total |
|---|---|---|---|
| `basic` extraction | 1 credit (10 pages) | 2 credits (10 ÷ 5) | **3 credits** |
| `advanced` extraction | 1 credit | 4 credits | **5 credits** |
| `basic` + `instructions` | 2 credits | 2 credits | 4 credits |

> **Quick check:** You need only the list of blog post URLs on a site, to pick five to summarize later. Map or Crawl?

<details>
<summary>Answer</summary>

Map. You need URLs only. Crawl also extracts every page, which is slower and costs extraction credits for pages that you then do not use. Extract the five chosen URLs afterwards.

</details>

## §3 Scope and depth constraints

A crawl grows fast. With `max_depth=3` and `max_breadth=100`, the possible pages are 100 + 100² + 100³. The docs say that **each depth level increases crawl time exponentially**. The `limit` parameter is the hard stop.

| Parameter | Default | Range |
|---|---|---|
| `max_depth` | 1 | 1–5 |
| `max_breadth` | 20 | 1–500 |
| `limit` | 50 | 1 and up |
| `timeout` | 150 s | 10–150 s |

How to keep a crawl in scope:

| Need | Tool |
|---|---|
| Only one section of the site | `select_paths=["/docs/.*"]` |
| Skip admin, tags, private pages | `exclude_paths=["/admin/.*"]` |
| Stay on one subdomain | `select_domains=["^docs\\.example\\.com$"]` |
| Skip a subdomain | `exclude_domains=["^ads\\.example\\.com$"]` |
| No links to other sites in the results | `allow_external=False` (default is `True`) |
| Only pages about one topic | `instructions="..."` |

Note: on Map and Crawl, `select_domains` and `exclude_domains` take **regex patterns**. On Search, `include_domains` and `exclude_domains` take plain domain names.

The four common pitfalls from the Tavily docs:

| Pitfall | Effect | Fix |
|---|---|---|
| `max_depth` of 4 or more | Exponential time, irrelevant pages | Start at 1 or 2 |
| No `instructions` | Whole site, context explosion | Add `instructions` |
| No `limit` | Runaway crawl, surprise cost | Always set `limit` |
| Failed pages ignored | Missing data | Check failures, adjust patterns |

Tavily's recommended order is **Map first, then Crawl**: Map shows the structure, you choose path patterns, and Crawl reads only those paths.

> **Quick check:** A crawl of `example.com` with `max_depth=3` times out after 150 seconds and returns pages from `/tag/` and `/author/`. Name two changes.

<details>
<summary>Answer</summary>

Lower `max_depth` to 1 or 2, and add `exclude_paths` for `/tag/.*` and `/author/.*` (or `select_paths` for the section you need). Also set a `limit`. A 150-second timeout is the maximum, so you cannot raise it further.

</details>

## §4 The Tavily MCP server

MCP gives an agent client (Claude Code, Cursor, VS Code, ChatGPT) a set of tools. Tavily runs a **remote MCP server** at `https://mcp.tavily.com/mcp/`. It exposes five tools:

| Tool | Endpoint |
|---|---|
| `tavily_search` | Search |
| `tavily_extract` | Extract |
| `tavily_crawl` | Crawl |
| `tavily_map` | Map |
| `tavily_research` | Research |

Example in Claude Code:

```bash
claude mcp add tavily --transport http https://mcp.tavily.com/mcp/
```

Ways to authenticate:

| Method | How |
|---|---|
| OAuth (default) | The client opens a browser and you sign in. No key in the config. Tavily uses the account's `mcp_auth_default` key and creates it if needed. |
| API key in URL | `https://mcp.tavily.com/mcp/?tavilyApiKey=<key>` |
| API key in header | `Authorization: Bearer <key>` |
| Keyless | Header `X-Tavily-Access-Mode: keyless`. Search and Extract only, rate-limited. |

Other facts:

- A client that supports only local (stdio) servers can use the **`mcp-remote`** bridge: `npx -y mcp-remote https://mcp.tavily.com/mcp/`.
- You can also run the Tavily MCP server locally with your API key.
- A `DEFAULT_PARAMETERS` header with a JSON object sets default parameters for every tool call.
- The server adds `X-Session-Id` to every call in one MCP session. It forwards `X-Human-Id` only if the client sends it.
- To clear stored OAuth credentials, delete `~/.mcp-auth`.

> **Quick check:** Your team's MCP client can only start local stdio servers. How do you connect it to Tavily's remote server?

<details>
<summary>Answer</summary>

Run the `mcp-remote` bridge as the local server: `npx -y mcp-remote https://mcp.tavily.com/mcp/`. The bridge speaks stdio to the client and HTTP to the remote server.

</details>

## §5 Framework integrations

The official LangChain package is **`langchain-tavily`** (`pip install -U langchain-tavily`). It has tools for Search, Extract, Map, Crawl and Research. The old `langchain_community` Tavily tool is deprecated.

```python
from langchain_tavily import TavilySearch

tool = TavilySearch(max_results=5, topic="general")
```

Two details:

- The agent can set some arguments at call time, such as `search_depth`, `time_range` and `include_domains`.
- The agent **cannot** change `include_answer` or `include_raw_content` at call time. They change the response size, so they are fixed when you create the tool. This protects the context window.

Tavily also lists integrations for LlamaIndex, Pydantic AI, Agno, Composio, Dify, Zapier, Make and FlowiseAI. The pattern is always the same: the framework wraps the endpoint as a tool.

## §6 Error recovery around Tavily calls

| Problem | Where it shows | Recovery |
|---|---|---|
| Some URLs fail | `failed_results` in Extract, missing pages in Crawl | Retry with `advanced` depth, or find another source |
| Search returns few or no results | Empty or short `results` | Relax filters: `prefer` mode, wider `time_range`, no `exact_match` |
| Crawl times out | Timeout error | Smaller `max_depth`, `limit`, path filters |
| 429 rate limit | HTTP status | Wait (`Retry-After`), backoff, cap concurrency |
| Bad key, no credits | HTTP 401, 432, 433 | Do not retry. Fix the key or the plan. |

The production operations file explains the HTTP errors.

> **Quick check:** An agent framework lets the model set `include_raw_content=True` on each call. Why does `langchain-tavily` block that?

<details>
<summary>Answer</summary>

Raw content is the full text of every page. If the model can switch it on, one call can overflow the context window. Fixing it at tool creation keeps response size predictable.

</details>

> **Teach it back:** Explain to Claude in two or three sentences how you keep a Crawl small and cheap, and why Tavily recommends Map before Crawl.

Next: the production operations file (`B4_production_ops.md`).
