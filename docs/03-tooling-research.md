# 03 — Tooling Research (verified 2026-07-04)

Findings from web research on every tool named in the project brief, plus complementary repos.

## 1. The named tools — what they actually are

### OpenProse — *dev-time workflow language* ✅ use
- https://openprose.ai/ · https://github.com/openprose/prose · https://docs.prose.md/
- A declarative, Markdown-based programming language for AI sessions (`*.prose.md`): contracts with `requires/ensures`, parallel execution, composable workflows. Runs *inside* an agent session (Claude Code, Codex CLI, OpenCode, Amp) — the session is the runtime. YC-backed, open source.
- **Role in WillsAI:** author the build workflows and the agent's edit-pipeline programs as versioned, reviewable `.prose.md` contracts instead of ad-hoc prompts. Dev-time + agent-plane tool; not in the render path.

### Ponytail — *dev-time coding discipline skill* ✅ use
- https://github.com/DietrichGebert/ponytail
- Claude Code/Codex skill: "think like the laziest senior dev" — prefer deleting/reusing/stdlib/platform features before writing code. 21 slash commands, 8 specialist agents, hooks and checklists. Reported ~54% less code, ~20% cheaper sessions.
- **Role in WillsAI:** installed in the dev environment; keeps the codebase minimal while Fable 5 builds the slices. Zero runtime footprint.

### OpenMontage — *design reference; ⚠️ AGPL-3.0 — do not embed*
- https://github.com/calesthio/OpenMontage (also mirrored at Open-Montage/OpenMontage)
- "Agentic video production system": 12 pipelines (explainers, clip factory, podcast repurposing, talking-head, documentary montage…), 52 tools (14 video-gen providers, 10 image-gen, 4 TTS, music, FFmpeg post), 500+ agent skills. Agent-first: your coding assistant is the orchestrator, reading YAML pipeline manifests + Markdown skills and driving Python tools. Runtime: Python 3.10+, FFmpeg, Node 18+ (Remotion/HyperFrames). Can produce videos for $0.15–$3 using free stock sources.
- **License: AGPL-3.0.** Running modified (or arguably even integrated) OpenMontage as a network service obligates releasing our server code under AGPL. **Decision:** treat it as (a) an architecture/pipeline *reference* — its plan-then-execute structure, provider scoring, budget controls, and checkpoint pattern are ideas, not code — and (b) an optional *local dev tool* for producing our own marketing videos. Our render plane is written from scratch (FFmpeg + our TypeScript compositor).

### Bun — *dev + container runtime* ✅ use (with a caveat)
- Production API runs on Cloudflare Workers = **workerd**, not Bun. Bun's roles: local dev tooling, test runner, scripts, and the runtime **inside the render container** (compositor service spawning ffmpeg). This satisfies "built with Bun" where Bun actually helps.

### Cloudflare suite ✅ core platform
- **Containers GA (April 2026)** — FFmpeg transcoding at the edge is an explicitly promoted use case; billed on *active* CPU only. Proven pattern in the wild: Worker consumes Queue → Container pulls from R2 → runs FFmpeg → writes back to R2 → signed callback (Kent C. Dodds' pipeline, https://kentcdodds.com/blog/offloading-ffmpeg-with-cloudflare).
- **Workers AI Whisper** (`whisper-large-v3-turbo`) for captions; Stream offers free AI captions but bills per-minute stored+delivered, so it's deferred to a later slice.
- **R2** zero egress is the economic backbone for a video-download product.

### Payments: GCash + Wise — see docs/04
- **Wise is not a payment gateway** (their own docs say so) — no checkout, no programmatic payment links under PSD2 personal tokens. It's the *receiving* rail for international bank transfers.
- **GCash** is reached through an aggregator: **PayMongo** (PH-focused, GCash/Maya/GrabPay/cards, REST API + hosted checkout + webhooks) or **Xendit** (SEA multi-country, enterprise-grade). Start with PayMongo.

## 2. Complementary open-source repos

| Repo | What it offers WillsAI | License note |
|---|---|---|
| [calesthio/OpenMontage](https://github.com/calesthio/OpenMontage) | Pipeline taxonomy, provider-scoring, budget/checkpoint patterns | AGPL-3.0 — reference only |
| [mfahsold/montage-ai](https://github.com/mfahsold/montage-ai) | Transcript-based editing, beat-synced cuts, Shorts workflows — closest OSS to our upload-mode UX | check license before lifting code |
| [remotion-dev/remotion](https://www.remotion.dev/) | React-composed video, first-class captions | ⚠️ paid company license (>3 employees) |
| [redotvideo/revideo](https://github.com/redotvideo/revideo) | Open-source Remotion-style programmatic video — the motion-graphics upgrade path | permissive |
| FFmpeg + libass | The entire v1 render plane: filters, chromakey, overlays, styled caption burn-in | LGPL/GPL build — fine server-side (no distribution) |
| [openai/whisper](https://github.com/openai/whisper) / whisper.cpp | Fallback captioning if we ever leave Workers AI | MIT |
| [hono/hono](https://github.com/honojs/hono) | API framework on Workers | MIT |
| Pexels/Pixabay/Unsplash APIs | Free stock assets for prompt-mode (OpenMontage's zero-API-key trick) | free with attribution rules |

## 3. Key risks from research

1. **AGPL contamination** (OpenMontage) — mitigated: reference-only policy, no imports.
2. **Remotion licensing** — mitigated: ffmpeg-first, Revideo as upgrade path.
3. **Container cost surprises** — HN threads flag Containers pricing as expensive if instances idle hot; mitigated: scale-to-zero, billed-on-active-CPU model, budget guard per job (see docs/05).
4. **Wise API limitations** — personal-token API can't fetch balance statements for non-US/CA/AU/NZ/SG/MY accounts → PH-based reconciliation is manual at first; treat Wise as an ops rail, not an automated one.
5. **Whisper accuracy on Taglish/code-switching** — needs a real eval in Slice 2; caption editing UI is the safety valve.

## Sources
- OpenProse: https://openprose.ai/ · https://github.com/openprose/prose · https://www.ycombinator.com/companies/openprose · https://docs.prose.md/
- Ponytail: https://github.com/DietrichGebert/ponytail · https://knightli.com/en/2026/06/24/ponytail-ai-agent-coding-plugin-guide/
- OpenMontage: https://github.com/calesthio/OpenMontage · https://knightli.com/en/2026/06/22/openmontage-ai-video-production-guide/
- Cloudflare Containers: https://blog.cloudflare.com/containers-are-available-in-public-beta-for-simple-global-and-programmable/ · https://developers.cloudflare.com/containers/pricing/ · https://kentcdodds.com/blog/offloading-ffmpeg-with-cloudflare
- Stream captions: https://blog.cloudflare.com/stream-automatic-captions-with-ai/ · https://developers.cloudflare.com/stream/pricing/
- Whisper on Workers AI: https://developers.cloudflare.com/workers-ai/models/whisper-large-v3-turbo/
- PayMongo: https://www.paymongo.com/products/accept-payments/payments-api
- Wise: https://wise.com/us/blog/wise-payment-gateway · https://docs.wise.com/guides/developer
- Remotion SSR/licensing: https://www.remotion.dev/docs/compare-ssr
