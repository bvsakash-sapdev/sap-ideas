# 💡 SAP Ideas

Ideas I want to build with SAP and ABAP, open to anyone who wants to work on them with me. You don't need to be an expert: testing, documentation, design feedback and questions all help.

## Open ideas

| Idea | Status | Help wanted with |
| --- | --- | --- |
| [AI framework for ABAP](#1-ai-framework-for-abap) | Designed | ABAP OO, HTTP clients, JSON |
| [AI-assisted ABAP development](#2-ai-assisted-abap-development) | Exploring | MCP, ADT APIs, Python or JavaScript |
| [AI incident analyzer](#3-ai-incident-analyzer) | Needs idea 1 first | RAP, Fiori Elements, prompt design |
| [Smart search on SAP HANA](#4-smart-search-on-sap-hana) | Exploring | CDS, AMDP, HANA |

**Status:** Exploring → Designed → Building → Done

### 1. AI framework for ABAP
**Problem:** AI calls are often built into the UI, which can expose API keys and repeats the same logic in every app.

**Idea:** a reusable ABAP layer that handles the connection, prompts and responses, and lets you switch AI providers.

**First step:** a small ABAP class that sends one prompt to an AI model and returns the answer. See the [design and roadmap](docs/ai-framework-roadmap.md).

### 2. AI-assisted ABAP development
**Problem:** it isn't clear how much ABAP work AI can do reliably.

**Idea:** connect an AI assistant to an ABAP system through MCP and the ADT APIs, then compare its results with manual development.

**First step:** read one ABAP class from a trial system and have AI explain it, without changing anything. See the [background](docs/ai-assisted-abap-development.md).

### 3. AI incident analyzer
**Problem:** support teams spend time sorting incidents before they can start fixing them.

**Idea:** a RAP action in an incident tracker app that suggests a severity, likely cause and next step. A person always makes the final decision.

**First step:** agree on the input and output fields for the action.

### 4. Smart search on SAP HANA
**Problem:** exact-match searches miss results when users make typos or only remember part of a name.

**Idea:** clear, reusable examples of fuzzy and full-text search from ABAP, with notes on performance.

**First step:** a CDS view with fuzzy search on demo data.

## How to join
1. Open the **Issues** tab and find the idea you like.
2. Comment with what you'd like to work on. If there's no issue for it yet, open one.
3. We'll agree on a small first task.
4. Fork the repo, make your change and open a pull request.

Have your own idea? Open an issue and choose **Suggest an idea**.

## Ground rules
- Use only demo data and your own code. Never share code, data or screenshots from an employer or client.
- Never commit passwords, API keys or tokens.
- Be respectful, and credit other people's work.
