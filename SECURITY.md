# Security Policy & Architecture

LendLoop is built around **server-enforced authorization**, **data minimization by construction**, and **authenticated asynchronous automations**.

## Enforced Security Controls

| Control | Implementation | Verification |
| --- | --- | --- |
| **Server-Side Authentication & RBAC** | Every Convex query and mutation resolves identity via `ctx.auth.getUserIdentity()` in `requireUser` / `requireAdminUser` (`convex/lib/auth.ts`); new accounts default to `"user"` and role elevation requires signed Clerk JWT claims or the non-public `internalMutation` `users:setRoleInternal` | `tests/rbac-and-domain.test.ts` |
| **IDOR & Ownership Guards** | Domain guards (`assertCanEditOwnToolOnly`, `assertCanManageTool`, `assertCanActOnLoanAsLender`) enforce owner/lender/admin boundaries server-side | `tests/rbac-and-domain.test.ts` |
| **Public Data Minimization** | Unauthenticated visitors query `tools.listPublicAvailable`, projected strictly to `{ _id, name, category }` via `projectPublicTool` (`status === "available"`) | `tests/rbac-and-domain.test.ts` |
| **Two-Way HMAC-SHA256 & Replay Defense** | Outbound webhooks (`convex/automation.ts`) and inbound HTTP endpoints (`convex/http.ts`) sign `${unixTimestamp}.${rawBody}` (or `${unixTimestamp}.GET:/api/n8n/overdue-loans`), enforce a `±300s` skew window, and verify digests in constant time (`timingSafeEqualBytes`) | `tests/hmac.test.ts` |
| **Idempotent Callbacks & DLQ** | Deterministic `idempotencyKey` (`notify:<eventId>`, `overdue:<loanId>:<YYYY-MM-DD>`) prevents duplicate writes on retries; n8n workflows route errors to `03-error-handler.json` with sensitive header scrubbing | `tests/rbac-and-domain.test.ts` |
| **Secret Hygiene** | Zero hardcoded credentials in code or exported n8n workflow JSONs (`$env.*` and Convex environment variables only) | `tests/n8n-workflows.test.ts` |
| **HTTP Response Hardening** | `next.config.ts` disables `X-Powered-By` and sets `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy`, and `Permissions-Policy` | `next.config.ts` |

## Automated Security Verification

```bash
npm test
npm run typecheck
```

## Reporting a Vulnerability

Please report security issues privately through GitHub Security Advisories / private vulnerability reporting on this repository rather than opening a public issue.
