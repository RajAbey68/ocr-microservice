# ocr-microservice

Stateless HTTP OCR service. Extracts text from images and PDFs using **Gemini Flash
Vision**, with first-class support for **mixed English + Sinhala** content.

Deployed on Vercel at **https://ocr-microservice-gamma.vercel.app**.

---

## ⚠️ Read this first: the free-tier quota trap

**This service calls Google's Generative Language API with its own `GEMINI_API_KEY`.
If that key is on the FREE TIER, it allows roughly 20 requests per minute.**

A bulk import of a few hundred images exhausts that in seconds, and every request after
it returns `429 RESOURCE_EXHAUSTED`. The extraction itself is *fine* — the same image
that fails under load succeeds seconds later at high confidence.

This has already caused one production incident:

> **2026-07-29 — BookLets.** A 225-receipt WhatsApp import reported *"0 imported · 225
> couldn't be read"*. The receipts were perfectly legible. The key was on the free tier,
> the batch blew through the quota, and BookLets flattened the resulting `429`s into a
> verdict on the photographs. See BookLets PR #136.

**If a caller reports mass OCR failure, check for `429` / `RESOURCE_EXHAUSTED` in the
response body BEFORE suspecting the images.**

The fix is to point `GEMINI_API_KEY` at a **billing-enabled** Google Cloud project.
Pacing and retries on the caller side make a large import slow; they cannot make it fit.

---

## Architecture

```
  BookLets  ─┐
             ├──▶  POST /ocr       ──▶  Gemini Flash Vision
  WhatHappen ─┘         /ocr/pdf         (generativelanguage.googleapis.com)
                        /health
```

Stateless. No database, no queue, no auth. One request in, one extraction out.
Horizontal scaling is free; the **only** shared resource is the Gemini API quota,
which is exactly why that quota is the documented failure mode above.

| File | Role |
|------|------|
| `src/index.ts` | Standalone server entry (also the Vercel handler — see `vercel.json`) |
| `src/app.ts` | Express app + routes. No server start, so it is importable by both |
| `src/gemini-ocr.ts` | The Gemini call, prompts, and response cleaning |
| `src/pdf-utils.ts` | PDF text extraction, and page→image rendering when a PDF has no text layer |
| `tests/ocr-harness.ts` | Manual harness — `npm run test:harness` |

---

## Who calls this, and for what

| Caller | Endpoint | Mode | What it does with the result |
|--------|----------|------|------------------------------|
| **BookLets** (`src/lib/gemini-ocr.ts`) | `POST /ocr` | `receipt` | Parses the JSON, creates a **DRAFT** journal entry awaiting four-eyes approval. Rejects a zero/negative amount rather than posting garbage. |
| **WhatHappen** | `POST /ocr` | `text` | Raw chat-screenshot text, Sinhala preserved in original script. |

BookLets is the **canonical financial system of record**, so a wrong extraction here
becomes a wrong ledger entry. That is why `mode: 'receipt'` asks for a confidence score
and why every downstream entry lands as DRAFT rather than POSTED.

---

## API

### `POST /ocr`

```jsonc
// request
{
  "imageBase64": "…",            // required; data-URI prefix is stripped automatically
  "mimeType": "image/jpeg",      // optional; sniffed from magic bytes when omitted
  "mode": "receipt"              // "receipt" | "text"  (default: "text")
}
```

```jsonc
// response — 200
{ "text": "…", "confidence": 0.9 }
```

> ### ⚠️ The contract gotcha — `text` is always a STRING
>
> In `mode: "receipt"` the response is **still** `{ text, confidence }`. The extraction is
> a **JSON string inside `text`**, which the caller must `JSON.parse`. There is **no
> top-level `extraction` key** and there never has been.
>
> ```jsonc
> {
>   "text": "{\"vendorName\":\"SPAR\",\"date\":\"2026-07-12\",\"totalAmount\":1550.00,\"categorySuggestion\":\"Groceries\",\"confidence\":1.0}",
>   "confidence": 0.9
> }
> ```
>
> BookLets' live smoke test asserted `body.extraction` for months. That key does not
> exist, so the test could not pass **even against a perfectly healthy service** — which
> is part of why the outage above went unnoticed. `{ extraction }` is BookLets' *internal*
> shape, built after it parses `text`. Do not confuse the two.

Parsed `text` in `receipt` mode:

| Field | Type | Notes |
|---|---|---|
| `vendorName` | string | Sinhala vendor names are transliterated to Latin |
| `date` | string | `YYYY-MM-DD`, or `""` when not visible/ambiguous — never guessed |
| `totalAmount` | number | Not a string. `0` means "could not read" |
| `categorySuggestion` | string | One of: Groceries, Dining, Utilities, Transport, Office Supplies, Accommodation, Healthcare, Entertainment, Other |
| `confidence` | number | 0.0–1.0, the model's own certainty |

In `text` mode, `text` is the raw extracted text. Sinhala is returned **in Sinhala
script**, not transliterated and not translated.

**Errors** return `500 { "error": "…" }`. The message embeds the upstream status and
body, so an upstream `429` surfaces as a 500 whose *body* says `429`. Callers must
therefore classify on the **body**, not the status — see BookLets `src/lib/ocr-errors.ts`
for a working implementation.

### `POST /ocr/pdf`

`{ pdfBase64 }` → `{ text, pages[], confidence, totalPages }`.

Tries the PDF's text layer first (cheap, no API call). Only if the text layer is
effectively empty (<50 chars/page) does it render pages to images and OCR each one.

### `GET /health`

`{ status, service, version }`. No dependency check — it does **not** verify the Gemini
key or quota, so a 200 here does not mean OCR works.

---

## Configuration

All via environment variables. See `.env.example`.

| Variable | Required | Default | Notes |
|---|---|---|---|
| `GEMINI_API_KEY` | **yes** | — | Free tier ≈20 rpm. **Use a billing-enabled key for bulk work.** |
| `GEMINI_OCR_MODEL` | no | `gemini-3.5-flash` | |
| `GEMINI_API_BASE` | no | `https://generativelanguage.googleapis.com/v1beta` | Google-shaped URL. **Not** OpenAI/OpenRouter compatible — pointing this at OpenRouter will not work without an adapter, because the request and response bodies differ. |
| `GEMINI_OCR_TIMEOUT_MS` | no | `60000` | |
| `OCR_PORT` | no | `3099` | Standalone server only |

---

## Local development

```bash
npm install
echo 'GEMINI_API_KEY=…' > .env
npm run dev                 # watch mode on :3099
npm run type-check
npm run test:harness        # manual OCR harness (makes real API calls)
```

```bash
curl -X POST http://localhost:3099/ocr \
  -H 'content-type: application/json' \
  -d '{"imageBase64":"'"$(base64 -w0 receipt.jpg)"'","mode":"receipt"}'
```

## Deployment

Vercel, per `vercel.json` — all routes funnel to `src/index.ts`, which detects the
`VERCEL` env var and exports the handler instead of listening on a port.

Set `GEMINI_API_KEY` in the Vercel project's environment variables. **Changing it does
not require a code change — only a redeploy**, which is the fastest route out of a quota
incident.
