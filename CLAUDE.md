# MemoryGame — Claude Code Project Context

> **Stack:** React 18 + TypeScript, Tailwind CSS, Framer Motion, Zustand, Vite, Vitest + Playwright
> **Purpose:** Interactive, multi-mode digital memory training game with tray recall, card matching, pattern memory, and category challenges
>
> This file is auto-loaded by Claude Code CLI when you open this project directory.
> It is the single source of truth for Claude's project awareness.

---

## 1. Project Identity

| Field | Value |
|---|---|
| **Name** | MemoryGame |
| **Purpose** | A mobile-first, multi-mode digital memory training game targeting kids and adults |
| **Current sprint** | Sprint 01 — Core Tray Memory Mode + App Shell |
| **Dev port** | 5173 |

---

## 2. Key Commands

```bash
# Development
npm run dev                        # Start Vite dev server (port 5173)
npm run build                      # Production build
npm run test                       # Run Vitest unit tests
npm run lint                       # ESLint + TypeScript check

# E2E Testing (Playwright)
npx playwright test                # Run all E2E tests
npx playwright test --ui           # Interactive UI mode
npx playwright test --debug        # Debug mode
```

> E2E tests auto-start the dev server if `webServer` is configured in `playwright.config.ts`.

---

## 3. Definition of Done

```
A FEATURE IS "DONE" ONLY WHEN:
  1. Code works — dev server runs without errors
  2. Tests pass — unit tests cover the new logic (≥80% engine, ≥60% UI)
  3. E2E pass — Playwright tests on affected game flows (if UI changed)
  4. No regressions — existing features still work
  5. Reviewed — CTO has reviewed using Good/Bad/Ugly protocol
  6. Accessible — ARIA labels, keyboard nav, screen reader compatible
  7. Mobile-first — tested at 375px, 768px, 1280px viewports
```

**NEVER mark done based on "it compiles" alone.**

---

## 4. Project Structure

```
memory_game_aicademi_seminar/
├── CLAUDE.md                # This file — project context for Claude
├── AGENTS.md                # Role definitions (CTO, DEV, QA)
├── README.md                # Project README
├── .env.example             # Environment variables template
├── playwright.config.ts     # Playwright E2E configuration
├── package.json             # Node dependencies + scripts
├── vite.config.ts           # Vite build configuration
├── tsconfig.json            # TypeScript configuration
├── tailwind.config.ts       # Tailwind CSS + RTL plugin config
│
├── .claude/
│   ├── settings.local.json  # Tool permissions for Claude
│   └── commands/            # Slash commands (cto, dev, qa, plan, test, e2e)
│
├── src/
│   ├── App.tsx              # Root component + React Router
│   ├── main.tsx             # Vite entry point
│   ├── index.css            # Global styles + Tailwind directives
│   │
│   ├── engine/              # Pure TS game logic (no React dependency)
│   │   ├── types.ts         # Shared interfaces (GameEngine, GamePhase, ScoreResult)
│   │   ├── trayEngine.ts    # Tray Memory game logic
│   │   ├── matchEngine.ts   # Card Match (Pairs) game logic
│   │   ├── patternEngine.ts # Pattern Memory game logic
│   │   ├── categoryEngine.ts# Category Challenge game logic
│   │   └── listEngine.ts    # Shopping List game logic
│   │
│   ├── stores/              # Zustand state management
│   │   ├── gameStore.ts     # Active game state, phase, timer, score
│   │   ├── settingsStore.ts # Difficulty, theme, sound, language
│   │   └── historyStore.ts  # Past scores, streaks, localStorage persistence
│   │
│   ├── components/          # Shared UI components (atoms/molecules)
│   │   ├── Timer.tsx
│   │   ├── ScoreDisplay.tsx
│   │   ├── DifficultySelector.tsx
│   │   └── ...
│   │
│   ├── pages/               # Route-level page components
│   │   ├── HomePage.tsx
│   │   ├── TrayGamePage.tsx
│   │   ├── MatchGamePage.tsx
│   │   ├── ResultsPage.tsx
│   │   └── ...
│   │
│   ├── layouts/             # Layout wrappers
│   │   └── GameLayout.tsx
│   │
│   ├── assets/              # SVG items, images, sounds
│   │   ├── items/           # Tray mode SVG objects (20 everyday items)
│   │   └── themes/          # Card match themed image sets
│   │
│   ├── hooks/               # Custom React hooks
│   │   ├── useTimer.ts
│   │   └── useGameFlow.ts
│   │
│   ├── i18n/                # Internationalization
│   │   ├── en.json
│   │   └── he.json
│   │
│   └── lib/                 # Utilities
│       ├── storage.ts       # localStorage abstraction layer
│       └── audio.ts         # Web Audio API wrapper
│
├── tests/
│   ├── e2e/                 # Playwright E2E test files
│   │   ├── tray-game.spec.ts
│   │   └── navigation.spec.ts
│   └── screenshots/         # GUI screenshots (captured by tests)
│
└── docs/
    ├── PRD.md               # Product requirements
    ├── ARCHITECTURE.md      # Technical architecture
    ├── DECISIONS.md         # Decision log
    ├── knowledge/           # Game design references (PDFs)
    ├── ui/
    │   └── UI_KIT.md        # Design system tokens
    └── sprints/
        └── sprint_01/       # Sprint artifacts (index, todo, reports)
```

---

## 5. Environment Variables

Copy `.env.example` → `.env`. Required:

```
ANTHROPIC_API_KEY=sk-ant-...      # Claude API key (for future AI features)
VITE_APP_NAME=MemoryGame
VITE_DEFAULT_LOCALE=en
```

---

## 6. Available Commands

### Agent Roles
| Command | Role Tag | Purpose |
|---|---|---|
| `/project:cto` | `[CTO]` | Architecture, planning, code review (Good/Bad/Ugly), tech decisions |
| `/project:dev` | `[DEV]` | General development (dispatches to engine/frontend) |
| `/project:dev-engine` | `[DEV:engine]` | Pure TypeScript game engine logic (`src/engine/`) |
| `/project:dev-frontend` | `[DEV:frontend]` | React UI, components, pages, stores, styling |
| `/project:design` | `[DESIGN]` | SVG assets, animation choreography, UI Kit compliance, visual QA |
| `/project:qa` | `[QA]` | Testing, quality gates, bug reports, accessibility audit |

### Utility Commands
| Command | Purpose |
|---|---|
| `/project:plan` | Force planning mode before complex work |
| `/project:test` | Run Vitest unit test suite with coverage |
| `/project:e2e` | Run Playwright E2E browser tests |
| `/project:sprint` | Sprint management — status, open/close, reports |

---

## 7. Role Tags

| Tag | Who | Scope |
|---|---|---|
| `[CTO]` | Architecture, tech decisions, code review | `docs/`, sprint plans, ADRs |
| `[DEV]` | General implementation (dispatches to specialists) | All `src/` |
| `[DEV:engine]` | Pure TS game engine logic | `src/engine/` only |
| `[DEV:frontend]` | React UI, stores, components, pages | `src/` except `src/engine/` |
| `[DESIGN]` | SVG assets, animation, UI Kit, visual QA | `src/assets/`, `docs/ui/` |
| `[QA]` | Testing, quality gates, bug discovery | `tests/`, `src/**/__tests__/` |
| `[FOUNDER]` | Human operator — final decision maker | Everything |

> Reading order: `docs/PRD.md` → `docs/ARCHITECTURE.md` → current sprint folder

---

## 8. Testing Strategy

| Level | Location | Tool | When |
|-------|----------|------|------|
| **Unit (engine)** | `src/engine/__tests__/` | Vitest | Every engine change |
| **Unit (components)** | `src/components/__tests__/` | Vitest + React Testing Library | Every component |
| **E2E** | `tests/e2e/` | Playwright | Every UI change |
| **Screenshots** | `tests/screenshots/` | Playwright | Every UI change |
| **Accessibility** | `tests/e2e/` | Playwright + axe-core | Every interactive element |

**Coverage targets:** ≥80% game engine logic, ≥60% UI components

---

## 9. What NOT to Do

- Do NOT silently expand scope beyond the current sprint
- Do NOT add dependencies without discussing with the team
- Do NOT mark features done without actually testing them
- Do NOT skip writing tests for new engine logic
- Do NOT hardcode strings — use i18n JSON files
- Do NOT put game logic in React components — engines are pure TS
- Do NOT use copyrighted images — SVG illustrations only
- Do NOT use localStorage directly — use the storage abstraction layer
- Do NOT skip mobile viewport testing
