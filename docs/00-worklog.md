# 00 — Worklog

Chronological record of every work session on WillsAI. Newest entries at the bottom. Every session that changes anything ends with a commit + push to `https://github.com/cyalcala/WillsAI.git`.

---

## 2026-07-04 — Session 1: Research, design, and repo bootstrap (Claude Fable 5)

**Goal:** verify the proposed stack, produce system design / architecture / plan / costing / slices, initialize the repo.

### Steps taken
1. **Web research on every tool named in the brief:**
   - OpenProse (openprose.ai, github.com/openprose/prose) — confirmed: Markdown-based declarative language for AI agent workflows; adopted as our dev-time + agent-plane workflow format.
   - Ponytail (github.com/DietrichGebert/ponytail) — confirmed: Claude Code skill enforcing minimal-code discipline; adopted for the build process.
   - OpenMontage (github.com/calesthio/OpenMontage) — confirmed: agentic video production system (12 pipelines / 52 tools / 500+ skills, Python + FFmpeg + Node). **Found it is AGPL-3.0** → decided reference-only, no runtime embedding.
   - Cloudflare Containers — confirmed GA (April 2026); FFmpeg-in-container is a promoted pattern; pricing gathered (CPU $0.00002/vCPU-s active-only, mem $0.0000025/GiB-s, disk $0.00000007/GB-s).
   - Cloudflare Stream + Workers AI Whisper — Stream has free AI captions but per-minute billing; decided Whisper-direct + R2 for v1, Stream deferred.
   - GCash — no direct small-merchant API; goes through PayMongo (chosen for v1) or Xendit (v2/SEA).
   - Wise — **confirmed NOT a payment gateway** (per Wise docs); repositioned as international bank-transfer receiving rail with manual reconciliation (PH accounts lack API statement access).
   - Complementary repos surveyed: montage-ai, Remotion (⚠️ paid company license → chose ffmpeg-first with Revideo as upgrade path), Revideo, whisper.cpp, Hono.
2. **Cloned the empty repo** to `WillsAI/` from https://github.com/cyalcala/WillsAI.git.
3. **Wrote the design documentation set:**
   - `README.md` — overview + doc index + two critical findings (AGPL, Wise).
   - `docs/01-system-design.md` — concept, requirements, flows, data model, agent design.
   - `docs/02-architecture.md` — full Cloudflare component map, render container design, Workflow pipeline, security model.
   - `docs/03-tooling-research.md` — verified findings + license risk register + sources.
   - `docs/04-payments.md` — PayMongo checkout + Wise ops rail + prepaid-credits model.
   - `docs/05-costing.md` — unit prices, per-job economics (≈$0.07–0.15 upload-mode; $0.05–6 prompt-mode), monthly scenarios, pricing/margin check.
   - `docs/06-plan-and-slices.md` — strategy + slices 0–6 (~20–33 working days) with demo gates.
4. **Committed and pushed** everything to `master` on GitHub.

### Key decisions made this session
| Decision | Rationale |
|---|---|
| ffmpeg-first render plane, no Remotion | Remotion company license + headless-Chrome weight; Revideo is the OSS upgrade path |
| OpenMontage = reference only | AGPL-3.0 network copyleft vs closed SaaS |
| PayMongo for checkout, Wise for intl receiving | Wise is not a gateway; GCash requires an aggregator |
| Prepaid credits, append-only ledger | fits e-wallet rails + per-job marginal cost |
| Plan/execute split (agent emits EditPlan JSON; container renders deterministically) | reproducibility, safety (no prompt→shell path), low LLM cost |
| Bun = dev + container runtime; workerd = API runtime | Workers don't run Bun; use Bun where it actually helps |

### Open items / next session
- [ ] Slice 0: monorepo scaffolding (Bun workspaces, Hono worker, wrangler config, CI).
- [ ] Register Cloudflare account resources (R2 bucket, D1 db, Queue) under a `willsai` project.
- [ ] Start DTI/BIR paperwork for PayMongo live keys (long lead time — begin now).
- [ ] Write `prose/slice-0.prose.md` (first OpenProse program) before coding Slice 0.
- [ ] Decide product domain name.
- [ ] Whisper Taglish accuracy eval plan for Slice 2.
