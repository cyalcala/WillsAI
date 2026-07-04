# 04 — Payments: GCash + Wise

## 1. The key correction from research

The brief said "payment gateway is GCash and Wise." Research result:

- **GCash has no direct merchant API for small merchants** — you integrate it through a licensed aggregator. In PH the two serious options are **PayMongo** and **Xendit**.
- **Wise is explicitly not a payment gateway** (per Wise's own documentation). There is no Wise-hosted checkout, and PSD2 prevents programmatic payment-link creation with personal API tokens. Wise Business is a multi-currency *account*: it gives you local bank details (USD/EUR/GBP/AUD…) so international customers can pay by ordinary bank transfer cheaply.

So the design is: **PayMongo powers the checkout (GCash + cards + Maya); Wise receives international bank transfers for invoiced/B2B customers.**

## 2. Provider choice: PayMongo first

| | PayMongo | Xendit |
|---|---|---|
| Focus | Philippines | SEA multi-country |
| GCash | ✅ | ✅ |
| Also | Maya, GrabPay, cards, BillEase, online banking | broader SEA wallets |
| Integration | REST API, hosted Checkout Session, webhooks — hours-to-days | enterprise-grade, more surface |
| Fit | v1 (PH-first launch) | v2 if we expand SEA |

Typical PH aggregator fees (verify current schedule at signup): e-wallets ~2.0–2.5% per transaction; cards ~3.5% + ₱15. Payouts to your PH bank account on a rolling schedule.

## 3. Billing model: prepaid credits

Subscriptions via GCash are awkward (e-wallets are pull-payment-unfriendly); **prepaid credit packs** fit both the payment rails and the cost structure (every render has a marginal cost).

- Packs: e.g. ₱299 / ₱999 / ₱2,999 (≈ $5/$17/$50) → credits.
- Each job quotes a credit price *before* running (based on duration, resolution, generative-asset usage) and debits the append-only `credit_ledger` on completion; failed jobs auto-refund.
- Free tier: N watermarked 720p renders/month → conversion funnel.

## 4. Flows

### GCash / card checkout (automated)
```
1. POST /api/checkout {pack} → create PayMongo Checkout Session (server-side, secret key)
2. Redirect user to PayMongo-hosted page → user pays with GCash
3. PayMongo → POST /api/webhooks/paymongo (signed)
4. Verify signature → idempotency check on provider_ref → insert payments row
   → insert credit_ledger (+credits) → notify client
```
Never trust the redirect/return URL as proof of payment — only the verified webhook.

### Wise international (semi-manual, v1)
```
1. Customer requests invoice → we issue invoice with Wise USD/EUR local account details
2. Customer pays by bank transfer
3. Ops confirms receipt in Wise (API statement access is limited for PH-based
   accounts — manual check at first) → admin endpoint credits the ledger
```
Automate later only if volume justifies fighting the Wise API restrictions (statement access is unsupported outside US/CA/AU/NZ/SG/MY).

## 5. Compliance notes

- PayMongo onboarding requires PH business registration (DTI/SEC) — start the paperwork early; sandbox keys are available immediately.
- Store raw webhook payloads (`payments.raw_webhook_json`) for dispute/reconciliation.
- BIR: e-wallet income is taxable; keep the ledger export-friendly.

## Sources
- https://wise.com/us/blog/wise-payment-gateway (Wise: "not a payment gateway")
- https://docs.wise.com/guides/developer (API + PSD2/personal-token limitations)
- https://www.paymongo.com/products/accept-payments/payments-api
- https://kscode.dev/payment-gateway-integration-api-for-philippine-e-commerce-sites-2025/ (PayMongo vs Xendit)
