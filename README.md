# Jason Lim

Applied AI engineer. I build agent and retrieval systems for the configuration, pricing, and quoting workflows I spent 11+ years engineering at Hitachi Vantara.

[LinkedIn](https://www.linkedin.com/in/jasonnlim) · San Francisco Bay Area · [Talk: AI for Enterprise Systems](https://www.youtube.com/watch?v=IIW3jB_Q73U)

## What I work on

Enterprise quoting is a constraints problem: compatibility, licensing, approvals, and a bill of materials that has to be right. I use that domain to build applied AI that cites its sources, checks its work, and says when the evidence is not there.

- **Multi-agent systems** — a supervisor, parallel specialists, and a critic that can reject an answer
- **Retrieval for configuration** — policy and compatibility documents in, cited risks and missing parts out
- **Evaluation** — traces and deterministic checks before a model response is treated as done
- **Services** — Python, FastAPI, PostgreSQL/pgvector, Docker, and TypeScript when the product needs a UI

## Selected work

| Project | What it shows |
| --- | --- |
| [mortgage-multi-agent-analyzer](https://github.com/jhhlim/mortgage-multi-agent-analyzer) | Google ADK supervisor with parallel rate, payment, and affordability agents, a compliance critic, FRED data, and a LangSmith eval suite |
| [CPQ-BOM-ANALYZER](https://github.com/jhhlim/CPQ-BOM-ANALYZER) | RAG review of a BOM: compatibility risk, missing parts, upsells, and approvals, each tied to a source chunk |
| [ai-cpq-assistant](https://github.com/jhhlim/ai-cpq-assistant) | FastAPI configuration assistant with pgvector retrieval over product and policy text |
| [ai-catalog-platform](https://github.com/jhhlim/ai-catalog-platform) | Catalog product split across a web UI, a Node enrichment API, and a Java validation service |
| [power-automate-excel-history](https://github.com/jhhlim/power-automate-excel-history) | Python change detection for SharePoint Excel workbooks, built to run from Power Automate |

## Background

Configuration, pricing, and quoting for data-center infrastructure: hardware, software, subscriptions, and appliances. That work covered BOM generation, proposal documents, product visualization, cabling logic, and warehouse instructions, and it was used by sales, pricing, finance, supply chain, and engineering from release through end of life.

Platforms included Conga CPQ, ServiceNow Logik.ai, FPX, Salesforce (administration and Apex), and Oracle and SQL Server.

## Education

- B.S. Computer Science — Oregon State University
- B.A. Economics — University of California, Berkeley
- Developing AI Agent Applications — UCSC Extension

## Looking for

AI Engineer, LLM Engineer, and Applied AI roles that put tool use, retrieval, and evaluation onto business-critical workflows. The interesting problems are the ones where a wrong configuration, a missing license, or an unsupported claim has an operational cost.
