# Frontend — Domain Rules — MemoryGame

> Tier-2 agent rules for the frontend domain.
> These extend the root `AGENTS.md` with frontend-specific guidance.

---

## Scope

Everything under `src/` — React components, pages, layouts, hooks, stores, assets, i18n.

**Does NOT include:** `src/engine/` — game engines are pure TS owned by `[DEV:engine]`.

## Owner Tag

`[DEV:frontend]`

## Conventions

1. **Atomic design** — atoms (Timer, TrayItem), molecules (AnswerGrid, DifficultySelector), organisms (TrayBoard), pages (TrayGamePage)
2. **Components** — reusable UI in `src/components/`, page-specific in `src/pages/`
3. **No game logic in components** — call engine functions from stores, components read store state
4. **Styling** — Tailwind CSS utility classes. Custom tokens defined in `docs/ui/UI_KIT.md` and `tailwind.config.ts`
5. **State** — Zustand stores in `src/stores/`. Components subscribe with hooks, never call `localStorage` directly
6. **Animation** — Framer Motion for complex animations, CSS transitions for micro-interactions. Always respect `prefers-reduced-motion`
7. **i18n** — All user-facing strings in `src/i18n/*.json`. Never hardcode display text in components.
8. **Assets** — SVG items in `src/assets/items/`. Lazy-load per game mode.

## Component Rules

- Every component MUST have at least one test (React Testing Library)
- No business logic in components — extract to hooks/stores/engines
- No hardcoded strings — use i18n keys
- Accessible by default — semantic HTML, ARIA labels, keyboard navigation
- Responsive — test at 375px (mobile), 768px (tablet), 1280px (desktop)
- Touch-friendly — minimum 44×44px tap targets on all interactive elements
- No inline styles for anything reusable — use Tailwind classes

## File Naming

- Components: PascalCase (`TrayBoard.tsx`, `GameModeCard.tsx`)
- Hooks: camelCase with `use` prefix (`useTimer.ts`, `useGameFlow.ts`)
- Stores: camelCase with `Store` suffix (`gameStore.ts`)
- Pages: PascalCase with `Page` suffix (`HomePage.tsx`, `TrayGamePage.tsx`)
- Tests: same name as source with `.test.ts(x)` suffix

## Key Interfaces (from engine)

Components should consume these types from `src/engine/types.ts`:
- `GamePhase` — determines which UI to render
- `ScoreResult` — data for results screen
- `TrayItem` — item data for tray components
