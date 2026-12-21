# Nebius Agentic Web Search — study guide

Study material for the **Nebius Agentic Web Search** certification. The guide follows two learning paths:

- **Path A: the course.** The four lessons of Module 2 "Agentic Web Search" in the Nebius Academy × NVIDIA *Agentic AI* course. Written only from the lesson videos, the lesson pages and the module notebook.
- **Path B: exam gaps.** Exam topics that the course module does not cover. Written from the Tavily docs, which the exam page recommends.

## The exam

| Fact | Value |
|---|---|
| Questions | 20–30 multiple choice (Tavily's blog says 24), one correct answer and three distractors |
| Time | 60 minutes |
| Delivery | Remote, AI-assisted proctoring, secure browser |
| Badge | Credly badge, valid 3 years |
| Bonus | 5,000 Tavily credits when you pass |
| Difficulty | Tavily calls it "designed to be challenging" |
| Pass score | Not published |

## Reading order (about 3.5 hours)

| Step | File | Path | Time |
|---|---|---|---|
| 1 | `path_a_course/A1_intro_to_web_search.md` | Course lesson 1 | 10 min |
| 2 | `path_a_course/A2_exploring_tavily_platform.md` | Course lesson 2 | 10 min |
| 3 | `path_a_course/A3_search_and_extract_as_tools.md` | Course lesson 3 | 20 min |
| 4 | `path_a_course/A4_agentic_search_loop.md` | Course lesson 4 | 25 min |
| 5 | `path_b_exam_gaps/B1_foundations.md` | Exam domain 1 | 20 min |
| 6 | `path_b_exam_gaps/B2_search_and_extract.md` | Exam domain 2 | 40 min |
| 7 | `path_b_exam_gaps/B3_map_crawl_mcp.md` | Exam domain 3 | 30 min |
| 8 | `path_b_exam_gaps/B4_production_ops.md` | Exam domain 4 | 30 min |
| 9 | `practice_exam.md` | All | 40 min |
| 10 | `reference_tavily.md` — reread the rows for every question that you missed | Lookup | 15 min |

If you have time, also watch the four lesson videos and run the module notebook. Path A follows them closely.

## Coverage: exam topic → where it is taught

The exam topics come from the Nebius exam guide (v4).

| Exam domain | Exam topic | Course (Path A) | Exam gaps (Path B) |
|---|---|---|---|
| 1. Foundations (~15%) | Real-time web search fundamentals | A1 | B1 §1 |
| | Crawl, search and extract operations | A1, A3 (Search, Extract only) | B1 §2 |
| | Source relevance, recency, credibility | A3 (`score`, `time_range`) | B1 §3 |
| | Agent tool selection | A4 §1, §5 | B1 §2, §4 |
| | Blended RAG pipelines | — | B1 §5 |
| 2. Search and Extract (~35%) | Search parameters | A3 §1 (7 parameters) | B2 §2, §3 |
| | Extract + Search pipelines | A1 §3, A3 §3 | B2 §6 |
| | Reading response fields | A3 §2, §3 | B2 §1 |
| | Failed extraction, partial results | A3 §3, §4 (`failed_results`) | B2 §5 |
| 3. Crawl, Map, integrations (~25%) | Map | A4 §5 (one line) | B3 §1 |
| | Crawl parameters, scope and depth | A4 §5 (one line) | B3 §2, §3 |
| | MCP server | A4 §5 (when to use MCP) | B3 §4 |
| | Endpoint selection | A4 §5 | B1 §2 |
| | Error recovery around Tavily calls | A3 §4 | B3 §6 |
| 4. Production (~25%) | API key authentication | A2 | B4 §1 |
| | Credit use, budgets, forecasts | A2 §3 | B4 §4, §5 |
| | HTTP 429 handling | — | B4 §2, §3 |
| | Key rotation, secret handling | A2 §2 | B4 §6 |

The main finding: the course module teaches Search, Extract and the agent loop. Map, Crawl, MCP setup, rate limits, error codes and key rotation come only from the Tavily docs, so Path B is not optional.

## Sources

| Path | Sources |
|---|---|
| A | The Module 2 lesson pages and videos on academy.nebius.com (read 2026-12-21), the notebook `module-2/web_search_tools.ipynb` in [Nebius-Academy/ai-agents-nv-notebooks](https://github.com/Nebius-Academy/ai-agents-nv-notebooks), and [docs.tavily.com/agents](https://docs.tavily.com/agents) (the lesson 4 resource) |
| B | The Tavily docs pages listed in `reference_tavily.md` |
| Exam | [Nebius exam guide v4](https://assets.nebius.com/assets/d98eeee0-5901-40e0-b18c-094697c2b1e0/Exam_Guide_Agentic_Web%20Search_Certification_v4.pdf), [Tavily launch blog](https://www.tavily.com/blog/the-new-tavily-agentic-web-search-certification-is-live) |

## A warning about changes

Tavily changes its API often, and the course notebook and the docs differ in small ways. For example, the notebook says that `include_raw_content` returns "raw HTML", while the API reference says that it returns cleaned, parsed content. Where they differ, this guide follows the API reference and says so.

## Attribution

Code excerpts in Path A come from [Nebius-Academy/ai-agents-nv-notebooks](https://github.com/Nebius-Academy/ai-agents-nv-notebooks), MIT License, Copyright (c) 2026 Nebius Academy. The lesson summaries are my own notes, not transcripts. This is an unofficial study guide, not made by Nebius or Tavily.
