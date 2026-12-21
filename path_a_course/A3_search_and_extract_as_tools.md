# A3 — Search and Extract as Tools

**Course:** Module 2 "Agentic Web Search", lesson 3. Theory, video plus the module notebook (`module-2/web_search_tools.ipynb`, parts 1 to 3).

**Source of this file:** the lesson video transcript, the lesson page and the notebook. Where the Tavily docs say something more precise, a note marks it.

The lesson's main idea: every tool that an agent uses is just an HTTP call, request in and response out. You build and test the tools **before** any LLM touches them.

## Glossary

| Term | Meaning |
|---|---|
| Endpoint | One HTTP operation, here `POST /search` or `POST /extract`. |
| Bearer header | `Authorization: Bearer <key>`, how each call authenticates. |
| `search_depth` | `basic`/`fast` (1 credit) or `advanced` (2 credits, deeper results). |
| `max_results` | How many results Search returns. |
| `time_range` | Filter by recency: `day`, `week`, `month`, `year`. |
| `include_answer` | Also return Tavily's own LLM-generated answer. |
| `content` | The short, relevant snippet in each Search result. |
| `raw_content` | The full page text returned by Extract. |
| `failed_results` | URLs that Extract could not fetch, with an error reason. |
| Python client | `TavilyClient` from `tavily-python`: same parameters, less boilerplate. |

## §1 Search over raw HTTP

The running question of the module: "What were the advancements in AI this week?"

The first notebook cell calls Search by hand with `requests`. The key goes in a Bearer header:

```python
response = requests.post(
    "https://api.tavily.com/search",
    headers={"Authorization": f"Bearer {os.environ['TAVILY_API_KEY']}"},
    json={
        "query": "advancements in AI this week",
        "search_depth": "advanced",   # deeper results, 2 credits
        "max_results": 5,
        "time_range": "week",         # the question is about this week
        "include_answer": True,       # Tavily's own answer
    },
    timeout=30,
)
```

The parameters that the notebook calls "worth knowing":

| Parameter | Effect (notebook wording) |
|---|---|
| `query` | The search string. Required. In an agent, the model writes it. |
| `search_depth` | `basic`/`fast` = 1 credit, `advanced` = 2 credits, deeper |
| `max_results` | How many results to return |
| `chunks_per_source` | How many snippets per source (1–3) |
| `include_answer` | Also return a one-shot LLM answer |
| `time_range` | `day` / `week` / `month` / `year` |
| `include_raw_content` | Return the page content |

Note: the notebook says that `include_raw_content` returns "raw HTML". The Tavily API reference says it returns the **cleaned and parsed** page content, as markdown or text. If an exam question asks, use the docs wording.

## §2 What Search returns

The lesson tells you to look at the response **structure**, not the exact results, because live results change.

| Field | Content |
|---|---|
| `results` | A ranked list. Each item has `title`, `url`, `content` and `score` (relevance, 0–1). |
| `answer` | Tavily's answer. Present only because `include_answer` was set. |
| `response_time`, `request_id` | Metadata |

The key idea of the lesson: `content` is a **short, relevant snippet**, sized so that an LLM can read it without loading the full page.

> **Quick check:** Why does the lesson tell you to focus on the response structure and not on the exact results?

<details>
<summary>Answer</summary>

The search is live and the question is about "this week", so the results depend on when you run it. The structure (`results` with `title`, `url`, `content`, `score`) stays the same.

</details>

## §3 The Python client and Extract

In practice you use the Python client. Same parameters, same response shape:

```python
from tavily import TavilyClient

tavily_client = TavilyClient(api_key=os.environ["TAVILY_API_KEY"])
data = tavily_client.search(
    "advancements in AI this week",
    search_depth="advanced",
    max_results=5,
    time_range="week",
)
```

Then the **two-step research pattern**: Search to shortlist, Extract to read in full. The notebook extracts the top URL:

```python
extract_data = tavily_client.extract(
    urls=[data["results"][0]["url"]],
    extract_depth="advanced",   # better on JavaScript-heavy pages
    format="markdown",
)
```

| Extract parameter | Effect (notebook wording) |
|---|---|
| `urls` | One URL or a list, max 20 |
| `extract_depth` | `basic` (faster) or `advanced` (better on JS-heavy pages) |
| `format` | `markdown` (default) or `text` |
| `query` | Optional focus string. Reranks chunks toward what is relevant. |
| `chunks_per_source` | With `query`, how many chunks per page (1–5) |

What Extract returns:

| Field | Content |
|---|---|
| `results` | One entry per successful URL, with `url` and `raw_content` (the cleaned page) |
| `failed_results` | URLs that could not be fetched, with an error reason |
| `response_time`, `request_id` | Metadata |

Search gives a short `content` snippet. Extract gives the full article in `raw_content`, much longer and denser.

> **Quick check:** You extract 3 URLs. One site blocks the request. Where does that URL appear in the response?

<details>
<summary>Answer</summary>

In `failed_results`, with an error reason. The two working URLs appear in `results`.

</details>

## §4 A tool is just a function

The last step wraps both endpoints as plain Python functions:

| Function | Input | Returns |
|---|---|---|
| `internet_search(query, search_depth="advanced", max_results=5)` | A query | A compact string of titles, URLs and snippets |
| `extract_content(urls, query=None)` | A list of URLs | The full page text of each URL |

Two details from the notebook code:

- A helper `format_results` flattens search results into a compact, model-friendly string.
- `extract_content` checks for an empty `results` list. It then returns the `failed_results` reason as text, so the model learns why nothing came back.

You test both functions like any other Python code. If they print sensible output, the tools work **before** any model touches them.

## §5 The lesson quiz

> **Quick check:** You want the full text of the three most trustworthy recent reviews of a new laptop. Which workflows work? (More than one can be right.) (1) Search, pick three URLs, then call Extract on them. (2) Search with `include_raw_content`, then pick three results. (3) Call Extract with the laptop's name as the query. (4) Search with `include_answer` and use Tavily's answer.

<details>
<summary>Answer</summary>

Workflows 1 and 2 work. Option 1 is the two-step pattern from this lesson. Option 2 also works, because `include_raw_content` returns full page content with each search result. Option 3 fails, because Extract needs URLs, and its `query` only reranks chunks. Option 4 gives a short generated answer, not the full text of three reviews. (This reasoning uses the lesson facts. I did not open the lesson's own "Show answer".)

</details>

> **Teach it back:** Explain to Claude in two or three sentences the two-step research pattern, and what Search and Extract each return.

Next: the lesson 4 file, The Agentic Search Loop (`A4_agentic_search_loop.md`).
