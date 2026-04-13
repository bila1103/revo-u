# Implementation Plan: Cat Clicker App

## Overview

Build the entire app as a single `index.html` file using HTML5, Tailwind CSS (CDN), and vanilla JavaScript. Each task incrementally adds a working layer — structure, state, reactions, animations — and wires everything together at the end.

## Tasks

- [ ] 1. Scaffold the HTML file with Tailwind CDN and base layout
  - Create `index.html` with `<!DOCTYPE html>`, `<head>` (charset, viewport, Tailwind CDN `<script>` tag), and a centered `<body>` layout
  - Add a `<style>` block placeholder for custom `@keyframes` animations
  - Add a `<script>` block placeholder for app logic
  - Render the cat element (`#cat`) as a large emoji `🐱` centered in the viewport
  - Add the click counter element (`#click-counter`) always visible on the page, initialized to `0`
  - Add the reaction display element (`#reaction-display`) hidden/empty by default
  - _Requirements: 1.1, 1.2, 1.3, 4.1, 4.3, 6.1, 6.2_

- [ ] 2. Implement app state and counter logic
  - [ ] 2.1 Define the `state` object and `REACTIONS` pool in the `<script>` block
    - Implement `AppState` with `clickCount`, `currentReaction`, `isAnimating`, `animationTimer`
    - Define all 6 reactions from the design (`loves-it`, `not-amused`, `surprised`, `sleepy`, `angry`, `happy`)
    - _Requirements: 2.3, 3.1, 4.3_

  - [ ] 2.2 Implement `incrementCounter()`
    - Increment `state.clickCount` and update `#click-counter` text in the DOM synchronously
    - _Requirements: 2.3, 4.1, 4.2_

  - [ ]* 2.3 Write unit tests for counter logic
    - Test that `incrementCounter()` increments from 0, and from N to N+1
    - Test that `#click-counter` DOM text matches `state.clickCount` after each call
    - _Requirements: 4.2, 4.3_

- [ ] 3. Implement reaction selection and display
  - [ ] 3.1 Implement `pickReaction(pool, exclude?)`
    - Randomly select a reaction from the pool
    - When `exclude` is provided, avoid returning the same reaction id consecutively if pool size > 1
    - _Requirements: 2.1, 3.3_

  - [ ]* 3.2 Write unit tests for `pickReaction`
    - Test that it always returns a reaction from the pool
    - Test that with `exclude` set, it does not return the excluded reaction (run multiple times)
    - _Requirements: 3.3_

  - [ ] 3.3 Implement `applyReaction(reaction)`
    - Update `#reaction-display` with `reaction.label` and make it visible
    - Set `state.currentReaction` and `state.isAnimating = true`
    - Clear any existing `animationTimer` before starting a new one
    - Start a `setTimeout` for `reaction.duration` that calls `resetToIdle()`
    - _Requirements: 2.2, 3.2, 3.4, 5.3_

  - [ ] 3.4 Implement `resetToIdle()`
    - Clear animation CSS classes from `#cat`
    - Hide / clear `#reaction-display`
    - Set `state.isAnimating = false` and `state.currentReaction = null`
    - _Requirements: 5.2_

- [ ] 4. Implement CSS animations
  - Define all 6 `@keyframes` blocks in the `<style>` tag: `cat-bounce`, `cat-shake`, `cat-jump`, `cat-wobble`, `cat-spin`, `cat-pulse`
  - Write corresponding CSS classes that apply each keyframe with the appropriate duration and easing
  - Ensure each animation is visually distinct and completes within its reaction `duration`
  - _Requirements: 5.1, 5.2, 2.4_

- [ ] 5. Implement `handleClick()` and wire up the click event
  - [ ] 5.1 Implement `handleClick()`
    - Call `incrementCounter()`
    - Remove any active animation class from `#cat` (interrupt in-progress animation)
    - Call `pickReaction(REACTIONS, state.currentReaction?.id)`
    - Call `applyReaction(reaction)` — add the reaction's animation CSS class to `#cat`
    - Ensure the full sequence completes within 100ms of the click event
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 5.1, 5.3_

  - [ ] 5.2 Attach `handleClick` to the `#cat` element's `click` event on `DOMContentLoaded`
    - _Requirements: 2.1_

  - [ ]* 5.3 Write unit tests for `handleClick`
    - Test counter increments on each call
    - Test that a reaction is applied (animation class present on `#cat`)
    - Test that a second click while animating interrupts and starts a new reaction
    - _Requirements: 2.3, 5.3_

- [ ] 6. Checkpoint — Verify core interaction works end-to-end
  - Ensure all tests pass, ask the user if questions arise.
  - Open `index.html` via `file://` in a browser and confirm: cat is visible, clicking increments counter, reactions display with animation, idle state resets correctly.

- [ ] 7. Add image fallback and responsive polish
  - [ ] 7.1 Implement the `onerror` fallback on `#cat`
    - If an `<img>` src fails to load, replace with the emoji cat so core interaction remains functional
    - _Requirements: 6.3_

  - [ ] 7.2 Verify responsive layout across breakpoints
    - Confirm the layout renders correctly at 320px, 768px, 1280px, and 2560px viewport widths using browser dev tools
    - Adjust Tailwind utility classes as needed
    - _Requirements: 1.2_

- [ ] 8. Final checkpoint — Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for a faster MVP
- All code lives in a single `index.html` — no separate `.js` or `.css` files
- Tailwind CSS is loaded from CDN; no build step required
- Property-based tests are not included as the design has no Correctness Properties section; unit tests cover the core logic
