# Agent Instructions

## Deployment (MANDATORY — user rule)
- THIS IS A DEV-ONLY REPOSITORY. Nothing from EMS-dev is ever deployed to production.
  - NEVER deploy, build-and-copy to `powerems-web`, push to Vercel/GitHub Pages, or publish anywhere from this repo.
  - Changes here are only committed + pushed to `Vickskamble/ems-dev` (`main`).
  - Production deployments happen ONLY from the production repo (`C:\Users\PC3\Energy-Management-System`).
- NEVER store keys/secrets in this repo: no `.env` values, no `assets/env`, no Android keystore/`key.properties`, no GitHub Actions secrets. CI uses placeholder env only.
- Do NOT build APK or Windows installer after every change. Build them ONLY when the user explicitly asks.

## Lint / Typecheck Commands
- `dart analyze lib/` — quick Dart analysis of `lib/` only (faster)
- `flutter pub get` — resolve dependencies
- `flutter analyze --no-pub` — full Flutter analysis (skip pub get)
- `flutter analyze` — full Flutter analysis with pub get

## Data Safety (MANDATORY — user rule, never skip)
- NEVER delete/update/overwrite any production data (Supabase tables, user rows, files) without:
  1. Taking a full backup first (export the affected rows to a timestamped JSON/CSV file and keep it).
  2. Asking the user for explicit confirmation with the exact scope (table, filter, row count).
- Only proceed with the destructive operation after the user explicitly approves.
- If a backup is impossible (e.g., no records readable before delete), say so and stop — do not delete.
- When querying counts, use `Prefer: count=exact` and read `Content-Range` correctly (`start-end/total` — a `*` total means the count was NOT verified; never assume 0).
