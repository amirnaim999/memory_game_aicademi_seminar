# Sprint 01 — Dev TODO

> **Sprint:** 01 — Core Tray Memory Mode + App Shell
> **Owner:** DEV Agent (Frontend + Engine)
> **Created by:** CTO
> **Date:** 2026-03-18

---

## Status Key

- `[ ]` — Not started
- `[~]` — In progress
- `[x]` — Done
- `[!]` — Blocked

---

## Phase 1: Project Setup

| ID | Task | Status | Acceptance Criteria | Key Files |
|----|------|--------|---------------------|-----------|
| T001 | **Initialize Vite + React + TypeScript project** | [ ] | `npm run dev` starts on port 5173, TypeScript compiles with strict mode, project runs in browser with blank page | `package.json`, `vite.config.ts`, `tsconfig.json`, `src/main.tsx` |
| T002 | **Configure Tailwind CSS** | [ ] | Tailwind utilities work in components, custom theme tokens from UI_KIT applied (colors, fonts, spacing), RTL plugin installed (not yet active) | `tailwind.config.ts`, `src/index.css`, `postcss.config.js` |
| T003 | **Set up React Router v6** | [ ] | Routes defined for `/`, `/play/tray`, `/results`, `/settings`. Navigation works. Browser back/forward works. 404 redirects to home. | `src/App.tsx` |
| T004 | **Set up Vitest** | [ ] | `npm run test` works, sample test passes, coverage reporting enabled with thresholds (80% engine, 60% UI) | `vitest.config.ts` or `vite.config.ts` test section |

---

## Phase 2: Game Engine (Pure TypeScript)

| ID | Task | Status | Acceptance Criteria | Key Files |
|----|------|--------|---------------------|-----------|
| T005 | **Define shared engine types** | [ ] | `GameEngine<TState, TConfig>` interface, `GamePhase` type, `ScoreResult` interface, `GameAction` type exported. All game modes will implement this contract. | `src/engine/types.ts` |
| T006 | **Define tray item data** | [ ] | Array of 20 `TrayItem` objects with `id`, `name` (i18n key), `svgPath`, `category`. Matches the reference PDF item list: pen, pencil, paintbrush, apple, key, highlighter, spoon, candy, lightbulb, large-coin, clothespin, screwdriver, battery, bandage, small-coin, clock, badge, scissors, screw, eraser. | `src/engine/items.ts` |
| T007 | **Implement trayEngine.ts** | [ ] | Implements `GameEngine` interface. Functions: `initialize(config)` → selects N random items from pool; `startStudyPhase(state)` → transitions to study; `startChallenge(state)` → randomly removes M items, transitions to challenge; `selectItem(state, itemId)` → toggles player selection; `submitAnswer(state)` → validates selections, calculates score; `calculateScore(state)` → returns ScoreResult with accuracy, time bonus, difficulty multiplier. | `src/engine/trayEngine.ts` |
| T008 | **Unit tests for trayEngine** | [ ] | ≥90% coverage. Tests: initialization with various configs, random item selection produces correct count, removal logic, answer validation (all correct, all wrong, partial), scoring formula, time bonus calculation, difficulty multiplier, edge cases (empty selection, duplicate selection, max items). | `src/engine/__tests__/trayEngine.test.ts` |

---

## Phase 3: State Management (Zustand)

| ID | Task | Status | Acceptance Criteria | Key Files |
|----|------|--------|---------------------|-----------|
| T009 | **Implement gameStore** | [ ] | Store holds: current game mode, engine state, phase. Actions: `startGame(mode, config)`, `advancePhase()`, `selectItem(id)`, `submitAnswer()`, `resetGame()`. Phase transitions match engine contract. | `src/stores/gameStore.ts` |
| T010 | **Implement settingsStore** | [ ] | Store holds: difficulty ('easy'/'medium'/'hard'/'expert'), soundEnabled (default false), locale ('en'), reducedMotion (matches `prefers-reduced-motion`). Persists to localStorage via `zustand/middleware/persist`. | `src/stores/settingsStore.ts` |
| T011 | **Implement historyStore** | [ ] | Store holds: array of `GameHistoryEntry`. Actions: `addEntry(entry)`, `getBestScore(mode)`, `getRecentScores(mode, limit)`, `getCurrentStreak()`, `clearHistory()`. Persists to localStorage. Max 100 entries (FIFO). | `src/stores/historyStore.ts` |
| T012 | **Implement storage abstraction** | [ ] | `storage.ts` exports `get(key)`, `set(key, value)`, `remove(key)`, `clear()`. Wraps `localStorage` with JSON parse/stringify. Try/catch for quota exceeded. Returns null on missing key (no throw). | `src/lib/storage.ts` |

---

## Phase 4: UI Components

| ID | Task | Status | Acceptance Criteria | Key Files |
|----|------|--------|---------------------|-----------|
| T013 | **GameLayout wrapper** | [ ] | Full-height layout with header (game name + back button), main content area (flex-grow), footer (optional). Responsive padding. Dark background for game screens (`--color-game-bg`). | `src/layouts/GameLayout.tsx` |
| T014 | **HomePage with mode cards** | [ ] | Shows game mode cards in responsive grid (1 col mobile, 2 tablet, 3 desktop). Tray Memory card is clickable → navigates to `/play/tray`. Other modes show "Coming Soon" badge. Shows best score if history exists. App title + brief tagline at top. | `src/pages/HomePage.tsx`, `src/components/GameModeCard.tsx` |
| T015 | **DifficultySelector** | [ ] | Pre-game screen or modal showing 4 options: Easy / Medium / Hard / Expert with descriptions (item count, removal count, timer). Selection updates settingsStore. Highlighted current selection. Accessible: keyboard navigable, ARIA radio group. | `src/components/DifficultySelector.tsx` |
| T016 | **Timer component** | [ ] | Displays countdown from N seconds. Uses `requestAnimationFrame` with timestamp delta (not setInterval). Triggers callback at zero. Visual: circular progress ring + large number. Pulses yellow at 5s remaining. Turns red at 0. Respects reduced motion. ARIA live region. | `src/components/Timer.tsx`, `src/hooks/useTimer.ts` |
| T017 | **TrayBoard component** | [ ] | Renders a tray container (colored background + border) with items arranged in a grid with slight random offsets for organic feel. Responsive: items scale with viewport. Animates item appearance on mount (Framer Motion stagger). During challenge, missing items are hidden (not just invisible — removed from layout). | `src/components/TrayBoard.tsx` |
| T018 | **TrayItem component** | [ ] | Displays SVG item with label below. States: default, hover (scale up), selected (blue ring), correct (green ring + pulse), incorrect (red ring + shake), missing (greyed placeholder). Touch-friendly: min 44×44px tap target. ARIA: `role="checkbox"` in answer mode, descriptive label. | `src/components/TrayItem.tsx` |
| T019 | **AnswerGrid component** | [ ] | Grid of all original items. Player taps to toggle selection. Shows count indicator ("Selected 2 of 2"). Submit button enabled only when correct number selected. Grid: 4–5 cols desktop, 3 cols mobile. Selected items have blue ring. | `src/components/AnswerGrid.tsx` |
| T020 | **TrayGamePage — full game flow** | [ ] | Orchestrates entire tray game: difficulty selection → study phase (tray + timer) → transition screen ("2 items removed...") → challenge phase (answer grid) → results. Uses gameStore + trayEngine. Handles all phase transitions. Back button asks for confirmation mid-game. | `src/pages/TrayGamePage.tsx` |
| T021 | **ResultsPage** | [ ] | Displays: final score (count-up animation), accuracy %, correct/total, time bonus, difficulty multiplier breakdown. Buttons: "Play Again" (same difficulty) + "Change Difficulty" + "Home". Saves result to historyStore on mount. Shows celebration animation on ≥80% accuracy. | `src/pages/ResultsPage.tsx`, `src/components/ScoreDisplay.tsx` |

---

## Phase 5: Assets

| ID | Task | Status | Acceptance Criteria | Key Files |
|----|------|--------|---------------------|-----------|
| T022 | **Create 20 SVG item illustrations** | [ ] | 20 distinct everyday objects matching the item list in T006. Each SVG: clean lines, consistent style, renders well at 48px/96px/144px, multi-color, no text embedded (labels are React components). File naming: `pen.svg`, `pencil.svg`, etc. | `src/assets/items/*.svg` |

---

## Phase 6: Integration & Polish

| ID | Task | Status | Acceptance Criteria | Key Files |
|----|------|--------|---------------------|-----------|
| T023 | **Wire game flow end-to-end** | [ ] | Start → study → challenge → answer → results → play again / home. All state flows through gameStore + trayEngine. Score persisted. No console errors. No broken transitions. | Integration across all pages + stores |
| T024 | **Mobile responsive pass** | [ ] | Test at 375px (iPhone SE), 390px (iPhone 14), 768px (iPad). All elements visible, no horizontal scroll, tap targets ≥ 44px, tray items don't overlap, timer readable, answer grid scrollable if needed. | All components |
| T025 | **Accessibility pass** | [ ] | Keyboard: Tab through all interactive elements. Enter/Space to select. Escape to deselect. Focus visible on all elements (3px ring). Screen reader: ARIA labels on items, live region for timer, phase announcements. Color: no color-only indicators. | All interactive components |
| T026 | **Performance check** | [ ] | FCP < 1.5s on throttled connection (Lighthouse). 60fps during tray animations (Chrome DevTools Performance tab). Bundle size check: JS < 200KB gzipped. | Lighthouse report, Performance traces |

---

## Notes

_(Add notes, blockers, decisions here as work progresses)_
