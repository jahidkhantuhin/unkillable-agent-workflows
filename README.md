# Unkillable Agent Workflows

**I called it unkillable, so I built a button to kill it.**

Unkillable is a local-first platform for building durable agent workflows with human approval. It demonstrates how support-ticket refunds and text moderation can pause for review, recover from worker crashes and make each decision visible.

[![CI](https://github.com/jahidkhantuhin/unkillable-agent-workflows/actions/workflows/ci.yml/badge.svg)](https://github.com/jahidkhantuhin/unkillable-agent-workflows/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Release target](https://img.shields.io/badge/release_target-v1.0.0-blue)](docs/STEP-16.md)

## Product tour

![Unkillable application overview](screenshots/unkillable-overview.gif)

A 51-second tour using synthetic demo data. [Browse all 19 full-page screenshots](docs/SCREENSHOTS.md) for complete timelines and checkpoint views.

## What it demonstrates

- **Recoverable workflows:** resume from saved graph checkpoints after a worker restart; completed checkpoints are retained while an interrupted step may run again.
- **Protected side effects:** stable effect keys, transactional receipts and an outbox guard fake refunds and local email against retry duplication; compensation reverses completed work after failure.
- **Human control:** review, edit, approve or reject actions; risky money workflows retain a human-review safety floor.
- **Observable execution:** follow a live graph and replayable event timeline, inspect policy decisions and checkpoint history, and fork an isolated run.
- **Two workflow examples:** route a support refund request using a fake ledger and local Mailpit, or moderate submitted text and UTF-8 text-file content.

All demonstrations use synthetic `.test` recipients, fake payment records and local Mailpit. MockLLM runs without API keys. Optional Gemini, Ollama, Telegram, WhatsApp and OrgMind retriever integrations are configuration-gated; their presence does not imply verified external delivery. See limitations below.

## Tech stack

| Area                 | Technologies                                                    |
| -------------------- | --------------------------------------------------------------- |
| Frontend             | Next.js 16, React 19, TypeScript, Tailwind CSS, React Flow      |
| Backend              | Express 5, Better Auth, BullMQ, LangGraph, Zod                  |
| Data and queue       | MongoDB replica set, Redis                                      |
| Models               | MockLLM by default; optional Gemini and local Ollama adapters   |
| Local infrastructure | Docker Compose, Mailpit; optional local OpenTelemetry collector |
| Verification         | Vitest, Playwright, ESLint, Prettier, TypeScript                |

## Architecture

The dashboard sends authenticated requests to the API. The API persists a run and queues its ID in Redis; the worker executes the LangGraph workflow and stores events and checkpoints in MongoDB. Human decisions resume paused work. Stable effect receipts and an outbox protect local side effects across retries. The API streams stored events back to the dashboard.

```mermaid
flowchart LR
  Reviewer[Reviewer] --> Web[Next.js dashboard]
  Web --> API[Express API / Better Auth]
  API --> Mongo[(MongoDB replica set)]
  API --> Redis[(Redis / BullMQ)]
  Redis --> Worker[Worker / LangGraph]
  Worker --> Mongo
  Worker --> Effects[Fake ledger / outbox]
  Effects --> Mailpit[Local Mailpit]
  Mongo --> Events[Persisted events / SSE]
  Events --> Web
```

| Workspace            | Responsibility                                                     |
| -------------------- | ------------------------------------------------------------------ |
| `apps/web`           | Dashboard, approvals, graph, timeline and network-only PWA         |
| `apps/api`           | HTTP, auth/RBAC, mutations, SSE, notifications and approval timers |
| `apps/worker`        | Checkpointed workflows, retries, effects and compensation          |
| `apps/chaos`         | Isolated seeded failure harness and measured reports               |
| `packages/shared`    | Zod contracts, event schemas and deterministic policy rules        |
| `packages/storage`   | MongoDB repositories, transactions, indexes and local effects      |
| `packages/workflows` | Typed workflow graphs, model adapters, retry and tracing           |

## Engineering decisions

- **LangGraph checkpoints with BullMQ dispatch:** MongoDB checkpoints preserve completed graph state; BullMQ locks and stalled-job recovery reclaim work after a worker crash. A step interrupted before its checkpoint can run again, so checkpointing alone cannot protect an effect.
- **Stable effect keys and an outbox:** transactional receipts prevent duplicate fake-ledger entries and email intents. A delivery acknowledgement can still be lost after an SMTP receiver accepts a message, so receiver-side deduplication is also relevant; this demo's SMTP evidence is Mailpit-specific.
- **A human-review safety floor:** approval policy rules can explain decisions, but cannot auto-approve protected money/high-risk actions.
- **Local evidence with explicit limits:** model usage and configured pricing produce estimates; incomplete usage remains unknown rather than being reported as a complete invoice.

See the [architecture notes](docs/ARCHITECTURE.md) and [architecture decision records](docs/DECISIONS.md) for more details.

## Getting started

Prerequisites: Node.js 24+, pnpm 12.16.1 and Docker Desktop with its Linux engine running. From the repository root:

```powershell
pnpm install --frozen-lockfile
pnpm demo:setup
pnpm seed:demo
pnpm dev
```

`demo:setup` creates `.env` only if it is missing, generates a private auth secret, selects MockLLM, disables external channels and chaos, and starts Docker Compose. It preserves an existing `.env`; for this walkthrough, use `SUPPORT_LLM_PROVIDER=mock` and keep optional channels disabled. `seed:demo` creates local demo accounts, an order #4821 example and a versioned policy. It does not start a workflow or send a message. It refuses production/non-local MongoDB and preserves conflicting policies. See [demo setup and troubleshooting](docs/DEMO-SCRIPT.md).

Open [http://localhost:3000](http://localhost:3000). Local-only demo accounts:

| Role     | Email                      | Password                       |
| -------- | -------------------------- | ------------------------------ |
| Admin    | `admin@unkillable.test`    | `local-demo-admin-password`    |
| Approver | `approver@unkillable.test` | `local-demo-approver-password` |

These public credentials are for the synthetic local demo only. Existing account passwords are never reset; optional `DEMO_ADMIN_*` and `DEMO_APPROVER_*` overrides must be set in private `.env` before the first seed. Mailpit is available at [http://localhost:8025](http://localhost:8025).

## Try the support workflow

1. Sign in as admin, then open **Runs → New ticket → Load an example** and select **Charged twice for order #4821, refund one**.
2. Start the workflow. Classification, policy retrieval and draft writing run before the approval gate. The USD 42 request is below the demo's USD 50 policy threshold, but the human-review safety floor still requires approval for a money action.
3. Open **Approval Inbox** to inspect or edit the proposal. Opening a personal signed link is read-only; the reviewer must confirm to decide.
4. Approve, then inspect the fake refund record, local Mailpit reply, receipts and checkpointed timeline. The [five-minute demo guide](docs/DEMO-SCRIPT.md) covers recovery, compensation and time-travel forks.

## Testing and reliability evidence

```powershell
pnpm check
pnpm test:integration
pnpm test:e2e
pnpm chaos --runs 50 --seed 20261116 --report-dir docs/chaos-release
```

Docker services must be running. Tests use isolated databases and queues, mock models and synthetic recipients. CI runs lint, typechecks, unit tests, integration tests, build, a seeded chaos gate and Chromium browser tests. `pnpm dev:stop` stops only managed development processes; the project does not mount the Docker socket.

The tracked [500-run chaos report](docs/CHAOS-REPORT.md) is historical local evidence generated **2026-11-15T22:17:32.917Z**, not a current run or production SLA. It recorded 500/500 terminal runs, 421 succeeded and 79 compensated, zero duplicate refund records/email intents/Mailpit captures, zero lost/nonterminal runs, worker-recovery p95 5,856 ms and API-recovery p95 2,726 ms. It used seed `20261116`, batch size 8, MockLLM and one worker; these worker timing settings differ from normal development. The result does not establish exactly-once delivery through arbitrary external payment or SMTP providers. See the [report JSON](docs/CHAOS-REPORT.json) for full evidence and limits.

## Status and limitations

The app is designed and verified for local synthetic demonstrations. Payments are fake MongoDB records, email is restricted to local Mailpit, and publication is local. The PWA is network-only: it does not cache private pages, queue offline approvals, bundle the backend or receive browser-closed push notifications. The API, worker, MongoDB and Redis must remain available while using it.

Gemini/Ollama, Telegram/WhatsApp, the OrgMind retriever and remote device delivery require separate configuration and provider access; do not infer successful external delivery from local tests. A hosted trace-search interface, offline desktop execution and production-scale high availability are outside the verified local scope. Release target is **v1.0.0**; package version preparation is not a Git tag or published release, and remote CI status is not claimed. The [release checklist](docs/STEP-16.md) and [progress log](docs/PROGRESS.md) record the actual local verification and remaining release actions.

## Further documentation

- [Five-minute demo](docs/DEMO-SCRIPT.md)
- [Development and troubleshooting](docs/DEVELOPMENT.md) · [Contributing](CONTRIBUTING.md)
- [Approval channels](docs/STEP-14.md) · [WhatsApp local setup and limits](docs/WHATSAPP-LOCAL.md)
- [Approval timers, tracing and cost estimates](docs/STEP-15.md)
- [Chaos control guide](docs/STEP-9.md) · [Step 10 report](docs/STEP-10.md)
- [Full-page screenshots](docs/SCREENSHOTS.md)

## License

MIT. See [LICENSE](LICENSE).

## Author

**Jahid Khan Tuhin** · Full Stack JavaScript Engineer

[GitHub](https://github.com/jahidkhantuhin) · [LinkedIn](https://www.linkedin.com/in/jahidkhantuhin/) · [Email](mailto:jahidkhantuhin@gmail.com)
