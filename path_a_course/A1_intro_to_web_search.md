# A1 — Intro to Web Search

**Course:** Agentic AI (Nebius Academy × NVIDIA), Module 2 "Agentic Web Search", lesson 1. Theory, about 3 minutes of video, by a Forward Deployed Engineer at Tavily.

**Source of this file:** the lesson video transcript and the lesson page. Nothing here is added from other sources.

This lesson answers one question: why does an LLM need the live web? The rest of the module builds on its mental model.

## Glossary

| Term | Meaning |
|---|---|
| Knowledge cutoff | The date after which a model has no training data. |
| Live web retrieval | Getting current facts from the web at question time. |
| Search | Ask a question, get ranked results with content and metadata. |
| Extract | Give one or more URLs, get the clean full page as markdown. |
| Agent loop | The model chooses the next step and repeats until it can answer. |
| Pipeline | A fixed, predefined sequence of steps. |

## §1 The problem: frozen knowledge

The course project is a **competitor-research agent**. You give it a company name. It tracks pricing changes, product launches and funding rounds, and writes a report with sources.

The problem: these facts keep changing. Anything that the agent builds from the model's memory goes stale in weeks. The model in the video has a knowledge cutoff more than a year before the recording. It cannot answer "What is the weather in Toronto?" or "What were the advancements in AI this week?" from memory.

A note on the lesson page says that the model in the video (Nemotron 3 Nano) was removed from Token Factory on December 21, 2026. The replacement is Nemotron 3.5 Lightning (`nvidia/Nemotron-3_5-Lightning`). Its pre-training data ends in September 2025.

## §2 The division of labor

The mental model to keep for the whole course:

| Side | Job |
|---|---|
| The LLM | A reasoning engine. It plans, compares and synthesizes, but only over what it can see. |
| The web | Current news, documentation, releases, prices: fresh context. |
| Tools | Connect the two. |

Reasoning is the model's job. Current facts are the web's job.

## §3 Two tools, two jobs

| Tool | Input | Output |
|---|---|---|
| **Search** | A question | Ranked results with content and metadata, made for an LLM to read |
| **Extract** | One or more URLs that you already have | The clean full page as markdown |

You can use Search first to narrow down a set of articles, then Extract the most important ones.

> **Quick check:** An agent already has the URL of a competitor's pricing page. Which of the two tools does it call?

<details>
<summary>Answer</summary>

Extract. Extract takes URLs that you already have and returns the full page. Search is for when the agent does not know where the answer is yet.

</details>

## §4 The research pattern is a loop, not a pipeline

The pattern from the lesson:

```mermaid
flowchart TD
    A[Search] --> B{Evidence enough?}
    B -- Yes --> C[Answer with citations]
    B -- No --> D[Extract a URL or search again]
    D --> B
```

Any step can repeat, in any order. The model chooses the next step. That choice is what makes this an **agent loop** instead of a predefined **pipeline**.

The closing rule of the lesson: do not trust the memory, get evidence from the web.

## §5 The lesson quiz

The lesson ends with an ungraded exercise. Ask Nemotron 3.5 Lightning in the Token Factory playground three questions, and click "Regenerate" a few times:

- Does Python have an officially supported build that runs without the GIL?
- Which NVIDIA GPU architecture powers Jetson Thor?
- Can a method in Go declare its own type parameters, and in which release did this appear?

The goal: see whether the answers are correct, and whether they change from run to run. The exercise shows the problem from §1 in practice.

> **Quick check:** Name two signs from this exercise that a question needs live web retrieval.

<details>
<summary>Answer</summary>

The model gives a wrong or outdated answer, and the answer changes between runs. Both mean that the model is guessing from memory instead of using evidence.

</details>

> **Teach it back:** Explain to Claude in two or three sentences why the course calls the research pattern an "agent loop" and not a pipeline.

Next: the lesson 2 file, Exploring the Tavily Platform (`A2_exploring_tavily_platform.md`).
