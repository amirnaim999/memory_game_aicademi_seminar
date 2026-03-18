# Sprint 01 — Core Tray Memory Mode + App Shell

| Field | Value |
|-------|-------|
| **Sprint** | 01 |
| **Goal** | Fully playable Tray Memory mode with game loop, scoring, difficulty selection, and responsive mobile-first UI |
| **Status** | PLANNING |
| **Start** | 2026-03-18 |
| **End** | 2026-03-31 |

---

## Scope

### Must Deliver
1. **App shell** — Vite + React + Router + Tailwind setup, responsive layout, home page with mode cards
2. **Tray engine** — Pure TS game logic: item selection, removal, answer validation, scoring with time bonus + difficulty multiplier
3. **Tray game UI** — Study phase with countdown timer, challenge phase with "which items are missing?", answer selection grid, results screen
4. **Difficulty system** — Easy/Medium/Hard/Expert presets affecting item count, removal count, timer, and score multiplier
5. **Score persistence** — historyStore with localStorage, results page shows score breakdown, home page shows best score
6. **SVG item assets** — 20 everyday object illustrations for the tray
7. **Zustand stores** — gameStore, settingsStore, historyStore wired up

### Explicitly Out of Scope
- Card Match mode (Sprint 02)
- Pattern Memory mode (Sprint 02)
- Hebrew / RTL support (Sprint 02)
- Sound effects (Sprint 02)
- Category Challenge (Sprint 03)
- Shopping List mode (Sprint 03)

---

## Exit Criteria

- [ ] Full tray game loop playable: select difficulty → study tray → answer → see score
- [ ] All 4 difficulty levels work correctly with different parameters
- [ ] Score saved to localStorage and visible on home screen
- [ ] Works on mobile viewport (375px) — all elements visible, tappable, no overflow
- [ ] Works on desktop viewport (1280px) — centered layout, balanced spacing
- [ ] Engine unit tests: ≥80% coverage on trayEngine.ts
- [ ] E2E test: happy path (start game → study → answer correctly → see results)
- [ ] No critical bugs (P0 count = 0)
- [ ] Code reviewed by CTO using Good/Bad/Ugly protocol
- [ ] Demo-ready: can show full game flow in < 2 minutes

---

## Risks

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| SVG asset creation velocity — 20 detailed items | Medium | High | Start with simple, clean SVGs. Can use open-source icon sets (Lucide, Heroicons) as starting point |
| Framer Motion performance with 20 animated items on low-end mobile | Medium | Medium | Profile early. Fall back to CSS transitions if needed. Set perf budget. |
| Tray layout complexity — scattered item positioning that's responsive | Medium | Medium | Start with CSS Grid, add slight random offsets via inline styles. Don't over-engineer. |
| Timer accuracy — `setInterval` drift on mobile browsers | Low | Medium | Use `requestAnimationFrame` with timestamp delta, not `setInterval` |
| localStorage limits on some mobile browsers | Low | Low | History is small (< 1MB). Storage abstraction allows graceful fallback |

---

## Task Summary

| Category | Tasks | Estimated Hours |
|----------|-------|----------------|
| Project setup | Vite + React + Tailwind + Router + Zustand | 2h |
| Game engine | trayEngine.ts + types.ts + unit tests | 4h |
| Zustand stores | gameStore + settingsStore + historyStore | 2h |
| UI — App shell | Layout, HomePage, routing, mode cards | 3h |
| UI — Tray game | TrayBoard, TrayItem, Timer, AnswerGrid | 6h |
| UI — Results | ResultsPage, score display, play again flow | 2h |
| UI — Difficulty | DifficultySelector component + settings integration | 1h |
| SVG assets | 20 everyday object illustrations | 4h |
| E2E tests | Playwright: happy path, mobile viewport, edge cases | 3h |
| QA & polish | Accessibility audit, mobile testing, bug fixes | 3h |
| **Total** | | **~30h** |

---

## Artifacts

| Artifact | Path |
|----------|------|
| Dev TODO | `todo/sprint_01_dev_todo.md` |
| QA TODO | `todo/sprint_01_qa_todo.md` |
| Sprint Report | `reports/sprint_01_report.md` |
| Sprint Review | `reviews/sprint_01_review.md` |

---

## Key Decisions Made

- ADR-001: Pure TS game engines (decoupled from React) — see `docs/DECISIONS.md`
- ADR-002: Zustand for state management
- ADR-003: SVG-first asset pipeline
- ADR-004: No backend in v1 (localStorage + abstraction)
- ADR-005: Vite + Vitest
