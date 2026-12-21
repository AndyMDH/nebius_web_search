# Reference — Tavily facts for lookup

Lookup tables only. The numbered files teach the ideas. All facts come from the Tavily docs, read on 2026-12-21. Sources are at the end.

## Endpoints

| Endpoint | Method | Needs key | Keyless | Own RPM limit |
|---|---|---|---|---|
| `/search` | POST | Yes (or keyless) | Yes | Plan limit |
| `/extract` | POST | Yes (or keyless) | Yes | Plan limit |
| `/map` | POST | Yes | No | 100 |
| `/crawl` | POST | Yes | No | 100 |
| `/research` | POST | Yes | No | 20 |
| `/usage` | GET | Yes | No | 10 per 10 min |

Base URL: `https://api.tavily.com`. Header: `Authorization: Bearer tvly-...`.

## Search parameters

| Parameter | Default | Values / range | Note |
|---|---|---|---|
| `query` | required | string | Keep under 1,500 characters |
| `search_depth` | `basic` | `ultra-fast`, `fast`, `basic`, `advanced` | `advanced` = 2 credits |
| `chunks_per_source` | 3 | 1–3 | ~500 chars for basic/fast, ~800 for advanced. Not for `ultra-fast` |
| `max_results` | 10 | 0–20 | |
| `topic` | `general` | `general`, `news`, `finance` | `news` turns on `published_date` |
| `time_range` | none | `day`, `week`, `month`, `year` (`d`, `w`, `m`, `y`) | By publish date |
| `start_date`, `end_date` | none | `YYYY-MM-DD` | By publish date |
| `include_published_date` | false | bool | Beta |
| `filter_by_published_date` | false | bool | Also drops results with no date |
| `max_age_hours` | none | -1 to 720 | 0 = always live, -1 = never live. No extra credits |
| `include_answer` | false | `true`/`basic`, `advanced` | LLM answer |
| `include_raw_content` | false | `true`/`markdown`, `text` | Full page text |
| `include_images` | false | bool | |
| `include_image_descriptions` | false | bool | Needs `include_images` |
| `include_favicon` | false | bool | |
| `include_domains` | [] | max 300 | |
| `exclude_domains` | [] | max 150 | |
| `include_domains_mode` | `restrict` | `restrict`, `prefer` | 400 without `include_domains` |
| `country` | none | country name | Only with `topic="general"` |
| `language` | none | ISO 639-1 or English name | Boost only |
| `filter_by_language` | false | bool | 400 without `language` |
| `auto_parameters` | false | bool | Can choose `advanced` (2 credits). Never sets `include_answer`, `include_raw_content`, `max_results` |
| `exact_match` | false | bool | Quote the phrase in the query |
| `safe_search` | false | bool | Not for `fast`, `ultra-fast` |
| `include_usage` | false | bool | Adds `usage.credits` |
| `timeout` (Python SDK) | 60 | seconds | |

Search response: `query`, `answer`, `images`, `results[]` (`title`, `url`, `content`, `score`, `raw_content`, `favicon`, `images`, `published_date`), `response_time`, `auto_parameters`, `usage`, `request_id`.

## Extract parameters

| Parameter | Default | Values / range | Note |
|---|---|---|---|
| `urls` | required | 1–20 URLs | |
| `query` | none | string | Reranks chunks |
| `chunks_per_source` | 3 | 1–5 | Only with `query` |
| `extract_depth` | `basic` | `basic`, `advanced` | Advanced: tables, embedded content, higher success |
| `format` | `markdown` | `markdown`, `text` | |
| `timeout` | 10 s basic, 30 s advanced | 1–60 s | |
| `include_images`, `include_favicon`, `include_published_date`, `include_usage` | false | bool | |

Extract response: `results[]` (`url`, `raw_content`, `images`, `favicon`), `failed_results[]` (`url`, `error`), `response_time`, `usage`, `request_id`. HTTP 200 even if all URLs fail. Order not guaranteed.

## Map and Crawl parameters

| Parameter | Default | Range | Map | Crawl |
|---|---|---|---|---|
| `url` | required | | ✓ | ✓ |
| `instructions` | none | string | ✓ (2 credits / 10 pages) | ✓ |
| `max_depth` | 1 | 1–5 | ✓ | ✓ |
| `max_breadth` | 20 | 1–500 | ✓ | ✓ |
| `limit` | 50 | ≥ 1 | ✓ | ✓ |
| `select_paths`, `exclude_paths` | none | regex list | ✓ | ✓ |
| `select_domains`, `exclude_domains` | none | regex list | ✓ | ✓ |
| `allow_external` | true | bool | ✓ | ✓ |
| `timeout` | 150 | 10–150 s | ✓ | ✓ |
| `chunks_per_source` | 3 | 1–5, only with `instructions` | | ✓ |
| `extract_depth` | `basic` | `basic`, `advanced` | | ✓ |
| `format` | `markdown` | `markdown`, `text` | | ✓ |
| `include_images`, `include_favicon` | false | bool | | ✓ |

Map response: `base_url`, `results` (list of URL strings), `response_time`, `usage`, `request_id`. Crawl response: same, but `results` holds objects with `url`, `raw_content`, `favicon`.

## Credits

| Operation | Cost |
|---|---|
| Search basic / fast / ultra-fast | 1 |
| Search advanced | 2 |
| Extract basic | 1 per 5 successful URLs |
| Extract advanced | 2 per 5 successful URLs |
| Map | 1 per 10 successful pages |
| Map with instructions | 2 per 10 successful pages |
| Crawl | Map cost + Extract cost (10 pages basic = 3, advanced = 5) |
| Research mini | 4–110 |
| Research pro | 15–250 |

| Plan | Credits / month | Price / month | Per credit | RPM |
|---|---|---|---|---|
| Researcher | 1,000 | Free | — | 100 |
| Project | 4,000 | $30 | $0.0075 | 1,000 |
| Bootstrap | 15,000 | $100 | $0.0067 | 1,000 |
| Startup | 38,000 | $220 | $0.0058 | 1,000 |
| Growth | 100,000 | $500 | $0.005 | 1,500 |
| Pay-as-you-go | per use | — | $0.008 | 1,000 |
| Enterprise | custom | custom | custom | custom |

Credits reset on the first day of each month.

## HTTP status codes

| Code | Meaning | Retry |
|---|---|---|
| 400 | Bad request | No |
| 401 | Missing or invalid key | No |
| 429 | Rate limit, see `Retry-After` | Yes, with backoff |
| 432 | Plan usage limit exceeded | No |
| 433 | Pay-as-you-go limit exceeded | No |
| 434 | Flex tier capacity exceeded (`max_age_hours` on free plans) | Yes, shortly |
| 500 | Server error | Yes, later |

## Headers and SDK options

| Item | Use |
|---|---|
| `Authorization: Bearer tvly-...` | Authentication |
| `X-Tavily-Access-Mode: keyless` | Keyless Search and Extract |
| `X-Session-Id` / `session_id=` | Link calls of one task |
| `X-Human-Id` / `human_id=` | Per end user, hashed by Tavily |
| `X-Project-ID` / `project_id=` / `TAVILY_PROJECT` | Usage per project |
| `TAVILY_API_KEY` | Standard environment variable |
| `TAVILY_HTTP_PROXY`, `TAVILY_HTTPS_PROXY` | Proxy for the Python SDK |
| `AsyncTavilyClient` | Async client for parallel calls |
| `TavilyHybridClient` | Blended web + database search (`max_local`, `max_foreign`, `save_foreign`) |

## MCP

| Item | Value |
|---|---|
| Remote server | `https://mcp.tavily.com/mcp/` |
| Tools | `tavily_search`, `tavily_extract`, `tavily_crawl`, `tavily_map`, `tavily_research` |
| Auth | OAuth (default, uses `mcp_auth_default` key), `?tavilyApiKey=`, `Authorization` header, keyless header |
| stdio bridge | `npx -y mcp-remote https://mcp.tavily.com/mcp/` |
| Defaults | `DEFAULT_PARAMETERS` header with JSON |
| Reset OAuth | `rm -rf ~/.mcp-auth` |

## Sources

- [Nebius exam guide v4](https://assets.nebius.com/assets/d98eeee0-5901-40e0-b18c-094697c2b1e0/Exam_Guide_Agentic_Web%20Search_Certification_v4.pdf)
- [Tavily blog: certification launch](https://www.tavily.com/blog/the-new-tavily-agentic-web-search-certification-is-live)
- [Search API reference](https://docs.tavily.com/documentation/api-reference/endpoint/search)
- [Extract API reference](https://docs.tavily.com/documentation/api-reference/endpoint/extract)
- [Map API reference](https://docs.tavily.com/documentation/api-reference/endpoint/map)
- [Crawl API reference](https://docs.tavily.com/documentation/api-reference/endpoint/crawl)
- [Usage endpoint](https://docs.tavily.com/documentation/api-reference/endpoint/usage)
- [Credits and pricing](https://docs.tavily.com/documentation/api-credits)
- [Rate limits](https://docs.tavily.com/documentation/rate-limits)
- [HTTP error codes](https://help.tavily.com/articles/8645538886-understanding-http-errors)
- [Best practices: Search](https://docs.tavily.com/documentation/best-practices/best-practices-search)
- [Best practices: Extract](https://docs.tavily.com/documentation/best-practices/best-practices-extract)
- [Best practices: Crawl](https://docs.tavily.com/documentation/best-practices/best-practices-crawl)
- [API key management](https://docs.tavily.com/documentation/best-practices/api-key-management)
- [MCP server](https://docs.tavily.com/documentation/mcp)
- [Keyless access](https://docs.tavily.com/documentation/keyless)
- [Python SDK reference](https://docs.tavily.com/sdk/python/reference)
- [LangChain integration](https://docs.tavily.com/documentation/integrations/langchain)
- [FAQ](https://docs.tavily.com/faq/faq)
