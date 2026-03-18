# Decision Log — MemoryGame

> Document important technical decisions here.
> This helps your future self (and teammates) understand WHY things are the way they are.

---

## ADR-001: Pure TypeScript Game Engines (Decoupled from React)

**Date:** 2026-03-18
**Status:** Accepted
**Decided by:** CTO + FOUNDER

**Context:**
Game logic (item selection, scoring, phase transitions, answer validation) needs to be reliable and testable. Mixing game logic with React component state makes testing harder and creates tight coupling.

**Options Considered:**
1. **Game logic inside React components** — Fastest to write initially, but hard to test, hard to reuse, state gets tangled with UI concerns.
2. **Pure TypeScript engine modules** — More upfront structure, but independently testable, framework-agnostic, clean separation.
3. **State machine library (XState)** — Powerful for complex flows, but adds dependency weight and learning curve for a game with relatively simple state transitions.

**Decision:**
We chose Option 2 — pure TypeScript engine modules.

**Rationale:**
Each game mode gets its own engine file that implements a `GameEngine<TState, TConfig>` interface. Engines are pure functions: `(state, action) → newState`. No React, no DOM, no side effects. This means we can unit test every scoring edge case, every phase transition, every item selection without rendering anything.

**Consequences:**
- Every engine must implement the shared `GameEngine` interface
- React components call engine functions but never contain game logic
- Zustand stores bridge the gap between engines and React
- Slightly more files, but dramatically better testability

---

## ADR-002: Zustand for State Management

**Date:** 2026-03-18
**Status:** Accepted
**Decided by:** CTO

**Context:**
Need client-side state management for game state, user settings, and score history. Must work well with TypeScript and be lightweight.

**Options Considered:**
1. **React Context + useReducer** — Built-in, no dependency. But verbose, re-renders entire tree on updates, awkward for multiple stores.
2. **Zustand** — Lightweight (~1KB), TS-first, multiple independent stores, works outside React components. No boilerplate.
3. **Redux Toolkit** — Battle-tested, devtools. But heavy for this use case, boilerplate-heavy, overkill for a client-only SPA.
4. **Jotai** — Atomic state. Good for fine-grained reactivity, but less intuitive for structured domain state (game state, settings).

**Decision:**
Zustand.

**Rationale:**
Three independent stores (game, settings, history) map cleanly to Zustand's model. It works outside React (useful for engine integration), has zero boilerplate, and the bundle cost is negligible. TypeScript inference is excellent.

**Consequences:**
- Three stores: `gameStore`, `settingsStore`, `historyStore`
- `historyStore` subscribes to localStorage via the `persist` middleware
- Game engines don't import Zustand — stores call engines, not the other way around

---

## ADR-003: SVG-First Asset Pipeline

**Date:** 2026-03-18
**Status:** Accepted
**Decided by:** CTO + FOUNDER

**Context:**
Tray Memory mode needs 20 distinct everyday object illustrations. Card Match modes need themed image sets. Assets must be scalable (mobile → desktop), lightweight, and free of copyright issues.

**Options Considered:**
1. **PNG/JPEG photos** — Realistic look (like the reference PDF). Heavy file sizes, fixed resolution, licensing concerns.
2. **SVG illustrations** — Scalable, lightweight, themeable via CSS, no licensing issues if created for the project. Slightly less realistic.
3. **Emoji-based** — Zero asset cost. But inconsistent across platforms, limited set, unprofessional look.

**Decision:**
SVG illustrations as primary, with the option for PNG fallback where photorealism is essential.

**Rationale:**
SVGs give us resolution independence (critical for mobile-first), tiny file sizes, and theming capability (dark mode, color schemes). They can be lazy-loaded per game mode. Since we're creating them for the project, there are zero licensing issues.

**Consequences:**
- Need to create or source 20 SVG illustrations for tray items
- SVGs stored in `src/assets/items/` and imported as React components or via `<img>` tags
- Each SVG should render cleanly at 48px, 96px, and 144px
- Asset creation velocity is a sprint risk — tracked in sprint_01_index.md

---

## ADR-004: No Backend in v1 (localStorage + Abstraction Layer)

**Date:** 2026-03-18
**Status:** Accepted
**Decided by:** FOUNDER

**Context:**
The game needs to persist user settings and score history. We could use a backend API or keep everything client-side.

**Options Considered:**
1. **Backend API (Node/Python + database)** — Enables cloud sync, leaderboards, multiplayer. But adds hosting cost, complexity, and development time.
2. **localStorage only** — Zero infrastructure. Fast. But data lost if browser storage is cleared, no cross-device sync.
3. **localStorage + abstraction layer** — Same as #2, but behind a clean interface that can be swapped for a cloud backend later without changing any game code.

**Decision:**
Option 3 — localStorage behind an abstraction layer (`src/lib/storage.ts`).

**Rationale:**
v1 is a standalone game. No accounts, no multiplayer over network, no leaderboards. localStorage is sufficient. The abstraction layer costs us almost nothing but means we can add a backend in v2 without refactoring game code.

**Consequences:**
- All persistence goes through `storage.ts` — never access `localStorage` directly
- Data is lost if user clears browser data (accepted tradeoff for v1)
- Future cloud sync becomes a swap of the storage implementation, not a rewrite

---

## ADR-005: Vite + Vitest (Not Create React App or Next.js)

**Date:** 2026-03-18
**Status:** Accepted
**Decided by:** CTO

**Context:**
Need a build tool and dev server for a React + TypeScript SPA. No server-side rendering needed.

**Options Considered:**
1. **Create React App** — Mature but slow, webpack-based, maintenance concerns, no native Vite speed.
2. **Next.js** — Full-featured, SSR/SSG. Overkill — we don't need server rendering for a game.
3. **Vite** — Native ESM, instant HMR, optimized builds, first-class TypeScript support. Vitest integrates natively.

**Decision:**
Vite for build, Vitest for unit testing.

**Rationale:**
Vite gives us sub-second HMR during development (critical when iterating on game UI), optimal production bundles with tree-shaking, and Vitest shares the same config — no dual-config maintenance. No SSR overhead.

**Consequences:**
- `vite.config.ts` is the single build config
- Vitest runs in the same Vite pipeline — tests are fast
- No server-side rendering capability (not needed for v1)
- Deployment to Vercel is zero-config for Vite projects
