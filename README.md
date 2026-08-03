# BLESD ATLAS PRIME X : OMEGA EXECUTION VERIFIED

See docs/azure-setup.md for environment and Azure Postgres setup.

Quickstart (local)
1. Install pnpm: npm i -g pnpm@latest
2. Install dependencies: pnpm install
3. Start dev: pnpm dev
   - apps/command-center: http://localhost:3000
   - apps/atlas-engine: http://localhost:4000 (NestJS)

Repository layout: apps/command-center (Next.js 14 App Router), apps/atlas-engine (NestJS), packages/ui (shared components), schema/schema.sql, .github workflows.
