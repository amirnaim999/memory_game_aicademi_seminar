# Product Requirements Document (PRD) — MemoryGame

> **Version:** 1.0
> **Last updated:** 2026-03-18
> **Author:** FOUNDER (Amir)
> **Status:** Approved for Sprint 01

---

## 1. Overview

**Project Name:** MemoryGame

**One-line description:** An interactive, mobile-first web app that delivers multiple memory training game modes — tray recall, card matching, pattern memory, category challenges, and sequential list recall — for kids and adults.

**Problem:** Classic memory training exercises (tray games, card matching, pattern recall) are typically physical activities limited to classroom or home settings. There's no engaging, multi-mode digital version that combines these exercises into a single app with difficulty progression and score tracking.

**Target Users:**
- **Primary:** Children ages 6–14 looking to improve memory, attention, and concentration skills
- **Secondary:** Adults and seniors who want cognitive training in a fun, accessible format
- **Context:** Parents, teachers, and therapists looking for digital memory exercises

---

## 2. Core Features

| # | Feature | Description | Priority | Sprint |
|---|---------|-------------|----------|--------|
| 1 | **Tray Memory** | Display tray with 15–20 objects, remove 1–4 items, player identifies missing items | Must Have | Sprint 01 |
| 2 | **App Shell & Navigation** | Home screen, game mode selection, routing, responsive layout | Must Have | Sprint 01 |
| 3 | **Difficulty System** | Easy/Medium/Hard/Expert presets affecting item count, removal count, and timer | Must Have | Sprint 01 |
| 4 | **Score & History** | Scoring with accuracy + time bonus, persistent score history, streaks | Must Have | Sprint 01 |
| 5 | **Card Match (Pairs)** | Grid of face-down themed cards, flip two per turn, find all pairs | Must Have | Sprint 02 |
| 6 | **Pattern Memory** | Show sequence of items, cover them, player reproduces from memory | Nice to Have | Sprint 02 |
| 7 | **Category Challenge** | Name items in a category within time limit, odd-one-out, "what is it?" | Nice to Have | Sprint 03 |
| 8 | **Shopping List** | Sequential recall — each round adds one item, recall full list in order | Nice to Have | Sprint 03 |
| 9 | **Hebrew (RTL) Support** | Full i18n with Hebrew translation, RTL layout | Nice to Have | Sprint 02 |
| 10 | **Sound Effects** | Optional audio feedback for correct/incorrect, timer, celebrations | Nice to Have | Sprint 02 |

---

## 3. User Stories

### Story 1: Play Tray Memory Game
> As a **player**, I want to **study a tray of objects, have some removed, and guess which are missing**, so that **I can train my visual memory**.

**Acceptance Criteria:**
- [ ] Tray displays 15–20 randomly arranged everyday objects with labels
- [ ] Configurable study timer counts down (default 30 seconds for Medium)
- [ ] After timer expires, 1–4 items are removed (based on difficulty)
- [ ] Player selects which items they think are missing from a selection grid
- [ ] Submit button validates answers and shows results
- [ ] Correct/incorrect items are highlighted with animation
- [ ] Results screen shows score breakdown: correct count, accuracy %, time bonus, final score

### Story 2: Choose Difficulty
> As a **player**, I want to **select a difficulty level before starting a game**, so that **the challenge matches my skill level**.

**Acceptance Criteria:**
- [ ] Pre-game screen shows 4 difficulty options: Easy, Medium, Hard, Expert
- [ ] Each difficulty adjusts: items to remove (1/2/3/4), study time (45s/30s/20s/15s), total items (10/15/18/20)
- [ ] Selected difficulty persists in settings across sessions
- [ ] Difficulty affects scoring multiplier

### Story 3: View Score History
> As a **player**, I want to **see my past game scores and track my improvement**, so that **I'm motivated to keep playing and improving**.

**Acceptance Criteria:**
- [ ] Results page shows score after each game
- [ ] History persists in localStorage across browser sessions
- [ ] Player can view their best score and recent scores from home screen
- [ ] Current streak (consecutive games played) is tracked

### Story 4: Navigate Between Game Modes
> As a **player**, I want to **browse available game modes from a home screen and jump into any mode**, so that **I can choose the type of memory exercise I want**.

**Acceptance Criteria:**
- [ ] Home screen shows all game modes as cards with name, icon, and brief description
- [ ] Unavailable modes (future sprints) show "Coming Soon" badge
- [ ] Navigation works with browser back/forward buttons
- [ ] Layout is responsive: single column on mobile, grid on tablet/desktop

### Story 5: Play Card Match (Pairs) — Sprint 02
> As a **player**, I want to **flip cards to find matching pairs on a themed grid**, so that **I can train my spatial memory**.

**Acceptance Criteria:**
- [ ] Grid of face-down cards with themed image sets (Town, Animals, Food, Transport)
- [ ] Player flips two cards per turn — matched pairs stay face-up
- [ ] Tracks moves count, time, and calculates score
- [ ] Card flip animation is smooth (< 16ms interaction latency)

---

## 4. Out of Scope (v1)

- **No backend / server** — all data local, no user accounts
- **No multiplayer over network** — local turn-based only (Shopping List mode)
- **No cloud sync** — localStorage only (abstraction layer ready for future)
- **No monetization** — no ads, no in-app purchases
- **No native mobile app** — web only (PWA-ready architecture)
- **No AI-generated content** — all items and themes are predefined
- **No leaderboards** — personal history only

---

## 5. Game Mode Specifications

### 5.1 Tray Memory (Sprint 01 — Flagship)

**Inspired by:** Classic "Kim's Game" / tray memory exercise (see reference PDFs)

**Game Flow:**
1. **Setup** → Player selects difficulty
2. **Study Phase** → Tray displays all objects with countdown timer
3. **Transition** → Screen announces "X items will be removed — can you tell which are missing?"
4. **Challenge Phase** → Tray shown with items removed; player views a selection grid of ALL original items
5. **Answer Phase** → Player taps items they believe are missing, then submits
6. **Results Phase** → Correct answer revealed with animation, score calculated and saved

**Item Set (20 everyday objects from reference material):**
pen, pencil, paintbrush, apple, key, highlighter, spoon, candy/sweet, lightbulb, large coin, clothespin/peg, screwdriver, battery, bandage/plaster, small coin, clock, badge, scissors, screw, eraser/rubber

**Difficulty Presets:**

| Level | Total Items | Items Removed | Study Time | Score Multiplier |
|-------|------------|---------------|------------|-----------------|
| Easy | 10 | 1 | 45s | 1.0x |
| Medium | 15 | 2 | 30s | 1.5x |
| Hard | 18 | 3 | 20s | 2.0x |
| Expert | 20 | 4 | 15s | 3.0x |

**Scoring:**
- Base points: 100 per correct identification
- Accuracy bonus: (correct / total_removed) × 100
- Time bonus: If player submits answer quickly (remaining time in challenge phase × 2)
- Penalty: -50 per wrong selection
- Final score = (base + accuracy_bonus + time_bonus - penalties) × difficulty_multiplier

### 5.2 Card Match / Pairs (Sprint 02)

**Inspired by:** Classic pairs/concentration card game (see Town theme PDF)

**Themes with items:**
- **Town:** school, bus, bench, police car, bakery, traffic light, bicycle, van, stop sign, car, supermarket, church, motorcycle, police station, park, pizzeria, cinema, stadium, road, roundabout, zebra crossing, bus stop, charging station
- **Animals:** (to be defined)
- **Food:** (to be defined)
- **Transport:** (to be defined)

**Grid Sizes:**
- Easy: 3×2 (6 cards = 3 pairs)
- Medium: 4×3 (12 cards = 6 pairs)
- Hard: 4×4 (16 cards = 8 pairs)
- Expert: 6×4 (24 cards = 12 pairs)

### 5.3 Pattern Memory (Sprint 02)

**Flow:** Show N items in sequence → cover → player reproduces the pattern
- Starts with 3 items, increases on success
- Progressive difficulty: shapes → colors → mixed → abstract

### 5.4 Category Challenge (Sprint 03)

**Modes:**
- **Free Recall:** Name as many items in a category as possible within time limit
- **Odd One Out:** Identify the item that doesn't belong in a group
- **What Is It?:** Guess an item from description clues

### 5.5 Shopping List (Sprint 03)

**Flow:** "Mrs Brown went to market and bought..."
- Each round adds one item to a growing list
- Player must recall full list in correct order before adding a new item
- Solo mode against system or local turn-based multiplayer

---

## 6. Success Criteria

- [ ] Tray Memory mode fully playable with all 4 difficulty levels
- [ ] Score tracked and persisted across sessions
- [ ] Works on mobile (iOS Safari, Chrome Android) with touch interactions
- [ ] Works on desktop (Chrome, Firefox, Safari)
- [ ] First Contentful Paint < 1.5 seconds
- [ ] Game interactions run at 60fps (< 16ms latency)
- [ ] WCAG 2.1 AA accessible (keyboard nav, screen reader, ARIA labels)
- [ ] Total JS bundle < 200KB gzipped

---

## 7. Technical Constraints

| Constraint | Requirement |
|-----------|-------------|
| **Mobile-first** | iOS Safari + Chrome Android. Touch primary. Min viewport 375px. |
| **Offline-capable** | Works without network after initial load. Service worker for caching. |
| **Performance** | FCP < 1.5s. 60fps animations. Bundle < 200KB gzipped. |
| **RTL support** | Hebrew RTL layout ready. All strings in i18n JSON files. |
| **Accessibility** | WCAG 2.1 AA. Keyboard navigable. Screen reader compatible. Reduced motion support. |
| **No backend (v1)** | All state in localStorage via abstraction layer. |
| **Assets** | SVG illustrations only — no copyrighted images. All created or explicitly licensed. |
| **Sound** | Optional via Web Audio API. Muted by default. Toggle in settings. |
| **Framework** | React 18 + TypeScript + Vite. No SSR needed. |

---

## 8. References

Game design inspired by:
- `docs/knowledge/memorygames.pdf` — Overview of memory game types
- `docs/knowledge/memorygames_1.pdf` — Town theme card match printable
- `docs/knowledge/VirtualSessionsResourceTrayMemoryGame.pdf` — Tray memory game with 20 objects, detailed game flow
