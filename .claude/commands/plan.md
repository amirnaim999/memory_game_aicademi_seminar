# Force Plan Mode — MemoryGame

**STOP. Do not write any code yet.**

Before implementing anything, you must create a plan and get FOUNDER approval.

---

## Planning Steps

### 1. Understand the Request
- What is being asked?
- Which game mode / component / engine is involved?
- What are the acceptance criteria? (Check the sprint Dev TODO)
- What's unclear? (Ask the FOUNDER)

### 2. Read the Codebase
Check what exists before writing anything new:
- `src/engine/types.ts` — does the engine interface already define this?
- `src/engine/` — is there an existing engine that handles similar logic?
- `src/stores/` — does a store already manage this state?
- `src/components/` — is there a component that can be extended?
- `docs/ARCHITECTURE.md` — does the architecture account for this?

### 3. Classify the Change

| Type | Engine logic? | UI change? | Both? |
|------|:---:|:---:|:---:|
| Owner | `[DEV:engine]` | `[DEV:frontend]` | Both + `[CTO]` review |
| Location | `src/engine/` | `src/components/`, `src/pages/` | Multiple |
| Tests | Vitest unit | RTL + Playwright | All three |

### 4. Design the Approach

```
## Plan: [Feature / Task Name]

**Sprint Task ID:** T0XX
**Goal:** [What we're building]
**Owner:** [DEV:engine / DEV:frontend / both]

**Approach:**
1. [Step 1 — what to build first]
2. [Step 2 — what depends on step 1]
3. [Step 3 — integration / wiring]

**Engine changes (if any):**
- `src/engine/[file]` — [what changes to the interface/logic]

**Store changes (if any):**
- `src/stores/[file]` — [new actions, state shape changes]

**Component changes:**
- `src/components/[file]` — [new component or modification]
- `src/pages/[file]` — [page-level integration]

**Files to create:**
- `path/to/new/file` — [purpose]

**Risks:**
- [Risk 1 — and how to mitigate]
- [Risk 2]

**Tests needed:**
- Unit: [engine test scenarios]
- Component: [RTL test scenarios]
- E2E: [Playwright flow scenarios]
- QA TODO IDs affected: Q00X, Q00Y

**Accessibility impact:**
- [Any ARIA / keyboard / screen reader changes needed]
```

### 5. Wait for Approval
- Do NOT proceed until the FOUNDER says "go" or "approved"
- If they have feedback, update the plan first
- If the change is irreversible, FLAG it explicitly

---

**Remember:** A 10-minute plan saves hours of rework. Engine-first, then stores, then UI.
