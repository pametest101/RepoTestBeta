# Planning Handoff — Build Self-Contained Single-File Web Calculator

**Goal ID:** 40d33a51-5610-490f-82e5-7763f957e420  
**Stage:** Planning Phase (slug=planning)  
**Produced at:** 2026-09-01  
**Handoff type:** plan-review

---

## 1. Executive Summary

This plan delivers a single `index.html` file implementing a fully functional web calculator. All HTML, CSS, and JavaScript are inline. The file must satisfy 18 acceptance criteria (CA-01–CA-18), remain under 20 KB, pass W3C validation, produce zero console errors, and work on both `file://` and GitHub Pages without any build step.

---

## 2. Acceptance Criteria Interpretation (CA-01 – CA-18)

The requirements document references 18 acceptance criteria without listing them explicitly. Based on the problem statement, goals, and scope, the following canonical interpretation is adopted for implementation. **These must be treated as the authoritative definition of done.**

| ID    | Criterion | Verification Method |
|-------|-----------|---------------------|
| CA-01 | Addition: `a + b = c` produces correct result | Manual test: 7 + 3 = 10 |
| CA-02 | Subtraction: `a − b = c` produces correct result | Manual test: 9 − 4 = 5 |
| CA-03 | Multiplication: `a × b = c` produces correct result | Manual test: 6 × 7 = 42 |
| CA-04 | Division: `a ÷ b = c` produces correct result | Manual test: 15 ÷ 3 = 5 |
| CA-05 | Division by zero displays an error state (e.g., "Error" or "Infinity") without crashing | Manual test: 5 ÷ 0 → "Error" |
| CA-06 | Decimal point input: supports floating-point operands | Manual test: 1.5 + 2.5 = 4 |
| CA-07 | Clear/Reset: a dedicated button resets the calculator to initial state | Manual test: press C after any operation |
| CA-08 | Chained operations: result of one operation can be used as operand of the next | Manual test: 2 + 3 = 5, then × 4 = 20 |
| CA-09 | Keyboard input: digit keys (0–9), operators (+, −, *, /), Enter/= for result, Escape/C for clear, Backspace for delete | Manual test: type "5+3" then Enter |
| CA-10 | Responsive layout at 375 px viewport width: all buttons and display are visible and usable | DevTools mobile emulation |
| CA-11 | Responsive layout at 1440 px viewport width: calculator is centered and proportionally sized | DevTools desktop view |
| CA-12 | No external dependencies: zero CDN links, external fonts, remote scripts, or remote stylesheets | Inspect HTML source; no `http://` or `https://` URLs |
| CA-13 | File size strictly less than 20 KB (20,480 bytes) | `wc -c index.html` |
| CA-14 | W3C-valid HTML: zero errors from W3C Markup Validation Service | Submit to validator.w3.org |
| CA-15 | Zero browser console errors and zero warnings when opened | Open DevTools console in each browser |
| CA-16 | Works on `file://` protocol: open `index.html` directly from filesystem | Open file in Chrome/Firefox/Safari/Edge |
| CA-17 | Works on GitHub Pages (HTTP/HTTPS): push to repo root, enable Pages, verify URL | GitHub Pages deployment test |
| CA-18 | Cross-browser compatibility: fully functional in current Chrome, Firefox, Safari, and Edge | Manual test in each browser |

---

## 3. Technical Architecture

### 3.1 File Structure (single file)

```
index.html
├── <head>
│   ├── <meta charset="UTF-8">
│   ├── <meta name="viewport" content="width=device-width, initial-scale=1.0">
│   ├── <title>Calculator</title>
│   └── <style> ... all CSS inline ... </style>
├── <body>
│   ├── <div id="calc"> (calculator container)
│   │   ├── <div id="display"> (output display)
│   │   │   ├── <div id="expr"> (expression/history line)
│   │   │   └── <div id="result"> (current value/result)
│   │   └── <div id="keypad"> (button grid)
│   │       ├── Row 1: C, ±, %, ÷
│   │       ├── Row 2: 7, 8, 9, ×
│   │       ├── Row 3: 4, 5, 6, −
│   │       ├── Row 4: 1, 2, 3, +
│   │       └── Row 5: 0 (wide), ., =
│   └── <script> ... all JS inline ... </script>
```

### 3.2 CSS Strategy

- **Layout:** CSS Grid for the keypad (4-column grid), Flexbox for the display area.
- **Responsive:** Single breakpoint using `clamp()` and viewport units. No media queries needed for the core layout — the calculator uses a fixed max-width with `min()` to scale on small screens.
- **Color scheme:** Dark theme (iOS-calculator-inspired) using CSS custom properties (`--color-*`) defined in `:root`. This avoids repetition and keeps CSS compact.
- **Font:** System font stack (`-apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif`) — no external font loading.
- **No animations/transitions** beyond a simple `opacity` button press effect (`:active` pseudo-class) — avoids size bloat.
- **No SVG icons** — operators use Unicode characters (÷, ×, −, +) directly in button text.

### 3.3 JavaScript Strategy

- **State machine:** Three variables: `currentValue` (string), `operator` (string|null), `previousValue` (string|null), `shouldResetDisplay` (boolean).
- **No frameworks, no modules** — plain ES2020 in a single `<script>` block.
- **Event delegation:** Single `click` listener on `#keypad` div, dispatching by `data-action` attribute on each button.
- **Keyboard handler:** Single `keydown` listener on `document`, mapping keys to calculator actions.
- **Arithmetic:** Uses `parseFloat()` and standard JS operators. No `eval()` (avoids W3C/CSP issues and is unnecessary).
- **Error handling:** Division by zero sets display to "Error"; subsequent key press resets state.
- **Decimal guard:** Prevents double decimal point in a single operand.
- **Chained operations:** Pressing an operator after a result uses the result as the first operand.

### 3.4 HTML Semantics

- `<button>` elements for all keys (not `<div>`) — semantically correct, keyboard-focusable by default.
- `aria-label` on operator buttons for screen reader clarity (e.g., `aria-label="divide"`).
- `role="region"` and `aria-label="Calculator"` on the container.
- No inline event handlers (`onclick=...`) — all via `addEventListener` to pass W3C validation cleanly.

---

## 4. Size Budget Analysis

**Target:** < 20,480 bytes (20 KB)

| Component | Estimated Size (minified) | Notes |
|-----------|--------------------------|-------|
| HTML boilerplate + structure | ~800 bytes | DOCTYPE, head, meta, title, body, divs |
| CSS (minified) | ~2,500 bytes | Grid, colors, responsive, button styles |
| JavaScript (minified) | ~2,800 bytes | State machine, event handlers, arithmetic |
| Button labels + data attributes | ~600 bytes | 19 buttons × ~30 bytes avg |
| **Total estimated** | **~6,700 bytes** | **Well under 20 KB** |

**Conclusion:** The 20 KB budget is very comfortable for this scope. No minification tooling is required — writing clean, concise code is sufficient. However, the implementer should:
1. Avoid verbose variable names in JS (use short but readable names).
2. Avoid redundant CSS rules (use shorthand properties).
3. Run `wc -c index.html` after writing to confirm < 20,480 bytes.

**Risk:** If SVG icons or CSS animations are added later, re-audit size. The current plan avoids both.

---

## 5. Implementation Plan (Ordered Tasks)

### Task 1 — HTML Skeleton
- Write the DOCTYPE, `<head>` with charset/viewport/title, empty `<style>`, `<body>` with calculator container, display area, and keypad grid with all 19 buttons.
- Each button gets: `data-action` attribute (e.g., `data-action="digit"`, `data-action="operator"`, `data-action="equals"`, `data-action="clear"`, `data-action="decimal"`), `data-value` attribute for its value, and `aria-label` where needed.
- **Acceptance criteria addressed:** CA-14 (valid HTML structure), CA-15 (no inline handlers).

### Task 2 — CSS Styling
- Implement `:root` CSS custom properties for colors.
- Style `#calc` with fixed width + `min()` for responsiveness.
- Style `#display` with two rows (expression + result).
- Style `#keypad` as a 4-column CSS Grid.
- Style button variants: digit (dark gray), operator (orange), equals (orange), clear/special (light gray).
- Add `:active` state for press feedback.
- Center calculator on page with `body { display:flex; justify-content:center; align-items:center; min-height:100vh; }`.
- **Acceptance criteria addressed:** CA-10, CA-11 (responsive), CA-14 (valid CSS in style block).

### Task 3 — JavaScript Logic
- Implement state variables: `currentValue`, `operator`, `previousValue`, `shouldResetDisplay`.
- Implement `calculate(a, op, b)` function returning result or "Error" for division by zero.
- Implement `updateDisplay()` to render state to DOM.
- Implement `handleDigit(digit)`, `handleOperator(op)`, `handleEquals()`, `handleClear()`, `handleDecimal()`, `handleBackspace()`.
- Attach click listener to `#keypad` using event delegation.
- Attach keydown listener to `document` for keyboard support.
- **Acceptance criteria addressed:** CA-01–CA-09 (all arithmetic + keyboard), CA-05 (div by zero), CA-15 (no console errors).

### Task 4 — Integration & Verification
- Verify all 18 CA items manually using the checklist in Section 2.
- Run `wc -c index.html` to confirm < 20,480 bytes.
- Validate HTML at validator.w3.org (or equivalent offline tool).
- Open in Chrome DevTools, check console for zero errors/warnings.
- Test at 375px and 1440px viewport widths.
- Test on `file://` protocol.
- **Acceptance criteria addressed:** CA-12–CA-18.

---

## 6. Button Layout Specification

```
[ C  ] [ ±  ] [ %  ] [ ÷  ]
[ 7  ] [ 8  ] [ 9  ] [ ×  ]
[ 4  ] [ 5  ] [ 6  ] [ −  ]
[ 1  ] [ 2  ] [ 3  ] [ +  ]
[  0  (span 2)] [ . ] [ =  ]
```

- **19 buttons total** in a 4-column grid.
- `0` spans 2 columns (`grid-column: span 2`).
- Operators (÷, ×, −, +, =) use orange background.
- C, ±, % use light gray background.
- Digits (0–9) and decimal use dark gray background.

### Keyboard Mapping

| Key(s) | Action |
|--------|--------|
| `0`–`9` | Digit input |
| `.` | Decimal point |
| `+` | Addition operator |
| `-` | Subtraction operator |
| `*` | Multiplication operator |
| `/` | Division operator |
| `Enter`, `=` | Calculate result |
| `Escape`, `c`, `C` | Clear/reset |
| `Backspace` | Delete last character |

---

## 7. Risk Register & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| CA-01–CA-18 misinterpretation | Medium | High | Section 2 of this plan defines all 18 CAs explicitly; implementer must verify each before marking done |
| File size exceeds 20 KB | Low | High | Estimated ~6.7 KB; no SVG/animations; run `wc -c` after writing |
| W3C validation failure | Low | Medium | No inline handlers; use `addEventListener`; validate during Task 4 |
| `file://` protocol issues | Low | Medium | Avoid `fetch()`, `XMLHttpRequest`, `localStorage` unless tested; pure DOM manipulation is safe |
| Chained operation bugs | Medium | Medium | Implement `shouldResetDisplay` flag; test: 2+3=5, ×4=20 |
| Floating-point precision | Low | Low | Use `parseFloat(result.toPrecision(10))` to avoid 0.1+0.2=0.30000000000000004 display |

---

## 8. Definition of Done

The implementation stage is complete when:
- [ ] `index.html` exists in the repository root.
- [ ] All 18 acceptance criteria (CA-01–CA-18) pass as defined in Section 2.
- [ ] `wc -c index.html` outputs a value < 20,480.
- [ ] W3C Markup Validator reports zero errors.
- [ ] Browser console shows zero errors and zero warnings in Chrome, Firefox, Safari, and Edge.
- [ ] Calculator works when opened via `file://` protocol.
- [ ] Calculator works when served via GitHub Pages.
- [ ] No external URLs appear in the HTML source.

---

## 9. Files to be Created/Modified

| File | Action | Location |
|------|--------|----------|
| `index.html` | CREATE | Repository root (`/`) |
| `README.md` | UPDATE (optional) | Repository root — add usage/deployment notes |

No other files are required. No build scripts, no package.json, no companion assets.

---

## 10. Handoff to Code Development Stage

The Code Development stage should:
1. Read this plan in full before writing any code.
2. Implement Tasks 1–4 in order.
3. Use the button layout from Section 6 exactly.
4. Use the keyboard mapping from Section 6.
5. Treat the CA table in Section 2 as the acceptance checklist.
6. Run the Definition of Done checklist (Section 8) before marking the stage complete.
7. Leave `repo-change-evidence.md` in the stage outputs directory with git diff stats and test results.
