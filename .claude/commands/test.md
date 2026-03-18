# Run Test Suite — MemoryGame

Run the project's unit test suite using **Vitest** and report results.

---

## Steps

### 1. Run Unit Tests

```bash
npm run test
```

Or with coverage:

```bash
npm run test -- --coverage
```

### 2. Check Coverage Targets

| Domain | Target | Location |
|--------|--------|----------|
| Game engines | ≥80% | `src/engine/` |
| UI components | ≥60% | `src/components/`, `src/stores/` |

### 3. Report Results

```
## Unit Test Results — MemoryGame

**Status:** PASS / FAIL
**Date:** [today]

**Tests run:** X
**Passed:** X
**Failed:** X
**Skipped:** X

### Coverage
| Domain | Target | Actual | Status |
|--------|--------|--------|--------|
| `src/engine/` | ≥80% | XX% | ✅ / ❌ |
| `src/components/` | ≥60% | XX% | ✅ / ❌ |
| `src/stores/` | ≥60% | XX% | ✅ / ❌ |

### Failures (if any)
| Test | File | Error |
|------|------|-------|
| `test_name` | `path` | [reason] |

### Engine Test Summary
- trayEngine: X/Y passing
- matchEngine: X/Y passing (Sprint 02)

### Summary
[Is the engine logic reliable? Are components rendering correctly? Safe to ship?]

### QA TODO IDs Covered
Q018–Q024 (engine edge cases)
```

---

## If Tests Are Missing

Check the QA TODO at `docs/sprints/sprint_01/todo/sprint_01_qa_todo.md` for test scenarios that should exist but don't have corresponding test files yet. Flag them.

---

## Quick Reference

```bash
npm run test                    # Run all tests
npm run test -- --watch         # Watch mode
npm run test -- --coverage      # With coverage report
npm run test -- src/engine/     # Engine tests only
npm run test -- src/components/ # Component tests only
```
