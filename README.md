### Hi, I'm Dorian.

**Consultant for operations, process improvement and AI automation.**
Two years in customer solutions at UPS, three AI programs since, and AI systems I use every day. I start with the process and the people, then automate what is worth automating.

<sub>🇩🇪 Berater für Prozesse und KI-Automatisierung. Ich baue Systeme mit LLMs, n8n und Python, die im Alltag wirklich laufen.</sub>

#### Projects

| | What it is | Built with |
|---|---|---|
| **[Recherchekarte](https://github.com/td-sundermeyer/recherchekarte-graph-rag)** | Maps relationships between companies from web sources. Every edge is backed by a verbatim quote, checked in code. Capstone project, 358 of 360 points. [Live demo](https://td-sundermeyer.github.io/recherchekarte-graph-rag/#36) | Python, FastAPI, graph RAG |
| **[PROVENANCE](https://github.com/td-sundermeyer/provenance)** | My own job application system: rates job postings and drafts cover letters from verified facts only. [Interactive demo](https://td-sundermeyer.github.io/provenance/) | n8n, Claude, NocoDB |
| **Second Brain** | Personal knowledge system that AI assistants read through my own MCP server, with sources for every answer. *In progress.* | Obsidian, MCP |
| **Own platform** | Self-hosted server for n8n, databases, search and [my website](https://td-sundermeyer.de) with an AI assistant. | Hetzner, Coolify, Docker |
| **[HORIZON](https://github.com/td-sundermeyer/horizon)** | Morning briefing: news sources in, a short page and a podcast out. | n8n, OpenAI |

#### How PROVENANCE works: AI drafts, I decide

```mermaid
flowchart LR
    A[Job postings<br/>alerts + search] --> B[AI rates fit<br/>and chances]
    B --> C([I choose])
    C --> D[Claude drafts letter<br/>from verified facts only]
    D --> E[Second model checks<br/>every fact]
    E --> F[Spelling check<br/>and PDF]
    F --> G([I review and send])
    classDef ai fill:#e6f4ee,stroke:#067054,color:#111
    classDef code fill:#eeeeee,stroke:#555555,color:#111
    classDef me fill:#fbeedd,stroke:#9a5b13,color:#111
    class B,D,E ai
    class A,F code
    class C,G me
```
<sub>Green: AI · Grey: code · Orange: me</sub>

#### How I work with AI

- **Rules first:** every project has an `AGENTS.md` that defines what AI may do alone and what needs my approval.
- **Evidence over eloquence:** claims are tied to sources, and code checks them.
- **Limits in code:** costs, timeouts and data access are capped, not hoped for.

**Tools:** n8n · Python · FastAPI · Claude Code · Codex · OpenAI and Anthropic APIs · SQLite · NocoDB · Docker · Coolify

[td-sundermeyer.de](https://td-sundermeyer.de) · [LinkedIn](https://www.linkedin.com/in/timo-dorian-sundermeyer) · td.sundermeyer@gmail.com
