# WillsAI — Video Generation Agent SaaS

Upload a raw video (or just a prompt) → an AI agent ingests, edits, and composes it — background effects, asset overlays, auto-captions — then you download the finished video.

**Stack:** TypeScript · Bun · Cloudflare (Workers, Containers, R2, D1, Queues, Workflows, Workers AI, Stream) · Claude (agent brain) · FFmpeg render plane · PayMongo (GCash) + Wise (international) payments.

**Dev process:** built with Claude Fable 5, using the [OpenProse](https://openprose.ai/) workflow language and the [Ponytail](https://github.com/DietrichGebert/ponytail) minimal-code skill, with pipeline design informed by [OpenMontage](https://github.com/calesthio/OpenMontage).

## Documentation

| Doc | Contents |
|---|---|
| [docs/00-worklog.md](docs/00-worklog.md) | Chronological log of every step, decision, and finding |
| [docs/01-system-design.md](docs/01-system-design.md) | Product concept, requirements, user flows, data model |
| [docs/02-architecture.md](docs/02-architecture.md) | Cloudflare architecture, components, job pipeline, diagrams |
| [docs/03-tooling-research.md](docs/03-tooling-research.md) | What OpenProse / Ponytail / OpenMontage actually are, license warnings, complementary repos |
| [docs/04-payments.md](docs/04-payments.md) | GCash via PayMongo, why Wise is not a gateway, billing model |
| [docs/05-costing.md](docs/05-costing.md) | Infrastructure cost model, per-job unit economics, pricing suggestion |
| [docs/06-plan-and-slices.md](docs/06-plan-and-slices.md) | Build strategy and vertical slices 0–6 |

## Status

**Phase: Design & planning.** No application code yet — this repo currently holds the researched, costed design. Slice 0 (scaffolding) is the next step. See [docs/06-plan-and-slices.md](docs/06-plan-and-slices.md).

## Two critical findings (read before building)

1. **OpenMontage is AGPL-3.0.** Embedding it in a closed-source SaaS triggers the network-copyleft clause. We use it as a *design reference and dev-time tool*, not a runtime dependency. Details in [docs/03-tooling-research.md](docs/03-tooling-research.md).
2. **Wise is not a payment gateway.** It cannot power a checkout. GCash checkout goes through **PayMongo** (or Xendit); Wise Business receives international bank transfers for B2B invoices. Details in [docs/04-payments.md](docs/04-payments.md).
