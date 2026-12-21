# A4 — The Agentic Search Loop

**Course:** Module 2 "Agentic Web Search", lesson 4. Theory, video plus the module notebook (parts 4 to 8).

**Source of this file:** the lesson video transcript, the lesson page, the notebook, and the Tavily "Agents" guide (docs.tavily.com/agents) that the lesson links as its resource.

Lesson 3 built two tested functions. A function in a notebook is not an agent: something has to decide when to call it. This lesson gives that decision to the model and wraps it in a loop.

## Glossary

| Term | Meaning |
|---|---|
| JSON schema | The tool description that the model sees: name, description, parameters. |
| Tool call | The model's request: "run this function with these arguments". |
| Tool message | A message with `role: "tool"` and the result, tied to a `tool_call_id`. |
| `max_steps` | A guard that stops the loop after a fixed number of turns. |
| ReAct-style loop | The model reasons, calls a tool, reads the result, and repeats. |
| OpenAI-compatible API | Token Factory accepts the plain `openai` SDK with a different `base_url`. |

## §1 Describe the tools to the model

The model **never sees the function code**. It sees only a JSON schema: the name, a description and the parameters.

The descriptions steer the model's choice. The notebook writes:

| Tool | Key phrase in the description |
|---|---|
| `internet_search` | "Use this first to discover sources." |
| `extract_content` | "Use after search when a snippet is not enough and you need the full page." |

The model runs on Nebius Token Factory, which has an OpenAI-compatible API. So the plain `openai` client works:

```python
client = OpenAI(
    base_url="https://api.tokenfactory.nebius.com/v1/",
    api_key=os.environ["NEBIUS_API_KEY"],
)
MODEL = "nvidia/Nemotron-3.5-Super-VL"
```

A note on the lesson page says that the video's model (Nemotron 3 Super) was removed on December 21, 2026. The notebook already uses Nemotron 3.5 Super VL.

## §2 One tool-call turn by hand

You send the question with both tools attached. The model does **not** answer. It returns a tool call: "please run `internet_search` with these arguments".

The core contract: **the model proposes, your code runs.** The model never executes Python itself.

Worked trace of one turn:

| Step | What happens | What changes in `messages` |
|---|---|---|
| 1 | Send system + user message with `tools=AGENT_TOOLS` | — |
| 2 | Model returns a tool call, `content` is empty | Append the assistant message with the tool call |
| 3 | Your code runs `internet_search(**args)` | — |
| 4 | Append the result as a tool message | Add `{"role": "tool", "tool_call_id": <same id>, "content": result}` |
| 5 | Send the updated list again | The model sees the results. It answers, or asks for another tool. |

> **Quick check:** Your code runs the tool but forgets to append the `role: "tool"` message. What goes wrong on the next request?

<details>
<summary>Answer</summary>

The API expects a tool result for each requested `tool_call_id`. Without it, the call usually errors, or the model has no observations and cannot continue honestly. (This is the notebook's own sample answer to Exercise 3, question 2.)

</details>

## §3 The loop

`run_agent` is a ReAct-style loop over a growing list of messages:

```mermaid
flowchart TD
    A[Ask the model with tools] --> B{Tool calls?}
    B -- Yes --> C[Run each tool, append results]
    C --> D{max_steps reached?}
    D -- No --> A
    D -- Yes --> E[Stop without answer]
    B -- No --> F[Plain text is the answer]
```

The `max_steps` guard stops a confused model from looping forever. The notebook's system prompt also limits the work: cite the source URL for every claim, search at most 3 times, and extract only once.

On the module question, the trace looks like this: the model calls `internet_search`, reads the results, calls `extract_content` if it needs more, and ends with an answer with citations.

The notebook bonus (part 6) runs the same loop with several Token Factory models. Models differ in how reliably they decide to call a tool, write valid arguments, and stop when done.

## §4 Where the simple loop breaks

The notebook lists four weaknesses of the 20-line agent:

| Weakness | What goes wrong |
|---|---|
| No planning | It reacts one call at a time and does not split a big question into sub-tasks. |
| Redundant calls | Nothing stops it from repeating a query or re-extracting a URL. |
| No source-quality control | It trusts whatever ranks highest. |
| Context bloat | Every result, especially full-page extracts, goes back into the messages. Long runs overflow the context window. |

The fixes (query planning, deduplication, source filtering, summarization) come in the next course module. Some of them are also exam topics. Path B covers them from the Tavily docs.

## §5 The Tavily "Agents" guide (lesson resource)

The lesson links docs.tavily.com/agents. Its main points:

**How to connect:**

| Situation | Choice |
|---|---|
| Production app or runtime | SDK / API |
| Shared across a team or org, even in Cursor or Claude Code | MCP |
| Only your own local session | CLI + Skills (`tvly login`) |

**No account:** keyless access (`X-Tavily-Access-Mode: keyless`) works for Search and Extract only. Crawl, Map and Research need a key.

**Which capability:** Search when sources are unknown. Extract when you have the URL. Map to see a site's structure. Crawl to read many pages of a site. Research for a finished, cited, multi-source answer. Use Search when you want raw sources to process yourself.

**Recommended defaults:**

- `search_depth="advanced"` for source discovery, comparisons and high-confidence answers. `basic` for quick lookups. `fast` / `ultra-fast` when latency matters.
- `chunks_per_source=3` for stronger evidence per source.
- `max_results=5` for focused answers, `10` for broader research.
- `include_domains` / `exclude_domains` when source trust matters.
- Search → Extract for grounded answers.
- Avoid `include_answer` unless you need a quick answer seed, and still verify against sources.

> **Quick check:** A platform team wants every developer's Cursor and Claude Code to use Tavily under shared governance. SDK, MCP or CLI?

<details>
<summary>Answer</summary>

MCP. The guide says that MCP is the choice for team- or org-wide use, even inside Cursor or Claude Code. CLI + Skills is for one developer's own session.

</details>

## §6 The lesson quiz

> **Quick check:** You delete the `for tc in msg.tool_calls:` block but still pass `tools=AGENT_TOOLS`. What changes? (A) The model still requests tools, but nothing runs them. (B) The model stops requesting tools because nothing runs them. (C) The API runs the tools itself, using the schemas. (D) The model runs the Python functions directly.

<details>
<summary>Answer</summary>

**Answer: A**

The model only proposes tool calls. If your code does not run them, nothing does: the loop stalls or returns nothing useful. The API and the model never run your Python. (This matches the notebook's own sample answer.)

</details>

> **Teach it back:** Explain to Claude in two or three sentences the contract "the model proposes, your code runs", and the three things your code does after a tool call.

Next: Path B, the exam gaps. Start with the foundations file (`../path_b_exam_gaps/B1_foundations.md`).
