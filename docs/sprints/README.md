# Sprints — MemoryGame

> Each sprint gets its own folder: `sprint_01/`, `sprint_02/`, etc.

## Sprint Folder Structure

```
sprint_XX/
├── sprint_XX_index.md              # Sprint goals, scope, risks, status
├── todo/
│   ├── sprint_XX_dev_todo.md       # Dev task list with acceptance criteria
│   └── sprint_XX_qa_todo.md        # QA test scenarios with expected results
├── reports/
│   └── sprint_XX_report.md         # What was delivered, metrics, carryover
└── reviews/
    └── sprint_XX_review.md         # Retrospective, Good/Bad/Ugly, action items
```

## Sprint Roadmap

| Sprint | Goal | Window | Status |
|--------|------|--------|--------|
| **01** | Core Tray Memory mode + App Shell | 2026-03-18 → 2026-03-31 | PLANNING |
| 02 | Card Match + Pattern Memory + Hebrew/RTL + Sound | TBD | Backlog |
| 03 | Category Challenge + Shopping List + Polish | TBD | Backlog |

## Workflow

1. **CTO** creates the sprint folder and fills in `sprint_XX_index.md`
2. **CTO** breaks PRD features into tasks: `sprint_XX_dev_todo.md` + `sprint_XX_qa_todo.md`
3. **DEV** works through dev tasks, checking them off
4. **QA** runs test scenarios from qa todo, reports bugs
5. **CTO** reviews code using Good/Bad/Ugly protocol
6. **CTO + QA** write the sprint report
7. **Team** does review/retro, carries over unfinished items

## Quality Gates (Sprint Exit)

Every sprint must meet these gates before closing:
- [ ] All planned Dev TODO tasks completed (or explicitly deferred with CTO approval)
- [ ] Engine unit test coverage ≥80%
- [ ] All E2E tests passing
- [ ] Zero P0 bugs
- [ ] Accessibility audit passing
- [ ] Performance targets met
- [ ] Code reviewed: Good/Bad/Ugly complete
- [ ] Demo verified by FOUNDER

## Naming Convention

- Sprint numbers are zero-padded: `sprint_01`, `sprint_02`, ...
- Files are prefixed with the sprint ID
- Dev and QA TODOs are separate files (agents read their own files)
- One sprint folder per sprint (don't reuse)
