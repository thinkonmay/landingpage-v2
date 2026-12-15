---
id: mem_06h7fvdw5nnw83vj
kind: fact
subject: "run commands"
by: thread
thread: th_06h7fs7gw4p3qss9
---

landing-page-v2 commands (verified 2026-12-15): npm ci; npm run dev (needs .env.local from .env.local.example, NEXT_PUBLIC_GOTRUE_ANON_KEY required, talks to a real gateway and real billing); npm run build (set SKIP_EXTERNAL_FETCH=1 offline; ignores type errors); npm run typecheck (TS7, the only type gate); npm run test (node --test, ~3,700 tests); npm run lint (12 gates); npm run check:budget (byte limits in scripts/remote-budget.json, margins of a few bytes); npx playwright test --project=mocked. No-backend UI preview: docker compose -f compose.preview.yaml up -d --build --wait.
