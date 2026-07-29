# CLAUDE.md — ocr-microservice

Orientation for any AI agent working in this repo. Read `README.md` for the full
contract; this file is the short version plus the traps.

## What this is

Stateless HTTP OCR service. Gemini Flash Vision, mixed English + Sinhala.
Live at `https://ocr-microservice-gamma.vercel.app`.

Small repo, few files, no database. `src/app.ts` holds the routes,
`src/gemini-ocr.ts` holds the one call that matters.

## Who depends on this — and why that raises the bar

**BookLets** — the portfolio's **canonical financial system of record** — calls
`POST /ocr` with `mode: 'receipt'` and turns the result into DRAFT journal entries.
A wrong extraction here becomes a wrong number in a ledger.

**WhatHappen** calls it with `mode: 'text'` for chat screenshots.

Neither caller can see inside this service. Anything that changes the response shape,
the confidence semantics, or the error format is a **breaking change to a financial
pipeline**, however small it looks from in here.

## The four things that actually bite

**1. Quota is the #1 failure mode.** A free-tier `GEMINI_API_KEY` is quota-limited and
bulk imports blow through it, getting `429 RESOURCE_EXHAUSTED`. Limits are per Google
Cloud *project*, vary by *model*, apply across several *dimensions* at once (RPM / TPM /
RPD) and change — so read the live figure from the `429` body or AI Studio rather than
assuming one. (The 2026-07-29 incident body reported `limit: 20, model:
gemini-3.5-flash`; BookLets called 225 receipts unreadable when the key had simply run
out.) **If a caller reports mass failure, check for `429` in the body before suspecting
the images.** Caller-side pacing helps but cannot raise a quota — the fix is a
billing-enabled key.

**2. Upstream errors are re-wrapped as our 500.** `extractText` throws with the upstream
status embedded in the *message*, and `app.ts` returns that as `500 { error }`. So an
upstream 429 reaches callers as an HTTP 500 whose body contains "429". **Never classify
this service's failures on status code alone — parse the body.** BookLets'
`src/lib/ocr-errors.ts` is the reference implementation.

**3. `text` is a STRING, even in receipt mode.** The response is always
`{ text, confidence }`. In `mode: 'receipt'` the extraction is JSON *inside* `text` and
the caller must parse it. There is **no top-level `extraction` key**. BookLets' smoke
test asserted `body.extraction` for months — a key that has never existed — so it could
not pass even against a healthy service, and the outage went unnoticed. Do not
"helpfully" add an `extraction` key: two callers parse the current shape.

**4. `GEMINI_API_BASE` is Google-shaped, not OpenAI-shaped.** The URL pattern
(`/models/{model}:generateContent?key=`), the request body (`contents`/`parts`/
`inlineData`) and the response path (`candidates[0].content.parts[0].text`) are all
Gemini-native. Repointing that variable at OpenRouter or any OpenAI-compatible gateway
will fail — that needs a provider adapter, not an env change.

## Conventions

- **TypeScript, strict.** Run `npm run type-check` before committing.
- **Prompts live in `src/gemini-ocr.ts`.** They encode real requirements, not
  preferences: Sinhala transliterated for vendor names but preserved in script for chat
  text; an unreadable date must be `""` and never guessed; `totalAmount` must be a number.
  Changing prompt wording changes ledger data — treat it as a behavioural change.
- **`confidence` is load-bearing — and there are two of them.** The authoritative value
  is the one *inside* the `text` JSON (the model's own estimate); BookLets parses it,
  clamps it to [0, 1] and stores it as `agentConfidence` on the journal entry, which is
  what gets gated on. The response's **top-level** `confidence` is a hardcoded constant
  (`0.9` for receipts, `0.95` for text) and says nothing about the extraction — it is
  read only as a fallback when `JSON.parse(text)` fails. Don't fabricate or flatten the
  inner value, and don't let a caller gate on the outer one.
- **Never log or echo `GEMINI_API_KEY`.** It sits in a query string; keep it out of error
  messages and logs.
- `npm run test:harness` makes **real API calls** and spends real quota.

## Deploying

Vercel; `vercel.json` routes everything to `src/index.ts`, which switches between
`listen()` and exporting a handler based on the `VERCEL` env var.

Rotating `GEMINI_API_KEY` is an environment change plus a redeploy — **no code change** —
and it is the fastest remedy for a quota incident.
