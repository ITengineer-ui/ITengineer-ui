[Русская версия](README.ru.md)

## Hi, I build self-hosted AI and automation systems that a real business runs on

I work on the systems that let a mid-sized agricultural and hospitality group run on its own
hardware: an ERP the farm teams use every day, a dozen AI agents on a local GPU server instead of
a cloud API, speech, image and video generation, mirrors of vendor databases, bank and POS
integrations — and the watchdogs that keep all of it alive at 3 a.m.

The repositories below are the reusable parts of that work, rewritten as standalone projects with
synthetic data, tests, Docker images and documentation in English and Russian.

🔒 marks products with closed source: their pages describe what they do, the code is available on request.

**Contact:** Telegram [@gorlyli](https://t.me/gorlyli)

### AI agents you can trust

| Project | What it is |
|---|---|
| [**agent-platform**](https://github.com/ITengineer-ui/agent-platform) | Tool-using agents with *structural* guard rails: write tools hidden unless the request asks for a change, human approval for every write, invented numbers flagged, a BM25 tool router with an eval set; plus an event bus, a leased task queue and a multi-agent council. |
| [**ai-accountant**](https://github.com/ITengineer-ui/ai-accountant) 🔒 | Accounting assistant grounded in the ledger: every figure traced to ledger data, deterministic bank reconciliation, and self-review lessons that only take effect once a person approves them. |
| [**farm-ops-agent**](https://github.com/ITengineer-ui/farm-ops-agent) 🔒 | Herd-book assistant and morning report: code computes, the model writes, a note with an unbacked number is thrown away; Poisson-based mortality spike detection (20/20 found, 1 false alarm in 480). |
| [**legal-rag**](https://github.com/ITengineer-ui/legal-rag) | Legal and tax Q&A over statutes split by article, hybrid retrieval, and a post-check that flags any article number the model cites without having retrieved it. |
| [**solar-agent**](https://github.com/ITengineer-ui/solar-agent) 🔒 | Solar and battery monitoring with debounced outage alerts and a chat agent where members see only their stations and every setting change needs the same admin's confirmation. |

### Generative media

| Project | What it is |
|---|---|
| [**creative-mcp**](https://github.com/ITengineer-ui/creative-mcp) | Images, narrated videos and speech as MCP tools: queue tickets instead of hanging calls, long takes stitched from 10 s clips that continue from each other's last frame, consistent people. |
| [**local-speech**](https://github.com/ITengineer-ui/local-speech) | OpenAI-compatible speech-to-text and text-to-speech on your own hardware, with Russian number normalisation that took recognition of dates from 0/5 to 5/5. |
| [**story-pipeline**](https://github.com/ITengineer-ui/story-pipeline) | Film pre-production with LLM roles: producer in code, writer ⇄ critic with a word budget enforced by code, a schema-checked storyboard, resumable projects. |
| [**video-pipeline-kit**](https://github.com/ITengineer-ui/video-pipeline-kit) | ComfyUI client and UI→API converter, automatic QC of generated clips, shot timing, assembly with ducked music, −14 LUFS and subtitles. |
| [**floorplan-mcp**](https://github.com/ITengineer-ui/floorplan-mcp) | Rooms in, layered DXF 2018 + PNG out — floor plans as an MCP tool for AI assistants. |

### LLM infrastructure

| Project | What it is |
|---|---|
| [**gb10-inference-notes**](https://github.com/ITengineer-ui/gb10-inference-notes) | Measured notes on serving LLMs on an NVIDIA GB10 box and on two of them over ConnectX-7: vLLM vs Ollama (638 vs 90 tok/s), KV-cache sizing on unified memory, three models on 16 real tasks. |
| [**llm-gateway**](https://github.com/ITengineer-ui/llm-gateway) 🔒 | One ingress for ~20 LLM consumers: per-agent limits, circuit breaker, failover, cache with single-flight, model routing, and a fail-open transparent-proxy mode. |

### Data, integrations, operations

| Project | What it is |
|---|---|
| [**farm-erp**](https://github.com/ITengineer-ui/farm-erp) 🔒 | Django herd book: arithmetic and continuity checks, mortality as % of average headcount, all-or-nothing import of monthly workbooks. |
| [**dbmirror**](https://github.com/ITengineer-ui/dbmirror) | A read-only PostgreSQL mirror of a vendor SQL Server database, refreshed by per-key-range checksums. Needs only `SELECT`. |
| [**messenger-bridge**](https://github.com/ITengineer-ui/messenger-bridge) 🔒 | WhatsApp (official Cloud API or a gateway) and Telegram behind one webhook server: dedup, auto-replies, a rate-limited outbox, reports from group chats, silent-group alerts. |
| [**ops-toolkit**](https://github.com/ITengineer-ui/ops-toolkit) | `stackguard`: ordered start-up after reboot, honest health checks, healing with a restart budget; plus a crontab guard and snapshot rotation, each born from a real incident. |
| [**x86-on-arm64**](https://github.com/ITengineer-ui/x86-on-arm64) | Running x86 software on ARM64 Linux (FEX, Proton, native JVMs, GPU fallbacks) and the tools written on the way. |

### How I work

- **Guard rails over good intentions.** If an agent must not do something, it shouldn't be able to — not just be asked not to.
- **Code computes, models write.** Numbers come from data; a model's sentence with a number nobody can trace is discarded.
- **Measure, then set the threshold.** QC limits, routing rules, spike detectors and loudness targets here come from measurements, and tests keep them honest.
- **Run it for real before calling it done.** Every screenshot in these repos is a real run — and several of those runs found bugs the tests had missed.
- **Fail open, roll back fast; silence means health.**

**Stack:** Python (FastAPI, Django, asyncio), PostgreSQL, SQL Server, SQLite, Docker, vLLM / OpenAI-compatible APIs,
MCP, ComfyUI, faster-whisper, Piper, ffmpeg, Linux on ARM64 and x86.
