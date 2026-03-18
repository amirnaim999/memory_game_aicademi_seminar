# Run E2E Tests — MemoryGame (Playwright)

Run end-to-end browser tests for the full game flow using **Playwright**.

---

## Steps

### 1. Check Prerequisites

```bash
npx playwright --version
```

If not installed:
```bash
npm install -D @playwright/test @axe-core/playwright
npx playwright install chromium
```

### 2. Run E2E Tests

The dev server starts automatically (`webServer` configured in `playwright.config.ts` for port 5173).

```bash
npx playwright test                              # All tests
npx playwright test tests/e2e/tray-game.spec.ts  # Tray game flow only
npx playwright test tests/e2e/navigation.spec.ts # Navigation only
```

### 3. Report Results

```
## E2E Test Results — MemoryGame

**Status:** PASS / FAIL
**Date:** [today]
**Base URL:** http://localhost:5173

**Tests run:** X
**Passed:** X
**Failed:** X

### Game Flow Tests (Q001–Q007)
| ID | Scenario | Status |
|----|----------|--------|
| Q001 | Full tray game — happy path (Medium) | ✅ / ❌ |
| Q002 | Wrong answer path | ✅ / ❌ |
| Q003 | Partial correct answer | ✅ / ❌ |
| Q004 | Timer expiry during study | ✅ / ❌ |
| Q005 | Easy difficulty | ✅ / ❌ |
| Q006 | Hard difficulty | ✅ / ❌ |
| Q007 | Expert difficulty | ✅ / ❌ |

### Responsive Tests (Q008–Q009)
| ID | Viewport | Status |
|----|----------|--------|
| Q008 | Mobile 375px | ✅ / ❌ |
| Q009 | Tablet 1024×768 | ✅ / ❌ |

### Persistence & Navigation (Q010–Q013)
| ID | Scenario | Status |
|----|----------|--------|
| Q010 | localStorage persistence | ✅ / ❌ |
| Q011 | Play Again flow | ✅ / ❌ |
| Q012 | Home from results | ✅ / ❌ |
| Q013 | Browser back mid-game | ✅ / ❌ |

### Accessibility (Q014–Q017)
| ID | Scenario | Status |
|----|----------|--------|
| Q014 | Keyboard nav — answer grid | ✅ / ❌ |
| Q016 | Reduced motion | ✅ / ❌ |
| Q017 | axe-core audit (0 critical) | ✅ / ❌ |

### Failures
| Test | Error | Screenshot |
|------|-------|-----------|
| `test_name` | [reason] | `tests/screenshots/[file]` |

### Summary
[Are all game flows stable? Any viewport-specific issues? Safe to ship?]
```

---

## Useful Playwright Commands

```bash
npx playwright test                    # Run all tests
npx playwright test --debug            # Step-through debugging
npx playwright test --ui               # Interactive UI
npx playwright test --project=chromium # Single browser
npx playwright show-report             # View HTML report

# Run with specific viewport
npx playwright test --project=mobile   # If mobile project configured

# Run accessibility tests only
npx playwright test -g "accessibility"
```

---

## Test File Locations

| File | Purpose |
|------|---------|
| `tests/e2e/tray-game.spec.ts` | Full tray memory game flows (Q001–Q007) |
| `tests/e2e/navigation.spec.ts` | Routing, back button, deep links (Q012–Q013) |
| `tests/e2e/responsive.spec.ts` | Viewport-specific tests (Q008–Q009) |
| `tests/e2e/accessibility.spec.ts` | Keyboard nav, axe-core (Q014–Q017) |
| `tests/e2e/persistence.spec.ts` | localStorage, settings (Q010–Q011) |
| `tests/screenshots/` | Failure screenshots |

---

## Config

- **Config file:** `playwright.config.ts`
- **Base URL:** `http://localhost:5173`
- **Dev server:** auto-started via `webServer` config
- **Browsers:** Chromium (default). Uncomment Firefox/Mobile in config for cross-browser.
