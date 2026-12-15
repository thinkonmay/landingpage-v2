---
id: mem_06h7fvepefpk5f72
kind: lesson
subject: "windows checkout"
by: thread
thread: th_06h7fs7gw4p3qss9
---

landing-page-v2 is only green on Linux (CI: .github/workflows/ci.yml, Node 26). On a Windows checkout (2026-12-15): typecheck fails with 9 errors because components/landing/Art.tsx vs art.ts and components/mayLanding/KeepDemo.tsx vs keepDemo.ts differ only by case; 2 of 3,735 unit tests fail on Windows paths (lib/addonChargesPayRetired.test.ts, lib/i18nNamespaces.test.ts); npm run lint reports 6 of 12 gates failing though all 12 pass in CI. Trust CI, or WSL/Docker, for verification. next build may stop once with a Next security-upgrade notice; a rerun completes.
