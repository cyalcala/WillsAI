# 01 — System Design

## 1. Product concept

**WillsAI** is a video generation/editing agent delivered as SaaS. Two entry modes:

1. **Upload mode** — the customer uploads a raw video. The agent ingests it, applies background effects, asset overlays (logos, stickers, b-roll, lower-thirds), transitions, and burned-in or sidecar captions, then produces a downloadable finished video.
2. **Prompt mode** — the customer describes the video they want ("60-second product teaser for my coffee brand, upbeat, with captions"). The agent assembles it from generated/stock assets, then the same overlay/caption/render pipeline finishes it.

Both modes converge on a single **job pipeline**: `ingest → plan → transform → caption → compose → render → deliver`.

## 2. Target users & jobs-to-be-done

- **Social media creators / SMB marketers (PH + SEA first — hence GCash):** turn raw phone footage into captioned, branded clips for Reels/TikTok/Shorts.
- **Agencies / freelancers:** batch-process client footage with saved brand presets.
- **International clients (hence Wise):** pay invoices by bank transfer in USD/EUR/etc.

## 3. Functional requirements

| # | Requirement |
|---|---|
| F1 | Upload raw video (up to ~2 GB, resumable multipart) or submit a text prompt |
| F2 | Agent produces an **edit plan** the user can review/adjust before rendering (asset choices, effects, caption style) |
| F3 | Auto-captions from speech (Whisper), editable text, style presets, burn-in or `.srt`/`.vtt` sidecar |
| F4 | Overlays: image/logo watermark, text titles/lower-thirds, sticker/asset placement, background effects (blur, color grade, animated backgrounds, green-screen replacement) |
| F5 | Preview (low-res proxy) before final render |
| F6 | Download final MP4 (H.264/AAC; vertical 9:16, square 1:1, landscape 16:9 presets) |
| F7 | Accounts, project history, re-render with tweaks |
| F8 | Credits-based billing: GCash/cards/e-wallets via PayMongo checkout; Wise bank details for international invoices |
| F9 | Job status in real time (queued → processing → captioning → rendering → done) |

## 4. Non-functional requirements

- **Async by design** — renders take minutes; everything is a durable job, never a blocking HTTP request. Webhooks/WebSocket/polling for status.
- **Cost-bounded jobs** — every job carries a compute + AI-spend budget; the agent must stay within it (pattern borrowed from OpenMontage's budget controls).
- **Idempotent + resumable** — pipeline steps checkpoint to R2/D1 so a crashed render resumes, not restarts (Cloudflare Workflows gives this).
- **Region-friendly** — PH-heavy audience; Cloudflare edge keeps upload/download fast without picking a region.
- **Tenant isolation** — per-user R2 prefixes, signed URLs only, no public buckets.

## 5. Core user flows

### 5.1 Upload → edited video
```
User → [Web app] request upload → API issues R2 multipart presigned upload
     → client uploads directly to R2 (no video bytes through the API)
     → API creates Job (D1) → enqueue (Queue) → Workflow starts
Workflow: probe (ffprobe) → extract audio → Whisper captions (Workers AI)
        → agent builds edit plan (Claude) → user approves (or auto mode)
        → Container renders (ffmpeg + overlay compositor) → output to R2
        → notify user → presigned download link (+ optional Stream preview)
```

### 5.2 Prompt → generated video
Same pipeline, but the agent's *plan* step first sources assets: stock (Pexels/Pixabay/Unsplash — free), generated images (FLUX et al.), TTS voiceover, music. Asset spend is metered per job and priced into credits.

### 5.3 Purchase credits
```
User picks a credit pack → API creates PayMongo Checkout Session (GCash/card/Maya)
→ user pays in PayMongo-hosted page → PayMongo webhook → verify signature
→ credit ledger entry (D1) → balance updated
International/B2B: invoice with Wise Business local account details (USD/EUR/GBP)
→ manual/ops confirmation → ledger entry
```

## 6. Data model (D1, first cut)

```
users        (id, email, name, auth_provider, created_at)
projects     (id, user_id, title, brand_preset_json, created_at)
jobs         (id, project_id, mode[upload|prompt], status, input_key,
              plan_json, budget_cents, spent_cents, output_key,
              error, created_at, updated_at)
job_events   (id, job_id, step, status, detail_json, ts)      -- audit trail
assets       (id, user_id, kind[upload|generated|stock], r2_key,
              meta_json, created_at)
captions     (id, job_id, format[srt|vtt|ass], r2_key, edited bool)
credit_ledger(id, user_id, delta, reason[purchase|job|refund|manual],
              ref_id, created_at)                              -- append-only
payments     (id, user_id, provider[paymongo|wise], provider_ref,
              amount, currency, status, raw_webhook_json, created_at)
```

Balance = `SUM(credit_ledger.delta)` — never a mutable column. Every job debits the ledger with `ref_id = job.id`.

## 7. Agent design

The "brain" is a Claude-powered agent (Cloudflare **Agents SDK** on Durable Objects) whose workflows are authored as **OpenProse** (`.prose.md`) programs — declarative, reviewable, versioned pipeline contracts (inputs, outputs, invariants) rather than ad-hoc prompt chains. The agent:

1. Reads the job (probe data, transcript, user prompt/preset).
2. Emits a structured **EditPlan JSON** (timeline: cuts, overlays, effects, caption style) validated against a schema.
3. Never touches video bytes — the **render plane** (Containers running FFmpeg + a TypeScript compositor under Bun) executes the plan deterministically.

This separation (agent plans, deterministic executor renders) is the core lesson taken from OpenMontage's architecture — and it's what keeps per-job LLM cost small and renders reproducible.

## 8. Out of scope (v1)

- Live/real-time editing, collaborative timelines
- Mobile apps (responsive web only)
- Avatar/talking-head generation, dubbing/localization (v2 candidates — OpenMontage pipelines map to these)
- Team/organization accounts
