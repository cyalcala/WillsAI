# 05 — Costing

Rates below are the published Cloudflare prices as of research date (2026-07-04); marked ~ where approximate. Re-verify at implementation time.

## 1. Platform unit prices

| Service | Price | Included in $5/mo Workers Paid |
|---|---|---|
| Workers Paid plan | $5/mo flat | baseline requests/CPU |
| Containers CPU | $0.000020 per vCPU-second (**active CPU only**) | 375 vCPU-minutes/mo |
| Containers memory | $0.0000025 per GiB-second (provisioned while running) | 25 GiB-hours/mo |
| Containers disk | $0.00000007 per GB-second | 200 GB-hours/mo |
| R2 storage | $0.015 per GB-month | 10 GB free |
| R2 operations | Class A $4.50/M, Class B $0.36/M | 1M/10M free |
| **R2 egress** | **$0 — free** | the reason this product is viable on CF |
| Workers AI (Whisper turbo) | ~$0.0005 per audio minute (neuron-based) | 10k neurons/day free |
| Queues | $0.40 per million operations | 1M free |
| D1 / KV | effectively free at our scale | — |
| Claude API (plan step) | Haiku ≈ $0.01–0.03/job, Sonnet ≈ $0.05–0.15/job | — |
| Stream (deferred) | $5 per 1,000 min stored + $1 per 1,000 min delivered | — |

## 2. Per-job unit economics

### Upload mode — 3-minute 1080p video, captions + overlays + background effect
Assumes a 4 vCPU / 8 GiB container instance, ~5 min active processing (probe + proxy + final render):

| Item | Math | Cost |
|---|---|---|
| Container CPU | 4 vCPU × 300 s × $0.00002 | $0.024 |
| Container memory | 8 GiB × 300 s × $0.0000025 | $0.006 |
| Container disk | 20 GB × 300 s × $0.00000007 | $0.0004 |
| Whisper captions | 3 audio-min × ~$0.0005 | $0.0015 |
| Claude edit-plan | Haiku/Sonnet structured plan | $0.02–0.10 |
| R2 storage (1 GB raw+output, 1 mo) | 1 × $0.015 | $0.015 |
| R2 ops + Queues | noise | <$0.005 |
| **Total infra per job** | | **≈ $0.07–0.15** |

### Prompt mode — 60-second generated video
Adds generative assets on top of the ~$0.05 pipeline cost:

| Asset strategy | Extra cost | Total |
|---|---|---|
| Free stock only (Pexels/Pixabay + free TTS) | ~$0 | ≈ $0.05–0.15 |
| AI images animated (FLUX ~$0.03–0.05/img × 8–10) | ~$0.30–0.50 | ≈ $0.40–0.65 |
| AI video gen (Kling/Veo, $0.10–0.50 per sec of gen footage) | $2–6 | ≈ $2–6 |

(Consistent with OpenMontage's reported $0.15–$3 per production.)

## 3. Monthly scenarios

| Scenario | Jobs/mo | Compute+AI | R2 (cumulative) | Fixed | ~Total |
|---|---|---|---|---|---|
| Dev/MVP | 50 test jobs | ~$5 (mostly inside included quotas) | <10 GB free | $5 | **~$5–10/mo** |
| Early traction (100 users) | 500 upload-mode | ~$40–75 | 100 GB → $1.50 | $5 | **~$50–85/mo** |
| Growth (1k users) | 5,000 mixed | ~$400–900 | 1 TB → $15 | $5 | **~$450–950/mo** |

Storage note: enforce retention (raw uploads auto-delete after 7–30 days, outputs after 90 unless the user keeps them) or R2 becomes the dominant line item.

## 4. Non-infra costs

| Item | Cost |
|---|---|
| PayMongo fees | ~2.0–2.5% per GCash txn; ~3.5% + ₱15 cards (verify at signup) |
| Wise Business | free account; small conversion fees when moving currency |
| Domain | ~$10/yr |
| Claude Code (build-time) | your existing subscription |
| PH business registration (DTI + BIR) for PayMongo onboarding | ~₱1–3k one-time |

## 5. Pricing → margin sanity check

Sell credits so that:

- **Upload-mode job retails ≈ ₱20–40 ($0.35–0.70)** vs infra $0.07–0.15 → ~5× gross margin.
- **Prompt-mode (stock assets) ≈ ₱60–120**; **prompt-mode (AI video gen) ≈ ₱300–600** vs $2–6 infra → ~2–3× margin.
- Credit packs ₱299 / ₱999 / ₱2,999; free tier = 3 watermarked 720p jobs/mo.

At 100 paying users averaging ₱500/mo → ₱50k (~$850) revenue vs ~$60–90 infra + ~₱1,200 PayMongo fees → healthy from the first real cohort. Biggest cost risk is **AI video generation in prompt mode** — always quote credits *before* the job runs and hard-cap spend via the per-job budget guard.
