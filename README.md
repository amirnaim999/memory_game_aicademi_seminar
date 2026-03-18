# MemoryGame — Multi-Mode Digital Memory Training

> Train your memory with interactive game modes: tray recall, card matching, pattern memory, category challenges, and sequential list recall.

---

## What is MemoryGame?

MemoryGame is a **mobile-first web application** that brings classic memory training exercises to the digital world. Inspired by cognitive games used in education and therapy, it offers multiple game modes designed to improve memory, attention, and concentration for both kids and adults.

### Game Modes

| Mode | Description | Status |
|------|-------------|--------|
| **Tray Memory** | Study a tray of objects, some are removed — guess which are missing | Sprint 01 (Active) |
| **Card Match** | Flip cards to find matching pairs on themed grids | Sprint 02 |
| **Pattern Memory** | Memorize and reproduce sequences of items | Sprint 02 |
| **Category Challenge** | Name items in a category, find the odd one out, guess from clues | Sprint 03 |
| **Shopping List** | Sequential recall — remember a growing list of items in order | Sprint 03 |

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | React 18 + TypeScript |
| Build | Vite 5 |
| Styling | Tailwind CSS 3 |
| Animation | Framer Motion |
| State | Zustand |
| Routing | React Router v6 |
| Unit Tests | Vitest + React Testing Library |
| E2E Tests | Playwright |
| Deployment | Vercel |

---

## Quick Start

### Prerequisites
- Node.js 18+ and npm
- Git

### Setup

```bash
# 1. Clone the repo
git clone <repo-url>
cd memory_game_aicademi_seminar

# 2. Install dependencies
npm install

# 3. Set up environment
cp .env.example .env
# Edit .env if needed

# 4. Start dev server
npm run dev
# → Opens at http://localhost:5173

# 5. Run tests
npm run test          # Unit tests (Vitest)
npx playwright test   # E2E tests (Playwright)
```

---

## Project Structure

```
├── src/
│   ├── engine/        # Pure TS game logic (tray, match, pattern, etc.)
│   ├── stores/        # Zustand state management
│   ├── components/    # Shared UI components
│   ├── pages/         # Route-level pages
│   ├── layouts/       # Layout wrappers
│   ├── assets/        # SVG items, theme images
│   ├── hooks/         # Custom React hooks
│   ├── i18n/          # Internationalization (en, he)
│   └── lib/           # Utilities (storage, audio, etc.)
├── tests/
│   ├── e2e/           # Playwright E2E tests
│   └── screenshots/   # Captured screenshots
└── docs/
    ├── PRD.md         # Product requirements
    ├── ARCHITECTURE.md# Technical architecture
    ├── DECISIONS.md   # Decision log (ADRs)
    ├── ui/UI_KIT.md   # Design system
    └── sprints/       # Sprint plans & reports
```

### Key Architecture Decision

Game logic lives in **pure TypeScript engine modules** (`src/engine/`) — completely decoupled from React. This means game logic is independently testable, framework-agnostic, and easy to reason about. React components call engine functions but never contain game logic directly.

---

## Development Workflow (AI-Assisted / Vibe Coding)

This project uses **Vibe Coding** — AI does most of the coding, humans make the decisions.

### Roles

| Role | Command | Purpose |
|------|---------|---------|
| CTO | `/project:cto` | Architecture, planning, code review |
| DEV | `/project:dev` | Implementation, features, bug fixes |
| QA | `/project:qa` | Testing, quality gates, bug discovery |

### Workflow

```
1. PLAN    →  /project:cto  →  Design, break into tasks
2. BUILD   →  /project:dev  →  Implement features
3. VERIFY  →  /project:qa   →  Test, find bugs
4. REPEAT  →  Next sprint
```

---

## Available Scripts

```bash
npm run dev          # Start Vite dev server
npm run build        # Production build
npm run test         # Run Vitest unit tests
npm run test:watch   # Vitest in watch mode
npm run lint         # ESLint + TypeScript check
npm run preview      # Preview production build

npx playwright test              # E2E tests
npx playwright test --ui         # Interactive mode
npx playwright test --debug      # Debug mode
npx playwright show-report       # View test report
```

---

## Sprint Status

| Sprint | Goal | Status |
|--------|------|--------|
| **01** | Core Tray Memory mode + App Shell | PLANNING |
| 02 | Card Match + Pattern Memory + i18n | Backlog |
| 03 | Category Challenge + Shopping List | Backlog |

---

## License

MIT
