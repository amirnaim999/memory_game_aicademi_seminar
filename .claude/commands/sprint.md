# Sprint Management — MemoryGame

Quick sprint operations. Use this for sprint status checks, opening/closing sprints, and generating reports.

---

## What Do You Need?

### A) Sprint Status Report

Read the current sprint artifacts and produce a status report:

1. Read `docs/sprints/sprint_01/sprint_01_index.md` — scope and exit criteria
2. Read `docs/sprints/sprint_01/todo/sprint_01_dev_todo.md` — count task statuses
3. Read `docs/sprints/sprint_01/todo/sprint_01_qa_todo.md` — count test statuses

Output:
```
## Sprint Status — Sprint 01

**Goal:** Core Tray Memory Mode + App Shell
**Window:** 2026-03-18 → 2026-03-31
**Status:** PLANNING / IN PROGRESS / CLOSING / CLOSED

### Dev Progress
| Status | Count |
|--------|-------|
| ✅ Done | X / 26 |
| 🔄 In Progress | X |
| ⬜ Not Started | X |
| 🚫 Blocked | X |

### QA Progress
| Status | Count |
|--------|-------|
| ✅ Passing | X / 27 |
| ❌ Failing | X |
| ⬜ Not Run | X |

### Exit Criteria
- [ ] Full game loop playable
- [ ] All 4 difficulties work
- [ ] Engine coverage ≥80%
- [ ] E2E happy path passing
- [ ] Zero P0/P1 bugs
- [ ] Mobile responsive (375px)
- [ ] Code reviewed
- [ ] Demo-ready

### Top Risks
1. [risk]
2. [risk]

### Recommendation
[On track / At risk / Blocked — what needs attention]
```

---

### B) Open Next Sprint

To open Sprint 02:
1. Create `docs/sprints/sprint_02/` directory structure
2. Create `sprint_02_index.md` with scope from PRD (Card Match + Pattern Memory + i18n)
3. Create `todo/sprint_02_dev_todo.md` — dev tasks
4. Create `todo/sprint_02_qa_todo.md` — QA scenarios
5. Create empty `reports/` and `reviews/` folders
6. Update `CLAUDE.md` current sprint reference
7. Pull any deferred items from Sprint 01

---

### C) Close Current Sprint

To close Sprint 01:
1. Run all tests (`/project:test` + `/project:e2e`)
2. Verify exit criteria in sprint index
3. Fill in `reports/sprint_01_report.md` — what shipped, what didn't, metrics
4. Fill in `reviews/sprint_01_review.md` — Good/Bad/Ugly, action items, tech debt
5. Update sprint index status to CLOSED
6. Update `CLAUDE.md` to point to next sprint
7. Create Sprint 02 skeleton (if not already created)
8. Get FOUNDER go/no-go

---

### D) Generate Sprint Report

Fill in the sprint report template at `docs/sprints/sprint_01/reports/sprint_01_report.md` by:
1. Counting completed vs planned tasks from the dev TODO
2. Counting passing vs planned tests from the QA TODO
3. Checking coverage from last test run
4. Listing any open bugs
5. Identifying carryover items for the next sprint

---

## Sprint Roadmap

| Sprint | Goal | Status |
|--------|------|--------|
| **01** | Core Tray Memory mode + App Shell | PLANNING |
| 02 | Card Match + Pattern Memory + Hebrew/RTL + Sound | Backlog |
| 03 | Category Challenge + Shopping List + Polish | Backlog |
