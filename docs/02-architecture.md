# 02 — Architecture

All-in on the Cloudflare suite, per the project brief. One platform, one bill, zero egress fees on video bytes (R2), and Containers (GA since April 2026) give us real FFmpeg compute next to storage.

## 1. Component map

```
┌────────────────────────────────────────────────────────────────────────┐
│                              CLOUDFLARE                                │
│                                                                        │
│  ┌──────────────┐   ┌───────────────────┐    ┌──────────────────────┐ │
│  │  Web App     │──▶│  API Worker       │───▶│  D1 (SQLite)         │ │
│  │  (Workers    │   │  Hono + TS        │    │  users/jobs/ledger   │ │
│  │  static      │   │  auth, jobs,      │    └──────────────────────┘ │
│  │  assets,     │   │  presigned URLs,  │    ┌──────────────────────┐ │
│  │  React)      │   │  payment webhooks │───▶│  KV (sessions/config)│ │
│  └──────┬───────┘   └───────┬───────────┘    └──────────────────────┘ │
│         │ direct            │ enqueue                                  │
│         │ multipart         ▼                                          │
│         │ upload    ┌───────────────────┐                              │
│         │           │  Queues           │                              │
│         │           └───────┬───────────┘                              │
│         ▼                   ▼                                          │
│  ┌──────────────┐   ┌───────────────────┐    ┌──────────────────────┐ │
│  │  R2          │◀─▶│  Workflows        │───▶│  Agent (Agents SDK,  │ │
│  │  raw/assets/ │   │  durable pipeline │    │  Durable Object)     │ │
│  │  outputs     │   │  orchestrator     │    │  Claude API +        │ │
│  └──────┬───────┘   └───────┬───────────┘    │  OpenProse programs  │ │
│         │                   │                └──────────────────────┘ │
│         │                   ▼                                          │
│         │           ┌───────────────────┐    ┌──────────────────────┐ │
│         │           │  Containers       │───▶│  Workers AI          │ │
│         │           │  render plane:    │    │  Whisper (captions)  │ │
│         │           │  FFmpeg + Bun     │    │  (opt: img models)   │ │
│         │           │  compositor       │    └──────────────────────┘ │
│         │           └───────────────────┘                              │
│         ▼                                                              │
│  ┌──────────────┐                                                      │
│  │  Stream      │  (optional) proxy preview playback                   │
│  └──────────────┘                                                      │
└────────────────────────────────────────────────────────────────────────┘
   ▲                                    ▲
   │ PayMongo webhooks (GCash/cards)    │ Claude API (agent planning)
   │ Wise Business (intl bank transfer) │ FAL/ElevenLabs etc. (opt. gen assets)
```

## 2. Component decisions

| Concern | Choice | Why |
|---|---|---|
| Web frontend | React + Vite served as Workers static assets | Single deploy surface; Pages is being folded into Workers |
| API | **Hono** on Workers, TypeScript | Tiny, idiomatic on workerd; typed RPC to the rest |
| Local dev/tooling | **Bun** (test runner, scripts) + wrangler | Bun is the dev-and-container runtime; Workers themselves run workerd — Bun is *not* the production API runtime |
| Job orchestration | **Cloudflare Workflows** | Durable, step-level retry/checkpoint — exactly the shape of a multi-step render pipeline |
| Work dispatch | **Queues** | Decouples API from pipeline; backpressure for renders |
| Render plane | **Containers** (GA): image with FFmpeg + Bun compositor service | Only Cloudflare compute that can run real FFmpeg; billed on active CPU only |
| Agent | **Agents SDK** (Durable Object) + Claude API | Stateful per-job agent, WebSocket status to client, scheduled follow-ups |
| Captions | **Workers AI Whisper** (`whisper-large-v3-turbo`) | Cheap, no GPU to manage; output → SRT/VTT/ASS |
| Video storage | **R2** | Zero egress — decisive for a download-heavy product |
| Metadata | **D1** | Relational fits jobs/ledger; small scale for a long time |
| Preview playback | **Stream** (deferred) | Nice HLS preview + free AI captions, but billed per-minute stored/delivered — start with R2 + `<video>` and revisit |
| Payments | **PayMongo** (GCash, Maya, cards) + **Wise Business** (intl transfers) | See docs/04 |

## 3. The render container

One OCI image, deployed via wrangler, instance type ~`standard` (≥4 GiB RAM for 1080p):

```
FROM oven/bun:alpine        # Bun runtime for the compositor service
RUN apk add ffmpeg fontconfig ttf-dejavu   # ffmpeg with libass for caption burn-in
COPY compositor/ /app       # TS service: HTTP control plane + plan executor
```

The compositor exposes a tiny HTTP API (called by the Workflow via the Container binding):

- `POST /probe` — ffprobe metadata
- `POST /audio` — extract audio track → R2 (for Whisper)
- `POST /render` — takes an **EditPlan JSON** + R2 keys, executes:
  - background effects: ffmpeg filter graphs (`gblur`, `colorchannelmixer`, LUTs, `chromakey`)
  - overlays: `overlay`, `drawtext`, animated PNG/WebM asset compositing
  - captions: ASS subtitles via `libass` (styled burn-in) or sidecar SRT/VTT
  - encode: H.264/AAC presets per aspect ratio; low-res proxy first for preview
- Streams progress lines → Workflow → Agent DO → client WebSocket.

**Why ffmpeg-first, not Remotion-first:** Remotion requires a paid company license (>3 employees) and needs headless Chrome (heavy in containers). FFmpeg + ASS + filter graphs covers captions/overlays/effects for v1 at a fraction of the weight. If we later need React-composed motion graphics, **Revideo** (open source) is the drop-in candidate. See docs/03.

## 4. Pipeline as a Workflow

```ts
// pseudocode shape of the render Workflow
export class RenderJob extends WorkflowEntrypoint {
  async run(event, step) {
    const meta   = await step.do('probe',    () => container.probe(input));
    const audio  = await step.do('audio',    () => container.extractAudio(input));
    const words  = await step.do('whisper',  () => ai.run('whisper-large-v3-turbo', audio));
    const plan   = await step.do('plan',     () => agent.buildEditPlan({meta, words, prompt, preset}));
    await step.do('await-approval',          () => agent.waitForApproval(plan)); // skipped in auto mode
    const proxy  = await step.do('preview',  () => container.render(plan, {proxy: true}));
    const output = await step.do('render',   () => container.render(plan));
    await step.do('finalize',                () => db.completeJob(output) && notify(user));
  }
}
```

Each `step.do` is durably checkpointed — a container crash mid-render retries that step only.

## 5. Security & isolation

- Uploads/downloads only via **time-limited presigned R2 URLs**; per-user key prefixes (`u/{userId}/...`).
- PayMongo webhooks verified by signature; webhook handler is idempotent on `provider_ref`.
- Agent output (EditPlan) is **schema-validated** before it reaches ffmpeg — the plan is data, never shell strings; the compositor builds argv arrays itself (no shell interpolation → no injection from prompts).
- Upload validation: ffprobe in the container decides accept/reject (container is the sandbox); size/type limits enforced at presign time.
- Secrets in Workers Secrets / Secrets Store (Claude API key, PayMongo keys, R2 tokens).

## 6. Observability

- `job_events` table = per-step audit trail (mirrors OpenMontage's decision audit pattern).
- Workers Logs + Workflow instance status for ops.
- Budget guard: workflow aborts a job when `spent_cents > budget_cents` before invoking any paid model.
