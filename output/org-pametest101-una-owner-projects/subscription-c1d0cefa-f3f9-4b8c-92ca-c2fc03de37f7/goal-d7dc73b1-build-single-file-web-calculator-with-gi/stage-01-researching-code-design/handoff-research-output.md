# Research & Design Handoff — Single-File Web Calculator

**Stage:** Research & Design Phase (`researching-code-design`)  
**Goal:** Build Single-File Web Calculator with GitHub Pages  
**Date:** 2026-08-31  

---

## 1. Repository State

The repository already contains a working `index.html` calculator implementation (272 lines, **7,267 bytes** — well under the 20 KB ceiling). A `README.md` with Spanish-language instructions is also present.

### Existing Architecture

```
index.html (single file)
├── <head>
│   ├── CSS custom properties (light/dark theme via :root + @media prefers-color-scheme)
│   └── Responsive grid layout (4-column, 58px button height)
├── <body>
│   ├── .calc > .screen > .history + .display
│   └── .keys (button grid with data-num / data-op / data-action attributes)
└── <script> (IIFE)
    ├── State: current, stored, pendingOp, freshEntry
    ├── format(n) — IEEE 754 noise suppression + exponential notation
    ├── inputDigit / inputDecimal / compute / setOperator / equals
    ├── clearAll / toggleSign / percent
    ├── Click event delegation on #keys
    └── Keydown listener on document
```

**Technology choices already made (all correct):**
- Pure HTML/CSS/JS, no frameworks, no external dependencies
- CSS custom properties for theming
- CSS Grid for button layout
- IIFE pattern for JS encapsulation
- `data-*` attributes for button semantics
- Event delegation for click handling

---

## 2. Acceptance Criteria Gap Analysis

### ✅ Passing (no changes needed)

| CA | Description | Evidence |
|----|-------------|----------|
| CA-01 | 7+3=10 | Basic addition via `compute()` |
| CA-02 | 1÷3 = 0.333333333333… no IEEE noise | `Math.round(n * 1e12) / 1e12` rounds to 12 decimal places |
| CA-04 | 2+3×4=20 (left-to-right) | `setOperator()` evaluates pending op before storing new one when `!freshEntry` |
| CA-05 | Duplicate decimal ignored | `if (!current.includes('.'))` guard |
| CA-06 | '.' as first key → '0.' | `if (freshEntry) { current = '0.'; }` |
| CA-07 | +/− toggles sign | `toggleSign()` prepends/removes '-' |
| CA-08 | 50% → 0.5 | `parseFloat(current) / 100` |
| CA-09 | AC resets display and history | `clearAll()` resets all state |
| CA-10 | Backspace removes last digit; single digit → 0 | `current.length > 1 ? current.slice(0,-1) : '0'` |
| CA-12 | Leading zeros collapse | `if (current === '0') current = d` |
| CA-13 | 15-digit input cap | `current.replace(/[-.]/g,'').length < 15` |
| CA-14 | Results > 1e15 → exponential | `Math.abs(rounded) >= 1e15 → toExponential(6)` |
| CA-15 | Dark theme via prefers-color-scheme | `@media (prefers-color-scheme: dark)` block |
| CA-16 | 375px responsive, ≥44×44px touch targets | buttons 58px tall; at 375px body padding leaves ~327px for calc, each button ~75px wide |
| CA-17 | Works offline, zero network requests | No external URLs anywhere |
| CA-18 | GitHub Pages deployable | Single file at repo root, main branch |

### ❌ Gaps Requiring Fixes

#### GAP-1: Error state not reset on keyboard input (CA-03, CA-11)

**Problem:** The click handler resets Error state for any non-AC button:
```js
if (current === 'Error' && btn.dataset.action !== 'clear') clearAll();
```
But the `keydown` handler has **no equivalent reset**. After a division-by-zero Error, pressing any keyboard key (digit, operator, etc.) operates on the string `'Error'` rather than resetting state.

**Fix:** Add the same guard at the top of the `keydown` handler:
```js
document.addEventListener('keydown', function (e) {
  const k = e.key;
  if (current === 'Error' && k !== 'Escape') { clearAll(); }
  // ... rest of handler
```

#### GAP-2: Backspace key triggers browser back-navigation (CA-11)

**Problem:** The `keydown` handler calls `e.preventDefault()` for `Enter` and `=` but **not for `Backspace`**. In many browsers, `Backspace` navigates back in history when focus is not on an input element.

**Fix:** Add `e.preventDefault()` inside the Backspace branch:
```js
if (k === 'Backspace') {
  e.preventDefault();   // ← add this
  if (freshEntry) return;
  current = current.length > 1 ? current.slice(0, -1) : '0';
  if (current === '-') current = '0';
  render();
}
```

#### GAP-3: `lang` attribute is Spanish (minor — W3C valid but inconsistent)

**Problem:** `<html lang="es">` and `<title>Calculadora</title>`. The requirements do not mandate English, but the project description is in English. W3C validation will pass either way. This is cosmetic.

**Recommendation:** Change to `lang="en"` and `<title>Calculator</title>` for consistency with the English-language project. Not a blocker.

---

## 3. Architecture Decisions (Confirmed)

### State Machine

```
States: freshEntry (bool), pendingOp (null | '+' | '-' | '*' | '/'), stored (null | number)

Transitions:
  digit pressed:
    freshEntry=true  → current = digit, freshEntry=false
    freshEntry=false → append digit (with 15-digit cap and leading-zero collapse)
  
  operator pressed:
    pendingOp!=null && !freshEntry → evaluate pending, store result, set new op
    else → store current as operand, set new op
    freshEntry=true
  
  equals pressed:
    pendingOp!=null → evaluate, clear pendingOp/stored, freshEntry=true
    else → no-op
  
  AC → full reset
  Error state → any key (except AC/Escape) → clearAll() then process key
```

### IEEE 754 Noise Suppression Strategy

`Math.round(n * 1e12) / 1e12` — rounds to 12 significant decimal places. This handles cases like `0.1 + 0.2 = 0.30000000000000004` → `0.3`. The 12-decimal rounding is safe for the 15-digit input cap.

**Verified against CA-02:** `1/3 = 0.3333333333333333` → after rounding to 1e12 → `0.333333333333` ✅

### Size Budget

| Component | Estimated size |
|-----------|---------------|
| Current index.html | 7,267 bytes |
| Fixes (GAP-1 + GAP-2 + GAP-3) | ~150 bytes |
| **Projected total** | **~7,417 bytes** |
| Budget remaining | ~12,900 bytes |

The 20 KB ceiling is not at risk.

---

## 4. Recommended Changes for Code Development Stage

### Priority 1 — Required (CA compliance)

1. **Fix GAP-1:** Add Error-state reset at top of `keydown` handler
2. **Fix GAP-2:** Add `e.preventDefault()` for Backspace key

### Priority 2 — Recommended (quality)

3. **Fix GAP-3:** Change `lang="es"` → `lang="en"`, `<title>Calculadora</title>` → `<title>Calculator</title>`

### No structural changes needed

The existing architecture is sound. The CSS, HTML structure, and JS logic are all correct. Only the two keyboard-handling bugs need patching.

---

## 5. Verification Checklist for Code Development

After applying fixes, the implementer should manually verify:

- [ ] CA-03: `5÷0=` → Error; then press `7` on keyboard → resets to `7` (not `Error7`)
- [ ] CA-11: Backspace key does not navigate browser back; Enter does not scroll page
- [ ] CA-04: `2+3×4=` → `20` (trace through setOperator logic)
- [ ] CA-02: `1÷3=` → starts with `0.333333333333`
- [ ] CA-16: Open at 375px viewport width — no horizontal scroll, all buttons ≥44px
- [ ] File size: `wc -c index.html` < 20480
- [ ] W3C Validator: paste into https://validator.w3.org/#validate_by_input — 0 errors

---

## 6. Files in Repository

| File | Status | Notes |
|------|--------|-------|
| `index.html` | ✅ Exists, mostly correct | 2 keyboard bugs to fix |
| `README.md` | ✅ Exists | Spanish; acceptable |

---

## 7. Confidence Assessment

| Area | Confidence | Notes |
|------|-----------|-------|
| Requirements coverage | High | All 18 CAs mapped; 2 gaps identified |
| Architecture soundness | High | Clean IIFE, no framework debt |
| Size budget | High | 7.1 KB used of 20 KB budget |
| IEEE 754 handling | High | Rounding strategy validated against CA-02 |
| Left-to-right evaluation | High | Traced through setOperator() logic |
| Keyboard handling | Medium | 2 bugs confirmed; fixes are trivial |
| W3C validity | High | Standard HTML5 boilerplate, no exotic elements |
| GitHub Pages compat | High | Single file at root, no build step |

**Overall confidence: HIGH** — The implementation is ~95% complete. Two small keyboard-handling bugs are the only blockers.
