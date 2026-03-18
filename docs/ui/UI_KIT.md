# UI Kit — Design System — MemoryGame

> **Version:** 1.0
> **Last updated:** 2026-03-18
> **Design philosophy:** Playful but clean. Kid-friendly without being childish. High contrast for accessibility.

---

## 1. Color Palette

| Token | Value | Usage |
|-------|-------|-------|
| `--color-primary` | `#6366F1` (Indigo 500) | Primary buttons, active states, selected items |
| `--color-primary-dark` | `#4F46E5` (Indigo 600) | Primary hover states |
| `--color-secondary` | `#F59E0B` (Amber 500) | Score highlights, badges, streaks |
| `--color-secondary-dark` | `#D97706` (Amber 600) | Secondary hover |
| `--color-background` | `#F8FAFC` (Slate 50) | Page background |
| `--color-surface` | `#FFFFFF` | Cards, panels, game boards |
| `--color-surface-alt` | `#F1F5F9` (Slate 100) | Alternate surface (tray background) |
| `--color-text` | `#1E293B` (Slate 800) | Body text |
| `--color-text-muted` | `#64748B` (Slate 500) | Secondary text, labels |
| `--color-success` | `#22C55E` (Green 500) | Correct answer, success states |
| `--color-success-bg` | `#DCFCE7` (Green 100) | Success background highlight |
| `--color-warning` | `#F59E0B` (Amber 500) | Timer warning (< 5s remaining) |
| `--color-danger` | `#EF4444` (Red 500) | Wrong answer, error states |
| `--color-danger-bg` | `#FEE2E2` (Red 100) | Error background highlight |
| `--color-tray` | `#DC6B5A` | Tray background (warm red, inspired by reference) |
| `--color-tray-border` | `#C05545` | Tray border / rim |
| `--color-game-bg` | `#334155` (Slate 700) | Dark game background (behind tray) |

### Dark Mode (future — RTL first)
Dark mode tokens to be defined in Sprint 02. Architecture supports it via CSS custom properties.

---

## 2. Typography

| Token | Value | Usage |
|-------|-------|-------|
| `--font-heading` | `'Nunito', sans-serif` | Headings, game titles, scores |
| `--font-body` | `'Inter', sans-serif` | Body text, labels, descriptions |
| `--font-mono` | `'JetBrains Mono', monospace` | Timer countdown, score numbers |

### Scale

| Level | Size | Weight | Line Height | Usage |
|-------|------|--------|-------------|-------|
| h1 | 2.25rem (36px) | 800 | 1.2 | Page titles ("Tray Memory") |
| h2 | 1.75rem (28px) | 700 | 1.3 | Section headers, mode names |
| h3 | 1.25rem (20px) | 600 | 1.4 | Card titles, sub-headers |
| body | 1rem (16px) | 400 | 1.6 | Descriptions, instructions |
| small | 0.875rem (14px) | 400 | 1.5 | Labels, metadata |
| timer | 3rem (48px) | 700 | 1.0 | Countdown timer display |
| score | 2.5rem (40px) | 800 | 1.0 | Final score display |

### Font Loading
- Google Fonts: Nunito (700, 800) + Inter (400, 500, 600) + JetBrains Mono (700)
- `font-display: swap` to prevent FOIT

---

## 3. Spacing

| Token | Value | Usage |
|-------|-------|-------|
| `--space-xs` | 4px | Tight gaps, icon padding |
| `--space-sm` | 8px | Inner component padding |
| `--space-md` | 16px | Standard gaps between elements |
| `--space-lg` | 24px | Section spacing, card padding |
| `--space-xl` | 32px | Page section gaps |
| `--space-2xl` | 48px | Major section separators |
| `--space-3xl` | 64px | Page top/bottom padding |

---

## 4. Components

### Buttons

| Variant | Background | Text | Border | Usage |
|---------|-----------|------|--------|-------|
| Primary | `--color-primary` | white | none | Start game, submit answer |
| Secondary | transparent | `--color-primary` | `--color-primary` | Settings, back navigation |
| Success | `--color-success` | white | none | Correct state, play again |
| Danger | `--color-danger` | white | none | Wrong state |
| Ghost | transparent | `--color-text` | none | Close, dismiss |
| Game Mode | `--color-surface` | `--color-text` | subtle shadow | Home screen mode cards |

- Border radius: 12px (rounded, playful)
- Min height: 48px (touch-friendly)
- Min tap target: 44×44px (WCAG compliance)
- Hover: scale(1.02) + shadow increase
- Active: scale(0.98) + shadow decrease
- Disabled: opacity 0.5, no pointer events

### Cards (Game Mode Selection)

- Background: `--color-surface`
- Border radius: 16px
- Padding: `--space-lg`
- Shadow: `0 2px 8px rgba(0,0,0,0.08)`
- Hover shadow: `0 4px 16px rgba(0,0,0,0.12)`
- Transition: `all 0.2s ease`
- "Coming Soon" badge: `--color-secondary` bg, white text, top-right corner

### Tray Board

- Background: `--color-tray` with subtle texture gradient
- Border: 4px solid `--color-tray-border` with rounded corners (20px)
- Shadow: inset shadow for depth effect
- Container: centered on `--color-game-bg` background
- Items: scattered layout (CSS Grid with slight random offsets)

### Tray Items

- Container: 64–96px depending on viewport
- SVG fills: multi-color, consistent style
- Label: below item, `small` font, `--color-text-muted`
- States:
  - Default: full opacity
  - Hover/tap: scale(1.1) + subtle glow
  - Selected (answer phase): blue ring (`--color-primary`) + checkmark overlay
  - Correct: green ring (`--color-success`) + pulse animation
  - Incorrect: red ring (`--color-danger`) + shake animation
  - Missing (revealed): fade-in with bounce

### Timer

- Display: `timer` font size, `--font-mono`
- Normal: `--color-text`
- Warning (< 5s): `--color-warning` + pulse animation
- Expired: `--color-danger`
- Shape: circular progress ring around the number

### Answer Grid

- Layout: CSS Grid, 4–5 columns on desktop, 3 on mobile
- Items: same as tray items but smaller (56–72px)
- Selectable: tap/click toggles selection state
- Max selections: matches `itemsToRemove` count (enforce in UI)

### Results Screen

- Score: `score` font size, centered, `--color-primary`
- Accuracy: percentage with color coding (green > 80%, yellow > 50%, red ≤ 50%)
- Breakdown: clean list with icons
- Actions: "Play Again" (primary) + "Home" (secondary)
- Animation: score counts up from 0 (Framer Motion spring)

---

## 5. Layout & Responsive Breakpoints

| Breakpoint | Width | Layout |
|-----------|-------|--------|
| Mobile | 375px–767px | Single column, stacked, full-width tray |
| Tablet | 768px–1023px | 2-column grid for mode cards, wider tray |
| Desktop | 1024px–1279px | 3-column grid, centered game board |
| Large | 1280px+ | Max-width container (1200px), generous spacing |

### Tailwind Config Extensions

```javascript
// tailwind.config.ts
{
  theme: {
    extend: {
      colors: {
        tray: { DEFAULT: '#DC6B5A', border: '#C05545' },
        game: { bg: '#334155' },
      },
      fontFamily: {
        heading: ['Nunito', 'sans-serif'],
        body: ['Inter', 'sans-serif'],
        mono: ['JetBrains Mono', 'monospace'],
      },
      borderRadius: {
        'game': '16px',
        'tray': '20px',
      },
    }
  }
}
```

---

## 6. Animation Tokens

| Animation | Duration | Easing | Usage |
|-----------|----------|--------|-------|
| Card flip | 400ms | `ease-in-out` | Card match mode |
| Item reveal | 300ms | `spring(1, 80, 10)` | Tray items appearing |
| Item remove | 500ms | `ease-out` | Items disappearing from tray |
| Score count-up | 1500ms | `spring(1, 60, 12)` | Results screen score animation |
| Correct pulse | 600ms | `ease-in-out` | Green pulse on correct answer |
| Wrong shake | 400ms | `ease-in-out` | Horizontal shake on wrong answer |
| Timer pulse | 500ms | `ease-in-out` | Timer warning below 5 seconds |
| Page transition | 200ms | `ease-out` | Route changes |

**Reduced motion:** All animations respect `prefers-reduced-motion: reduce`. When active, replace with instant opacity transitions (150ms, `ease`).

---

## 7. Accessibility

- **Contrast:** All text meets WCAG 2.1 AA (4.5:1 body, 3:1 large text)
- **Focus states:** 3px solid `--color-primary` ring with 2px offset on all interactive elements
- **Keyboard:** Tab through all game items, Enter/Space to select, Escape to deselect
- **Screen reader:** ARIA labels on tray items ("Pen — item 1 of 20"), live regions for timer, phase announcements
- **Touch targets:** Minimum 44×44px on all tappable elements
- **Color independence:** Never use color alone to convey info — always pair with icon/text/pattern
- **Motion:** Full `prefers-reduced-motion` support
- **RTL:** Tailwind RTL plugin. Layout mirrors automatically. Text alignment handled by `dir="rtl"`.
