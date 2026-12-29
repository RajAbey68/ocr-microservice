# AGENTS.md — Open Agent Harness contract

Repo: `RajAbey68/ocr-microservice`
Ticket: CAT-171 / C6F-81

This file is the shared contract for every agent that works in this repo.

## Stack

- Node.js + TypeScript
- Express OCR HTTP service
- Gemini Flash Vision via `@google/generative-ai`
- Image handling: `sharp`; PDF handling: `pdf-parse`
- Deploy target: Vercel (`vercel.json`)
- Default port: `3099` (`OCR_PORT`)

## Commands

Run these from the repository root after `npm ci`.

### Tests

```bash
npm run test:harness
```

This runs `tsx tests/ocr-harness.ts`. The harness starts the service, covers 10 OCR cases, then stops the server. Live OCR cases need `GEMINI_API_KEY` in the environment. Optional: `OCR_SERVICE_URL`, `OCR_PORT`, `SKIP_SERVER_START=1`.

### Lint

This repository has no lint script. The static check defined in `package.json` is:

```bash
npm run type-check
```

This runs `tsc --noEmit`.

### Build

```bash
npm run build
```

This runs `tsc` and writes `dist/`.

Local server:

```bash
npm start
```

## Rules

1. PR-only. Do not push to `main`. Open a pull request for every change. Do not merge without Raj's explicit approval.
2. No secrets. Never print, echo, log, or commit a secret, token, password, or API key. Read `GEMINI_API_KEY` from the environment only.
3. TDD. Write the named failing test first, then implement the change that makes it pass.
4. Two-fail stop. After two failed fix rounds, stop and report the failure. Do not keep retrying.
