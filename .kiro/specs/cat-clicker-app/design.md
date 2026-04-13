# Design Document: Cat Clicker App

## Overview

The Cat Clicker App is a single-page, self-contained web application delivered as one `.html` file. Users click a cat character to trigger random animated reactions, while a persistent click counter tracks total interactions. The app is purely client-side — no server, no build step, no login — and works via `file://` in any modern browser.

The design prioritizes simplicity: all logic lives in a small vanilla JS module, all styles come from Tailwind CSS (CDN) plus a handful of inline keyframe animations, and the cat itself is rendered as an emoji/CSS element with an optional image fallback.

---

## Architecture

The app is a single HTML file with three logical layers:

```
┌─────────────────────────────────────────┐
│              index.html                 │
│                                         │
│  ┌─────────────┐   ┌─────────────────┐  │
│  │  HTML/CSS   │   │   JavaScript    │  │
│  │  (layout +  │   │  (state + logic)│  │
│  │  Tailwind)  │   │                 │  │
│  └─────────────┘   └────────┬────────┘  │
│                             │           │
│                    ┌────────▼────────┐  │
│                    │   DOM (view)    │  │
│                    └─────────────────┘  │
└─────────────────────────────────────────┘
```

**Data flow:**
1. User clicks the cat element
2. `handleClick()` is called
3. State is updated (counter incremented, reaction selected)
4. DOM is updated to reflect new state
5. CSS animation class is applied; a timer resets to idle after the reaction duration

No frameworks, no bundler, no external JS dependencies beyond Tailwind CSS loaded from CDN.

---

## Components and Interfaces

### 1. Cat Element (`#cat`)

- Central interactive element — a large emoji cat (`🐱`) or `<img>` if a cat image URL is provided
- Receives the `click` event that drives all app logic
- Has CSS animation classes toggled on it: `animate-bounce`, `animate-spin`, `animate-shake`, etc.
- Falls back to an emoji/CSS cat if any image fails to load (`onerror` handler)

### 2. Reaction Display (`#reaction-display`)

- Shows the text label / emoji string for the current reaction (e.g., `"😻 Loves it!"`)
- Visible during a reaction, hidden (or empty) in idle state
- Updated synchronously on each click before the animation frame

### 3. Click Counter (`#click-counter`)

- Always-visible numeric display
- Updated synchronously on every click

### 4. App State (JS object)

```js
const state = {
  clickCount: 0,          // integer, starts at 0
  currentReaction: null,  // Reaction | null
  isAnimating: false,     // boolean — true while a reaction is in progress
  animationTimer: null,   // setTimeout handle | null
};
```

### 5. Reaction Pool (JS array)

```js
const REACTIONS = [
  { id: 'loves-it',   label: '😻 Loves it!',      animation: 'cat-bounce',  duration: 600 },
  { id: 'not-amused', label: '😾 Not amused.',     animation: 'cat-shake',   duration: 600 },
  { id: 'surprised',  label: '😸 Whoa!',           animation: 'cat-jump',    duration: 700 },
  { id: 'sleepy',     label: '😴 Zzz...',          animation: 'cat-wobble',  duration: 800 },
  { id: 'angry',      label: '🙀 Too much!',       animation: 'cat-spin',    duration: 600 },
  { id: 'happy',      label: '😺 Purring...',      animation: 'cat-pulse',   duration: 700 },
];
```

### 6. Core Functions

| Function | Signature | Responsibility |
|---|---|---|
| `pickReaction(pool, exclude?)` | `(Reaction[], string?) → Reaction` | Randomly selects a reaction, optionally avoiding the last one |
| `applyReaction(reaction)` | `(Reaction) → void` | Updates DOM + starts animation timer |
| `resetToIdle()` | `() → void` | Clears animation classes, hides reaction label |
| `handleClick()` | `() → void` | Orchestrates counter increment, reaction pick, DOM update |
| `incrementCounter()` | `() → void` | Updates `state.clickCount` and the counter DOM node |

---

## Data Models

### Reaction

```ts
interface Reaction {
  id: string;        // unique identifier, kebab-case
  label: string;     // display text shown in #reaction-display
  animation: string; // CSS class name applied to #cat during reaction
  duration: number;  // milliseconds the reaction is shown before idle reset
}
```

### AppState

```ts
interface AppState {
  clickCount: number;           // total clicks since page load
  currentReaction: Reaction | null;  // active reaction, null when idle
  isAnimating: boolean;         // true while a reaction animation is running
  animationTimer: number | null; // handle from setTimeout, null when idle
}
```

### CSS Animation Classes

Each animation is a named `@keyframes` block defined in a `<style>` tag:

| Class | Effect |
|---|---|
| `cat-bounce` | Vertical bounce (translateY) |
| `cat-shake` | Horizontal shake (translateX) |
| `cat-jump` | Scale up then down |
| `cat-wobble` | Rotation oscillation |
| `cat-spin` | Full 360° rotation |
| `cat-pulse` | Scale pulse (grow/shrink) |

---
