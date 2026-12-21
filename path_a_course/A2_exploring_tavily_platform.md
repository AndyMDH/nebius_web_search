# A2 — Exploring the Tavily Platform

**Course:** Module 2 "Agentic Web Search", lesson 2. Theory, about 2 minutes of video.

**Source of this file:** the lesson video transcript and the lesson page. The free-tier and credit numbers are from the lesson; the Tavily docs say the same.

This lesson is setup: account, API key, and a safe place for the key. It looks small, but key handling and credits come back in the exam's production domain (about 25%).

## Glossary

| Term | Meaning |
|---|---|
| API key | The credential for every Tavily call. It starts with `tvly-`. |
| Dashboard | The Tavily web app where your keys, usage and logs live. |
| Credit | Tavily's billing unit. |
| Environment file | The `.env` file: a local file with environment variables. The notebook loads keys from it. |
| AI Builder Program | The Nebius program that gives extra Tavily credit. |

## §1 Get a key

The steps in the lesson:

1. Go to tavily.com and sign up with email, Google or GitHub.
2. Open the dashboard. Your keys, usage and logs live here.
3. Open "API keys" and copy a key. It starts with `tvly-`.

Every Search and Extract call in the course authenticates with this key.

## §2 Treat the key like a password

The lesson gives three rules:

- Do not commit the key to git.
- Do not paste the key into an agent chat.
- Never hardcode the key. Put it in the project's environment file.

The notebook setup:

```
TAVILY_API_KEY=tvly-...
NEBIUS_API_KEY=...
```

This is the `.env` file. You copy `.env.example` to `.env`, paste the keys, and run the key-check cell. The check cell confirms that both variables loaded. The first API call then confirms that the keys are valid.

> **Quick check:** A teammate pastes the Tavily key into the system prompt so that the agent "knows" it. Which rule from the lesson does this break, and where does the key go instead?

<details>
<summary>Answer</summary>

It breaks "do not paste the key into an agent chat". The key goes into the project's environment file (`.env`), and the code reads it from there. The model never needs to see it.

</details>

## §3 Credits

| Fact from the lesson | Value |
|---|---|
| Free credits per month, every account | 1,000 |
| Basic search | 1 credit |
| Advanced search | 2 credits |
| Extra credit from the AI Builder Program | $25, applied with the Tavily code from the welcome email |

The lesson quiz is a credit calculation:

> **Quick check:** The free tier gives 1,000 credits a month. A basic search costs 1 credit and an advanced search costs 2. Your agent already ran 300 basic searches this month. How many advanced searches can it still run? (A) 350 (B) 700 (C) 500 (D) 200

<details>
<summary>Answer</summary>

**Answer: A**

300 basic searches used 300 credits, so 700 credits are left. Each advanced search costs 2 credits: 700 ÷ 2 = 350.

</details>

The exam guide also tests credit budgets and forecasts. The production operations file in Path B (`B4_production_ops.md`) has the full cost table for Extract, Map and Crawl.

> **Teach it back:** Explain to Claude in two or three sentences where the Tavily key lives in the course project, and why.

Next: the lesson 3 file, Search and Extract as Tools (`A3_search_and_extract_as_tools.md`).
