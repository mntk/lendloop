# LendLoop — Project Instructions

## Security & Architecture Invariants
- Enforce all authentication, RBAC, and ownership checks inside Convex server functions (`convex/lib/auth.ts`, `convex/lib/domain.ts`), resolving callers strictly from `ctx.auth.getUserIdentity()`. Never trust client-supplied user IDs or roles.
- Keep unauthenticated tool queries strictly minimized via `projectPublicTool` (`_id`, `name`, `category` only).
- Sign and verify every Convex ↔ n8n HTTP exchange using HMAC-SHA256 with a ±300s replay window, constant-time comparison, and deterministic `idempotencyKey` values.
- Never commit secrets or credentials into code or `n8n/workflows/*.json`.
- Always read `convex/_generated/ai/guidelines.md` before modifying `convex/` functions.

## Key Commands (Windows PowerShell: use `npm.cmd`)
- Install dependencies: `npm.cmd ci`
- Typecheck: `npm.cmd run typecheck`
- Automated test suite: `npm.cmd test`
- Production build: `npm.cmd run build`
- Local Convex dev: `npx convex dev`
- Local Next.js dev: `npm.cmd run dev`
