# Backend — Domain Rules — MemoryGame

> Tier-2 agent rules for the backend domain.
> These extend the root `AGENTS.md` with backend-specific guidance.

---

## Scope

Everything under `backend/` — currently **empty for v1**.

## v1 Status: No Backend

MemoryGame v1 is a fully client-side SPA with no server dependency. All data persists in localStorage via the storage abstraction layer (`src/lib/storage.ts`).

See ADR-004 in `docs/DECISIONS.md` for the rationale.

## Owner Tag

`[DEV:backend]`

## Future Backend (v2+)

When a backend is needed (cloud sync, user accounts, leaderboards), this directory will contain:

```
backend/
├── AGENTS.md          # This file
└── modules/
    ├── auth/          # User authentication
    ├── scores/        # Score sync + leaderboards
    └── _example/      # Reference module template
```

## Rules (When Backend Exists)

- Every module MUST have a `README.md` explaining what it does
- Every service function MUST have at least one unit test
- API endpoints MUST validate input
- No hardcoded secrets — use environment variables
- No direct database queries in route handlers — use service layer
- Storage abstraction layer (`src/lib/storage.ts`) is the integration point — backend sync replaces the localStorage implementation, not the interface
