# Griffin Clark

I design the context, tools, skills, and philosophy that shape how coding agents
work, and I build production AI agent systems end to end: the cloud
infrastructure, the backend runtime, the web app, and the native client.

**Open to new roles** · [gclark.us](https://gclark.us) · [LinkedIn](https://www.linkedin.com/in/griffin-clark-ai/)

## What I'm building

**Theseus**: an investment research workspace powered by AI agents (private codebase)
- Built solo: 1,250+ commits and 140+ merged PRs since April 2026
- Python/FastAPI agent runtime on Cloud Run, split into API, worker,
  long-runner and sandboxed execution services, with Cloud Tasks queues
- Next.js workspace app and an iPhone companion app
- Postgres (Cloud SQL) for durable agent runs, with tests that crash the
  worker mid-run to prove chats and artifacts survive
- Terraform-managed GCP infrastructure, staged rollouts, cost tuning

## Open source

| Project | What it does | Stack |
|---|---|---|
| [codex-airlift](https://github.com/griffinclark/codex-airlift) | Moves coding-agent sessions and their Git work to your own GCP VM and back | Python · Terraform · GCP |
| [hollyplanner](https://github.com/griffinclark/hollyplanner) | Turns PDF financial plans into a validated, locked Excel workbook | Python · Streamlit · Docker |
| [openai-inference-meter](https://github.com/griffinclark/openai-inference-meter) | Shows your OpenAI API spend in the macOS menu bar | Swift · SwiftUI |

## Toolbox

Python · TypeScript · Go · Swift · FastAPI · Next.js · PostgreSQL ·
GCP (Cloud Run, Cloud SQL, Cloud Tasks) · Terraform · Docker · LLM agents and evals
