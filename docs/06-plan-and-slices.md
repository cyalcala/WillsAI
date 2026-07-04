# 06 — Plan & Vertical Slices

## Strategy

Build in **vertical slices**: each slice is a thin end-to-end path that a real user could exercise, shipped to production on Cloudflare before the next slice starts. No horizontal layers ("first the whole backend, then the whole frontend") — every slice touches UI → API → pipeline → storage and leaves the product usable.

Working agreements:
- **Ponytail discipline:** before writing code, check if a platform feature, library, or deletion solves it.
- **OpenProse programs:** each slice gets a `.prose.md` workflow contract in `prose/` before implementation; the doc is the spec Fable 5 executes against.
- **Document-as-you-go:** every work session appends to `docs/00-worklog.md`; every slice ends with a commit + push to this repo and an ADR in `docs/adr/` if a decision was made.
- **TDD where it pays:** ledger math, plan-schema validation, webhook idempotency, ffmpeg argv builder — all test-first (Bun test runner).

## Slice 0 — Scaffolding & walking skeleton *(≈ 1–2 days)*
Monorepo with Bun workspaces: `apps/web` (React+Vite), `apps/api` (Hono Worker), `apps/compositor` (container service), `packages/shared` (types, EditPlan schema). Wrangler config for Workers + R2 + D1 + Queues bindings. CI: GitHub Actions → typecheck, test, deploy to a `staging` Cloudflare env. A `/health` endpoint deployed and reachable.
**Demo:** `curl https://api.willsai.dev/health` returns build SHA.

## Slice 1 — Upload → store → download *(≈ 2–4 days)*
Presigned R2 multipart upload from the browser; `jobs` + `assets` tables in D1; job list UI; presigned download of the (as-yet-untouched) file. Retention policy (auto-delete raw after 30 days).
**Demo:** upload a 500 MB MP4 from a phone, see it in "My projects", download it back. *This proves the whole data plane before any AI exists.*

## Slice 2 — Captions pipeline *(≈ 3–5 days)*
First Queue + Workflow + Container. Pipeline: extract audio (ffmpeg) → Whisper on Workers AI → word-timestamped transcript → SRT/VTT + styled ASS → burn-in render → output MP4 to R2. Caption style presets (font/color/position/karaoke-highlight). Simple transcript editor (fix words → re-render). Job status via polling first.
**Demo:** upload a talking video, download it back with styled burned-in captions. *This is already a sellable product (caption tools are a real market).*
**Eval gate:** Whisper accuracy on Taglish sample set; if weak, test `whisper-large-v3` vs turbo.

## Slice 3 — Overlays, effects, EditPlan *(≈ 4–6 days)*
Define the **EditPlan JSON schema** (timeline, layers, effects) in `packages/shared`. Compositor executes plans: logo/image overlays, text titles/lower-thirds, background blur/color-grade/chromakey, trims and transitions, aspect-ratio presets (9:16/1:1/16:9), low-res proxy preview before final render. Brand presets saved per project.
**Demo:** upload raw clip → pick preset → preview → download branded, captioned, vertical-cropped video.

## Slice 4 — The agent *(≈ 4–6 days)*
Agents SDK Durable Object + Claude API. Agent reads probe data + transcript + user prompt and emits a schema-validated EditPlan; user reviews/approves in UI (or auto mode). WebSocket live status from agent → browser. Prompt-mode v0: free stock assets (Pexels/Pixabay) + TTS voiceover → generated slideshow-style video through the same compositor. Per-job budget guard.
**Demo:** type "make this a punchy 30s vertical clip with captions and my logo" → agent plans → approve → download.

## Slice 5 — Accounts & billing *(≈ 3–5 days)*
Auth (email magic-link or OAuth). Credit ledger (append-only, tested). PayMongo Checkout Sessions (GCash/Maya/cards) + signature-verified idempotent webhooks. Job quoting: credits shown before run, debited on success, refunded on failure. Free tier with watermark. Wise Business details on an "international invoice" page (manual ops flow).
**Demo:** new user signs up, pays ₱299 via GCash sandbox, credits appear, renders a video, ledger balances.
**Prereq (start early, it's slow):** DTI/BIR registration for PayMongo live keys.

## Slice 6 — Launch hardening *(≈ 3–5 days)*
Rate limits, upload size enforcement, error UX and retries surfaced to users, `job_events` admin view, Workers Logs alerts, landing page, ToS/privacy, retention jobs, optional Stream-powered preview player. Load test: 10 concurrent renders.
**Demo:** public URL, a stranger can pay and produce a video unassisted.

## Sequence & effort

```
S0 ── S1 ── S2 ── S3 ── S4 ── S5 ── S6      total ≈ 20–33 working days
skeleton  data  captions  editor  agent  money  launch
```

Sellable checkpoints: after S2 (caption tool), after S4 (agent editor, manual billing), after S6 (self-serve SaaS).

## v2 backlog (not now)
Podcast → clips factory (OpenMontage's clip-factory pipeline shape), dubbing/localization, avatar spokesperson, Revideo motion-graphics templates, Xendit for SEA expansion, team accounts, template marketplace.
