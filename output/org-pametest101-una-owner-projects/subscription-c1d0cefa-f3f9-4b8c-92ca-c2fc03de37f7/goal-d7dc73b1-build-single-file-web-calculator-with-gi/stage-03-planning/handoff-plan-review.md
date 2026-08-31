# Planning Phase Handoff — Single-File Web Calculator

## Stage: Planning Phase (slug=planning)
## Goal: Build Single-File Web Calculator with GitHub Pages
## Goal ID: d7dc73b1-35ef-4dec-ac96-6726249a4450

---

## 1. Executive Summary

This plan covers the complete implementation of a single `index.html` file that delivers a fully functional calculator. The implementation is straightforward: one file, no build tooling, no external dependencies. The dominant constraint is the **20 KB size ceiling** with all HTML, CSS, and JS inline. Based on the feature set, a well-written implementation should land between 12–17 KB, leaving comfortable headroom.

Left-to-right evaluation (no operator precedence) is explicitly accepted — this simplifies the arithmetic engine significantly.

---

## 2. File Architecture

### Single Deliverable
```
index.html   ← entire application (HTML + <style> + <script>)
```

### HTML Document Structure
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Calculator</title>
  <style>/* all CSS here */</style>
</head>
<body>
  <div class="calculator">
    <div class="display">
      <div class="history" id="history"></div>
      <div class="current" id="current">0</div>
    </div>
    <div class="buttons">
      <!-- 4×5 grid of buttons -->
    </div>
  </div>
  <script>/* all JS here */</script>
</body>
</html>
```

---

## 3. CSS Architecture

### Theming Strategy
Use CSS custom properties (variables) for all colors. Override via `prefers-color-scheme: dark` media query.

```css
:root {
  --bg: #f0f0f0;
  --calc-bg: #d4d4d2;
  --display-bg: #1c1c1e;
  --display-text: #ffffff;
  --btn-num: #ffffff;
  --btn-op: #ff9f0a;
  --btn-fn: #a5a5a5;
  --btn-text-fn: #000000;
  --btn-text-op: #ffffff;
  --btn-text-num: #000000;
  --shadow: rgba(0,0,0,0.2);
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg: #1c1c1e;
    --calc-bg: #2c2c2e;
    --display-bg: #000000;
    --btn-num: #333333;
    --btn-fn: #636366;
    --btn-text-num: #ffffff;
    --btn-text-fn: #ffffff;
  }
}
```

### Layout Strategy
- CSS Grid for the button pad: `grid-template-columns: repeat(4, 1fr)`
- Calculator container: `max-width: 375px`, centered, `min-width: 320px`
- Button minimum size: `min-height: 44px; min-width: 44px` (touch target requirement)
- Display area: flex column, right-aligned text
- History line: smaller font, muted color, above main display

### Responsive Design
- Mobile-first: base styles target 375px
- No horizontal scroll: `overflow-x: hidden` on body, `width: 100%` on calculator
- Buttons use `aspect-ratio: 1` or fixed `min-height` to maintain tap targets
- Font sizes use `clamp()` or viewport-relative units for scaling

### Button Grid Layout (4 columns × 5 rows)
```
Row 1: AC  +/−  %   ÷
Row 2:  7   8   9   ×
Row 3:  4   5   6   −
Row 4:  1   2   3   +
Row 5:  0(wide) .  =
```
The `0` button spans 2 columns (`grid-column: span 2`).

---

## 4. JavaScript Architecture

### State Model
```javascript
const state = {
  current: '0',        // string being displayed/built
  operator: null,      // pending operator: '+', '-', '*', '/'
  operand: null,       // number (float) stored before operator
  justEvaled: false,   // true after = pressed; next digit starts fresh
  hasError: false,     // true when display shows 'Error'
};
```

### Core Functions

#### `updateDisplay()`
- Sets `#current` text to `state.current`
- Sets `#history` text based on `state.operand` and `state.operator`

#### `inputDigit(digit)`
- If `hasError` or `justEvaled`: reset state, start fresh with digit
- If `current === '0'` and digit !== '.': replace (leading zero collapse)
- If digit count (significant digits) >= 15: ignore
- Append digit to `current`
- `justEvaled = false`

#### `inputDecimal()`
- If `hasError` or `justEvaled`: reset, set current to `'0.'`
- If `current` already contains `.`: ignore (CA-05)
- If `current === '0'`: set to `'0.'` (CA-06)
- Else: append `'.'`

#### `inputOperator(op)`
- If `hasError`: ignore
- If `operand !== null` and `!justEvaled`: evaluate pending operation first (left-to-right)
- Store `parseFloat(current)` as `operand`
- Store `op` as `operator`
- Set `justEvaled = false`
- Update history line: `"${formatNumber(operand)} ${opSymbol}"`

#### `evaluate()`
- If `operator === null` or `operand === null`: no-op
- Compute result based on operator
- Division by zero: set `current = 'Error'`, `hasError = true`, clear state
- Otherwise: format result, set `current`, clear `operator`/`operand`, `justEvaled = true`

#### `toggleSign()`
- If `hasError`: ignore
- If `current !== '0'`: negate `parseFloat(current)`, format back to string

#### `inputPercent()`
- If `hasError`: ignore
- Divide `parseFloat(current)` by 100, format back

#### `backspace()`
- If `hasError` or `justEvaled`: reset to `'0'`
- If `current.length === 1`: set to `'0'`
- Else: `current = current.slice(0, -1)`

#### `allClear()`
- Reset entire state to initial values
- Display `'0'`, clear history

### Number Formatting / IEEE 754 Noise Suppression

```javascript
function formatResult(n) {
  if (!isFinite(n)) return 'Error';
  if (Math.abs(n) >= 1e15) return n.toExponential();
  // Suppress floating-point noise: round to 12 significant digits
  const rounded = parseFloat(n.toPrecision(12));
  // Remove trailing zeros after decimal
  return String(rounded);
}
```

**Key insight**: `toPrecision(12)` then `parseFloat()` then `String()` eliminates most IEEE 754 noise (e.g., `0.1 + 0.2 = 0.3` not `0.30000000000000004`). 12 significant digits is safe — well within the 15-digit display cap.

### 15-Digit Input Cap
```javascript
function countSignificantDigits(str) {
  return str.replace(/[^0-9]/g, '').replace(/^0+/, '').length;
}
// In inputDigit: if countSignificantDigits(state.current) >= 15, return early
```

### Keyboard Event Handling
```javascript
document.addEventListener('keydown', (e) => {
  const key = e.key;
  if ('0123456789'.includes(key)) { inputDigit(key); e.preventDefault(); }
  else if (key === '.' || key === ',') { inputDecimal(); e.preventDefault(); }
  else if (key === '+') { inputOperator('+'); e.preventDefault(); }
  else if (key === '-') { inputOperator('-'); e.preventDefault(); }
  else if (key === '*') { inputOperator('*'); e.preventDefault(); }
  else if (key === '/') { inputOperator('/'); e.preventDefault(); }
  else if (key === 'Enter' || key === '=') { evaluate(); e.preventDefault(); }
  else if (key === 'Escape') { allClear(); e.preventDefault(); }
  else if (key === 'Backspace') { backspace(); e.preventDefault(); }
  else if (key === '%') { inputPercent(); e.preventDefault(); }
});
```

`e.preventDefault()` is called on all handled keys to suppress browser defaults (scroll on Space, form submit on Enter, back navigation on Backspace, etc.).

### Button Click Handling
Each button has a `data-action` attribute. A single delegated event listener on the `.buttons` container dispatches to the appropriate function.

```html
<button data-action="digit" data-value="7">7</button>
<button data-action="operator" data-value="/">÷</button>
<button data-action="ac">AC</button>
```

```javascript
document.querySelector('.buttons').addEventListener('click', (e) => {
  const btn = e.target.closest('button');
  if (!btn) return;
  const { action, value } = btn.dataset;
  switch (action) {
    case 'digit': inputDigit(value); break;
    case 'decimal': inputDecimal(); break;
    case 'operator': inputOperator(value); break;
    case 'equals': evaluate(); break;
    case 'ac': allClear(); break;
    case 'sign': toggleSign(); break;
    case 'percent': inputPercent(); break;
    case 'backspace': backspace(); break;
  }
});
```

---

## 5. Acceptance Criteria Implementation Mapping

| CA | Implementation |
|----|---------------|
| CA-01: 7+3=10 | `inputDigit('7')` → `inputOperator('+')` → `inputDigit('3')` → `evaluate()` → `7+3=10` ✓ |
| CA-02: 1÷3=0.333... | `toPrecision(12)` gives `0.333333333333` ✓ |
| CA-03: 5÷0=Error | Division by zero check in `evaluate()` ✓ |
| CA-04: 2+3×4=20 | Left-to-right: `2+3=5`, then `5×4=20`; history shows `5 ×` ✓ |
| CA-05: Duplicate decimal ignored | `if (current.includes('.')) return` in `inputDecimal()` ✓ |
| CA-06: `.` first → `0.` | `if (current === '0') current = '0.'` ✓ |
| CA-07: +/− toggle | `toggleSign()` negates `parseFloat(current)` ✓ |
| CA-08: 50%=0.5 | `inputPercent()` divides by 100 ✓ |
| CA-09: AC resets | `allClear()` resets all state ✓ |
| CA-10: Backspace | `backspace()` with single-digit → `'0'` fallback ✓ |
| CA-11: Keyboard | Full `keydown` handler with `preventDefault` ✓ |
| CA-12: Leading zeros | Replace `'0'` with digit (not append) ✓ |
| CA-13: 15-digit cap | `countSignificantDigits` guard in `inputDigit` ✓ |
| CA-14: >1e15 exponential | `if (Math.abs(n) >= 1e15) return n.toExponential()` ✓ |
| CA-15: Dark theme | `@media (prefers-color-scheme: dark)` CSS block ✓ |
| CA-16: 375px responsive | Mobile-first grid, `min-height: 44px` buttons ✓ |
| CA-17: Offline | Zero external URLs in the file ✓ |
| CA-18: GitHub Pages | `index.html` at repo root, main branch ✓ |

---

## 6. Size Budget Analysis

| Component | Estimated Size |
|-----------|---------------|
| HTML boilerplate + structure | ~800 bytes |
| CSS (variables, layout, buttons, theming) | ~3,000 bytes |
| JavaScript (state + all functions) | ~4,500 bytes |
| Button markup (20 buttons) | ~1,500 bytes |
| **Total estimated** | **~9,800 bytes** |
| **Budget** | **20,480 bytes (20 KB)** |
| **Headroom** | **~10,680 bytes (~52%)** |

The implementation has ample headroom. Even with comments and readable formatting, staying under 20 KB is not a concern.

---

## 7. Implementation Risks & Mitigations

| Risk | Mitigation |
|------|-----------|
| IEEE 754 noise in results | Use `toPrecision(12)` → `parseFloat()` → `String()` pipeline |
| File size exceeds 20 KB | Estimated ~10 KB; headroom is ~52%; measure with `wc -c index.html` |
| Keyboard conflicts with browser | `preventDefault()` on all handled keys |
| 375px layout breaks | Mobile-first CSS, test at 375px viewport, `min-height: 44px` on all buttons |
| `0.` display on first decimal | Explicit check: `if (current === '0') current = '0.'` |
| Error state not clearing | `hasError` flag checked at start of every input function |
| `justEvaled` state confusion | Flag set on `=`, cleared on any digit/operator input |

---

## 8. Implementation Order for Code Development Stage

1. **HTML skeleton** — DOCTYPE, head, meta viewport, title, body structure
2. **Button grid markup** — all 20 buttons with `data-action`/`data-value` attributes
3. **CSS base** — reset, calculator container, display area, button grid
4. **CSS theming** — CSS custom properties, dark mode media query
5. **CSS responsive** — 375px layout, touch targets, font sizing
6. **JS state** — state object, `updateDisplay()` function
7. **JS digit/decimal input** — `inputDigit()`, `inputDecimal()` with all guards
8. **JS operator/evaluate** — `inputOperator()`, `evaluate()` with left-to-right logic
9. **JS auxiliary** — `toggleSign()`, `inputPercent()`, `backspace()`, `allClear()`
10. **JS keyboard** — `keydown` event listener
11. **JS button dispatch** — delegated click listener
12. **Validation** — check file size, verify all 18 CA criteria manually

---

## 9. Key Implementation Decisions

1. **No operator precedence**: Evaluate immediately when a second operator is pressed. `state.operand` holds the left operand, `state.operator` holds the pending op. When a new operator arrives, compute `operand op current` first, then store result as new operand.

2. **History line content**: Shows `"<operand> <operator_symbol>"` while waiting for the right operand. Cleared after `=`. Example: `"5 ×"` while user types the second number in `2+3×4`.

3. **Error recovery**: Any key press after an error resets state (via `hasError` check at the top of each input function).

4. **`justEvaled` flag**: After `=`, if user presses a digit, start fresh (don't append to result). If user presses an operator, use the result as the left operand for the next operation.

5. **Significant digit counting**: Count only `[0-9]` characters, strip leading zeros. This correctly handles `0.333333333333` (12 significant digits after the leading zero).

6. **Button visual feedback**: Use CSS `:active` pseudo-class for press feedback — no JS needed.

7. **W3C validity**: Use semantic `<button>` elements (not `<div>`), proper `lang` attribute, valid DOCTYPE, no deprecated attributes.

---

## 10. Handoff to Code Development Stage

The Code Development stage should implement `index.html` exactly as specified above. No ambiguity remains in the requirements. The implementation is a single file with:
- ~20 button elements in a 4-column CSS grid
- CSS custom properties for theming with dark mode media query
- A simple state machine in vanilla JavaScript
- One `keydown` listener and one delegated `click` listener

**Confidence**: High. All 18 acceptance criteria have clear, concrete implementations. The size budget has 52% headroom. No external dependencies, no build tooling, no ambiguity.
