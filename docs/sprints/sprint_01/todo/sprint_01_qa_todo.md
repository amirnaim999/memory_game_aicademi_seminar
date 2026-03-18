# Sprint 01 — QA TODO

> **Sprint:** 01 — Core Tray Memory Mode + App Shell
> **Owner:** QA Agent
> **Created by:** CTO
> **Date:** 2026-03-18

---

## Status Key

- `[ ]` — Not started
- `[~]` — In progress
- `[x]` — Done
- `[!]` — Blocked

---

## E2E Tests (Playwright)

| ID | Test Scenario | Steps | Expected Result | Framework | Status |
|----|---------------|-------|-----------------|-----------|--------|
| Q001 | **Full tray game — happy path (Medium)** | 1. Open app → 2. Click "Tray Memory" → 3. Select Medium difficulty → 4. Study tray (wait for timer) → 5. Identify 2 removed items → 6. Select correct items in answer grid → 7. Submit | Score screen shows 2/2 correct, 100% accuracy, score > 0, entry saved to history | Playwright | [ ] |
| Q002 | **Wrong answer path** | 1. Start tray game (Medium) → 2. Wait for study phase → 3. Select 2 wrong items → 4. Submit | Results show 0/2 correct, 0% accuracy, correct items revealed with green highlight, wrong selections shown with red | Playwright | [ ] |
| Q003 | **Partial correct answer** | 1. Start tray game (Medium, removes 2) → 2. Select 1 correct + 1 wrong → 3. Submit | Results show 1/2 correct, 50% accuracy, mixed highlights | Playwright | [ ] |
| Q004 | **Timer expiry during study** | 1. Start tray game → 2. Let study timer reach 0 without any interaction | Phase auto-transitions to challenge. No crash. Removed items are hidden. "Which items are missing?" prompt shown. | Playwright | [ ] |
| Q005 | **Easy difficulty** | 1. Select Easy → 2. Play game | Tray shows 10 items, 1 removed, 45s study time. Answer grid shows 10 items. Score uses 1.0x multiplier. | Playwright | [ ] |
| Q006 | **Hard difficulty** | 1. Select Hard → 2. Play game | Tray shows 18 items, 3 removed, 20s study time. Score uses 2.0x multiplier. | Playwright | [ ] |
| Q007 | **Expert difficulty** | 1. Select Expert → 2. Play game | Tray shows 20 items, 4 removed, 15s study time. Score uses 3.0x multiplier. | Playwright | [ ] |
| Q008 | **Mobile responsive — 375px** | 1. Set viewport to 375×667 → 2. Navigate home → 3. Play full tray game | All elements visible. No horizontal scroll. Tap targets ≥ 44px. Tray items don't overlap. Timer readable. Answer grid scrollable if needed. Mode cards stack vertically. | Playwright (iPhone SE viewport) | [ ] |
| Q009 | **Tablet landscape — 1024×768** | 1. Set viewport to 1024×768 landscape → 2. Navigate home → 3. Play full tray game | Tray uses horizontal space well. Mode cards in 2-column grid. Balanced layout. | Playwright (iPad viewport) | [ ] |
| Q010 | **localStorage persistence** | 1. Complete a game → 2. Note the score → 3. Close tab → 4. Reopen app | History store contains previous game result. Settings (difficulty) preserved. Best score shown on home page. | Playwright | [ ] |
| Q011 | **Play Again flow** | 1. Complete a game → 2. Click "Play Again" on results page | New game starts with same difficulty. Fresh tray with new random items. Timer resets. Previous score remains in history. | Playwright | [ ] |
| Q012 | **Navigation — Home from results** | 1. Complete a game → 2. Click "Home" on results page | Returns to home page. Game state reset. No stale data visible. | Playwright | [ ] |
| Q013 | **Browser back button mid-game** | 1. Start tray game → 2. During study phase, press browser back | Returns to home (or shows confirmation dialog). Game state cleaned up. No broken state on re-entry. | Playwright | [ ] |

---

## Accessibility Tests

| ID | Test Scenario | Steps | Expected Result | Framework | Status |
|----|---------------|-------|-----------------|-----------|--------|
| Q014 | **Keyboard navigation — answer grid** | 1. Start game → 2. Reach answer phase → 3. Tab through answer grid items → 4. Select items with Enter/Space → 5. Tab to Submit → 6. Press Enter | All items reachable via Tab. Selection toggles on Enter/Space. Focus ring visible (3px primary color). Submit button reachable and activatable. | Playwright + manual | [ ] |
| Q015 | **Screen reader — tray items** | 1. Enable screen reader → 2. Navigate tray during study phase | Each item announced with name ("Pen — item 1 of 20"). Phase transitions announced ("Study phase — memorize the items", "Challenge — which items are missing?"). Timer announced periodically. | Manual (VoiceOver / NVDA) | [ ] |
| Q016 | **Reduced motion** | 1. Enable `prefers-reduced-motion: reduce` in browser → 2. Play full game | No spring/bounce animations. Transitions use simple opacity fade (150ms). Timer doesn't pulse. Score doesn't count up (shows final value immediately). | Playwright (emulateMedia) | [ ] |
| Q017 | **axe-core audit** | Run axe-core accessibility audit on: home page, study phase, challenge phase, results page | Zero critical or serious violations. All interactive elements have accessible names. Color contrast meets WCAG 2.1 AA. | Playwright + @axe-core/playwright | [ ] |

---

## Engine Unit Tests (Vitest)

| ID | Test Scenario | Steps | Expected Result | Framework | Status |
|----|---------------|-------|-----------------|-----------|--------|
| Q018 | **Engine — all items correct** | Initialize tray (Medium, 2 removed) → submit with exact correct items | Score: 100% accuracy, base points = 200, time bonus calculated, multiplier applied | Vitest | [ ] |
| Q019 | **Engine — zero items correct** | Initialize tray → submit with only wrong items | Score: 0% accuracy, base points = 0, penalties applied, final score ≥ 0 (no negative) | Vitest | [ ] |
| Q020 | **Engine — partial correct** | Initialize tray (removes 3) → submit 2 correct + 1 wrong | Score: 66.7% accuracy, 2 correct, 1 penalty | Vitest | [ ] |
| Q021 | **Engine — empty submission** | Initialize tray → submit with no selections | Score: 0%, error state or zero score, no crash | Vitest | [ ] |
| Q022 | **Engine — difficulty configs** | Initialize with each difficulty preset | Easy: 10 items, 1 removed. Medium: 15/2. Hard: 18/3. Expert: 20/4. All configs produce valid state. | Vitest | [ ] |
| Q023 | **Engine — item randomization** | Run initialize 100 times with same config | Items are shuffled differently (not identical each time). Removed items are random. No duplicates in selected items. | Vitest | [ ] |
| Q024 | **Engine — score formula** | Test scoring with known inputs | Verify: base = 100 × correct, accuracy_bonus = (correct/total) × 100, time_bonus = remaining × 2, penalty = -50 × wrong, final = (sum) × multiplier. Final ≥ 0. | Vitest | [ ] |

---

## Performance Tests

| ID | Test Scenario | Steps | Expected Result | Framework | Status |
|----|---------------|-------|-----------------|-----------|--------|
| Q025 | **60fps tray animations** | Play tray game → monitor frame rate during item reveal and removal animations | No frame drops below 30fps on mid-range device emulation (CPU 4x slowdown) | Playwright + Performance API | [ ] |
| Q026 | **Bundle size** | Run `npm run build` → check output | Total JS bundle < 200KB gzipped. No unexpected large dependencies. | Build output + size-limit | [ ] |
| Q027 | **First Contentful Paint** | Run Lighthouse on home page (mobile, 4G throttle) | FCP < 1.5s. TTI < 2.5s. LCP < 2.0s. | Lighthouse CLI | [ ] |

---

## Bug Report Template

```
**Bug:** [Short description]
**Severity:** P0 (Critical) / P1 (High) / P2 (Medium) / P3 (Low)
**Steps to Reproduce:**
1. ...
2. ...
3. ...
**Expected:** [What should happen]
**Actual:** [What actually happens]
**Environment:** [Browser, viewport, OS]
**Screenshot:** [if applicable]
```

---

## Quality Gates — Sprint 01 Exit

- [ ] All Q001–Q013 E2E tests passing
- [ ] All Q014–Q017 accessibility tests passing (zero critical violations)
- [ ] All Q018–Q024 engine unit tests passing (≥80% coverage)
- [ ] Q025–Q027 performance targets met
- [ ] Zero P0 bugs
- [ ] Zero P1 bugs (or approved deferrals by CTO)
- [ ] Code reviewed: Good/Bad/Ugly protocol complete

---

## Notes

_(Add notes, bug findings, and test observations here as QA progresses)_
