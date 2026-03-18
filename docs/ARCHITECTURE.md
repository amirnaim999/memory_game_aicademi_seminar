# Technical Architecture — MemoryGame

> **Version:** 1.0
> **Last updated:** 2026-03-18
> **Author:** CTO Agent
> **Status:** Approved

---

## 1. Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| **Framework** | React 18 + TypeScript | Component-based UI, strong typing, large ecosystem |
| **Build** | Vite 5 | Fast HMR, native ESM, optimal bundle splitting |
| **Styling** | Tailwind CSS 3 | Utility-first, RTL plugin, responsive design built-in |
| **Animation** | Framer Motion | Declarative animations, gesture support, layout transitions |
| **State** | Zustand | Lightweight, no boilerplate, TS-first, works with React 18 |
| **Routing** | React Router v6 | Client-side SPA routing, nested layouts |
| **Testing (unit)** | Vitest + React Testing Library | Vite-native, fast, React component testing |
| **Testing (e2e)** | Playwright | Cross-browser, mobile viewport, accessibility testing |
| **Persistence** | localStorage (abstracted) | No backend in v1, abstraction layer for future cloud sync |
| **i18n** | Custom (JSON-based) | Lightweight, RTL-aware, no heavy library needed |
| **Audio** | Web Audio API | Lightweight sound effects, no library dependency |
| **Deployment** | Vercel | Zero-config for Vite/React, CDN, preview deploys |

---

## 2. System Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                        Browser (SPA)                         │
│                                                              │
│  ┌─────────────┐   ┌──────────────┐   ┌─────────────────┐   │
│  │  React       │   │  Zustand     │   │  localStorage   │   │
│  │  Router v6   │──▶│  Stores      │──▶│  (abstracted)   │   │
│  │  (pages)     │   │              │   │                 │   │
│  └──────┬───────┘   │ • gameStore  │   └─────────────────┘   │
│         │           │ • settings   │                         │
│         ▼           │ • history    │                         │
│  ┌─────────────┐   └──────┬───────┘                         │
│  │  React       │          │                                 │
│  │  Components  │◀─────────┘                                 │
│  │  (UI layer)  │                                            │
│  └──────┬───────┘                                            │
│         │                                                    │
│         ▼                                                    │
│  ┌─────────────────────────────────────────┐                 │
│  │          Game Engine Layer               │                 │
│  │  (Pure TypeScript — NO React dependency) │                 │
│  │                                          │                 │
│  │  ┌──────────┐  ┌──────────┐  ┌────────┐│                 │
│  │  │trayEngine│  │matchEngine│  │pattern ││                 │
│  │  └──────────┘  └──────────┘  │Engine  ││                 │
│  │  ┌──────────┐  ┌──────────┐  └────────┘│                 │
│  │  │category  │  │listEngine│             │                 │
│  │  │Engine    │  └──────────┘             │                 │
│  │  └──────────┘                           │                 │
│  └─────────────────────────────────────────┘                 │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────────────┐  │
│  │ Framer Motion│  │ Web Audio API│  │ i18n (JSON files) │  │
│  │ (animations) │  │ (sound fx)   │  │ (en, he + RTL)    │  │
│  └──────────────┘  └──────────────┘  └───────────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

**Key architectural principle:** The game engine layer is completely decoupled from React. Engines are pure TypeScript modules that take state + action → return new state. This makes them independently testable, framework-agnostic, and easy to reason about.

---

## 3. Key Components

### Component: Game Engine Interface

- **Purpose:** Defines the contract all game mode engines must implement
- **Location:** `src/engine/types.ts`
- **Pattern:** Pure functional — no side effects, no React, no DOM

```typescript
interface GameEngine<TState, TConfig> {
  initialize(config: TConfig): TState;
  getPhase(state: TState): GamePhase;
  processAction(state: TState, action: GameAction): TState;
  calculateScore(state: TState): ScoreResult;
  isComplete(state: TState): boolean;
}

type GamePhase = 'setup' | 'study' | 'challenge' | 'answer' | 'results';

interface ScoreResult {
  correct: number;
  total: number;
  accuracy: number;
  timeBonus: number;
  finalScore: number;
}
```

### Component: Tray Engine

- **Purpose:** All game logic for Tray Memory mode
- **Location:** `src/engine/trayEngine.ts`
- **Depends on:** `types.ts` only
- **Responsibilities:** Random item selection, item removal, answer validation, scoring with time bonus and difficulty multiplier

### Component: Zustand Stores

- **Purpose:** Centralized state management
- **Location:** `src/stores/`
- **Three stores:**
  - `gameStore` — active game state (current engine state, phase, timer countdown)
  - `settingsStore` — user preferences (difficulty, theme, sound on/off, locale)
  - `historyStore` — persistent game history (scores, streaks, best scores per mode)

### Component: Storage Abstraction Layer

- **Purpose:** Wraps localStorage behind a clean interface for future cloud sync
- **Location:** `src/lib/storage.ts`
- **Contract:** `get(key)`, `set(key, value)`, `remove(key)`, `clear()`
- **Current impl:** localStorage with JSON serialization
- **Future:** Drop-in replacement with API-backed storage

### Component: Page Router

- **Purpose:** Client-side routing between game screens
- **Location:** `src/App.tsx`
- **Routes:**
  - `/` → HomePage (mode selection)
  - `/play/tray` → TrayGamePage
  - `/play/match` → MatchGamePage (Sprint 02)
  - `/play/pattern` → PatternGamePage (Sprint 02)
  - `/results` → ResultsPage
  - `/settings` → SettingsPage
  - `/history` → HistoryPage

---

## 4. Data Model

```
TrayConfig
  - totalItems: number (10–20)
  - itemsToRemove: number (1–4)
  - studyTimeSeconds: number (15–60)
  - itemSet: 'everyday' | 'kitchen' | 'office' | 'random'
  - difficultyMultiplier: number (1.0–3.0)

TrayState
  - config: TrayConfig
  - allItems: TrayItem[]
  - removedItems: TrayItem[]
  - playerSelections: string[] (item IDs)
  - phase: GamePhase
  - studyTimeRemaining: number
  - challengeStartTime: number
  - score: ScoreResult | null

TrayItem
  - id: string
  - name: string (i18n key)
  - svgPath: string
  - category: string

MatchConfig
  - gridSize: [cols, rows]
  - theme: 'town' | 'animals' | 'food' | 'transport'
  - maxTime: number | null

GameHistoryEntry
  - id: string (uuid)
  - mode: 'tray' | 'match' | 'pattern' | 'category' | 'list'
  - difficulty: 'easy' | 'medium' | 'hard' | 'expert'
  - score: ScoreResult
  - timestamp: ISO string
  - duration: number (seconds)

UserSettings
  - difficulty: 'easy' | 'medium' | 'hard' | 'expert'
  - theme: string
  - soundEnabled: boolean
  - locale: 'en' | 'he'
  - reducedMotion: boolean
```

---

## 5. Folder Structure

```
src/
├── App.tsx                    # Router + layout
├── main.tsx                   # Vite entry, React root
├── index.css                  # Tailwind directives + global styles
│
├── engine/                    # Pure TS game logic
│   ├── types.ts               # GameEngine interface, GamePhase, ScoreResult
│   ├── trayEngine.ts          # Tray Memory logic
│   ├── matchEngine.ts         # Card Match logic
│   ├── patternEngine.ts       # Pattern Memory logic
│   ├── categoryEngine.ts      # Category Challenge logic
│   ├── listEngine.ts          # Shopping List logic
│   ├── items.ts               # Item definitions (name, SVG path, category)
│   └── __tests__/             # Engine unit tests
│       ├── trayEngine.test.ts
│       └── matchEngine.test.ts
│
├── stores/                    # Zustand stores
│   ├── gameStore.ts
│   ├── settingsStore.ts
│   └── historyStore.ts
│
├── components/                # Shared components
│   ├── Timer.tsx
│   ├── ScoreDisplay.tsx
│   ├── DifficultySelector.tsx
│   ├── GameModeCard.tsx
│   ├── TrayBoard.tsx
│   ├── TrayItem.tsx
│   ├── AnswerGrid.tsx
│   └── __tests__/
│
├── pages/
│   ├── HomePage.tsx
│   ├── TrayGamePage.tsx
│   ├── MatchGamePage.tsx
│   ├── ResultsPage.tsx
│   ├── SettingsPage.tsx
│   └── HistoryPage.tsx
│
├── layouts/
│   └── GameLayout.tsx
│
├── assets/
│   ├── items/                 # 20 SVG everyday objects
│   └── themes/                # Card match themed images
│
├── hooks/
│   ├── useTimer.ts
│   ├── useGameFlow.ts
│   └── useLocalStorage.ts
│
├── i18n/
│   ├── en.json
│   ├── he.json
│   └── index.ts               # i18n provider + useTranslation hook
│
└── lib/
    ├── storage.ts             # localStorage abstraction
    ├── audio.ts               # Web Audio wrapper
    └── utils.ts               # Shared utilities (shuffle, random, etc.)
```

---

## 6. Key Technical Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Game logic separation | Pure TS engines, no React | Testable, portable, framework-agnostic |
| State management | Zustand (not Redux/Context) | Minimal boilerplate, TS-first, works outside React |
| Styling | Tailwind (not CSS modules) | Rapid prototyping, responsive utilities, RTL plugin |
| Animation | Framer Motion (not CSS only) | Complex gesture + layout animations for card flips, tray reveals |
| Assets | SVG (not PNG) | Scalable, themeable, lightweight, no licensing issues |
| Persistence | localStorage + abstraction | No backend in v1, easy to swap for cloud sync later |
| Build | Vite (not CRA/Next) | Fast dev server, no SSR needed, optimal for SPA |
| Testing | Vitest (not Jest) | Native Vite integration, faster, compatible API |

See `docs/DECISIONS.md` for the full decision log with alternatives considered.

---

## 7. Performance Budget

| Metric | Target | Measurement |
|--------|--------|-------------|
| First Contentful Paint | < 1.5s | Lighthouse |
| Time to Interactive | < 2.5s | Lighthouse |
| Largest Contentful Paint | < 2.0s | Lighthouse |
| JS Bundle (gzipped) | < 200KB | Vite build output |
| Animation frame rate | ≥ 60fps | Performance API |
| Interaction latency | < 16ms | Event → render |

**Strategies:**
- Lazy-load game mode pages (React.lazy + Suspense)
- Lazy-load SVG assets per game mode
- Tree-shake unused Framer Motion features
- Preload critical assets during study phase
