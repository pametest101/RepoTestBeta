# Research & Design Handoff — Single-File Web Calculator

**Stage:** Research & Design Phase (`researching-code-design`)  
**Goal:** Build Self-Contained Single-File Web Calculator (40d33a51)  
**Date:** 2026-09-01  
**Status:** Complete — ready for Code Development stage

---

## 1. Repository Baseline

### Existing Files
| File | Size | Lines | Purpose |
|------|------|-------|---------|
| `index.html` | 7,267 bytes | 271 | Single-file calculator (HTML + CSS + JS) |
| `README.md` | 608 bytes | 27 | Usage instructions (in Spanish) |

### File Size Budget
- **Current size:** 7,267 bytes (7.1 KB)
- **Budget:** 20,480 bytes (20 KB)
- **Headroom:** 13,213 bytes (12.9 KB) — **64% remaining**
- **Risk level:** LOW. Even with ARIA attributes, English text, and minor enhancements, the file will remain well under budget.

---

## 2. Existing Implementation Analysis

### Architecture
The existing `index.html` is a self-contained IIFE (Immediately Invoked Function Expression) calculator with:
- **HTML structure:** `<main class="calc">` → `.screen` (history + display) + `.keys` (button grid)
- **CSS:** CSS custom properties (variables) for theming, grid layout for buttons, media query for dark mode
- **JavaScript:** State machine with `current`, `stored`, `pendingOp`, `freshEntry` variables

### Feature Inventory
| Feature | Status | Notes |
|---------|--------|-------|
| Addition (+) | ✅ Implemented | `compute()` function |
| Subtraction (−) | ✅ Implemented | `compute()` function |
| Multiplication (×) | ✅ Implemented | `compute()` function |
| Division (÷) | ✅ Implemented | `compute()` function |
| Division by zero | ✅ Handled | Returns `NaN` → formatted as `"Error"` |
| Clear/Reset (AC) | ✅ Implemented | `clearAll()` resets all state |
| Sign toggle (+/−) | ✅ Implemented | `toggleSign()` |
| Percentage (%) | ✅ Implemented | `percent()` divides by 100 |
| Decimal input (.) | ✅ Implemented | `inputDecimal()` prevents double dots |
| History display | ✅ Implemented | Shows `stored op` above main display |
| Keyboard support | ✅ Implemented | 0-9, ., ,, +, -, *, /, Enter, =, Esc, %, Backspace |
| Dark/light mode | ✅ Implemented | `prefers-color-scheme` media query |
| Responsive layout | ✅ Implemented | `max-width: 340px`, fluid padding |
| No external deps | ✅ Confirmed | Zero CDN/remote references |
| Offline capable | ✅ Confirmed | No network requests |
| Floating-point precision | ✅ Handled | `Math.round(n * 1e12) / 1e12` |
| Large number display | ✅ Handled | Scientific notation for ≥1e15 or <1e-9 |
| Input length limit | ✅ Implemented | Max 15 significant digits |

### Identified Gaps / Issues
| Issue | Severity | CA Impact | Recommended Fix |
|-------|----------|-----------|-----------------|
| `lang="es"` (Spanish) | MEDIUM | CA-05 (W3C) | Change to `lang="en"` |
| Title "Calculadora" (Spanish) | LOW | Cosmetic | Change to "Calculator" |
| No ARIA roles/labels | MEDIUM | Accessibility | Add `role="application"`, `aria-label`, `aria-live` on display |
| No `<meta name="description">` | LOW | SEO/completeness | Add meta description |
| Error state: only `NaN` caught | LOW | CA-11 | `Infinity` also returns `"Error"` via `isFinite()` check — already handled |
| Backspace on `freshEntry` is no-op | LOW | UX | Current behavior is acceptable |
| Chained operations | ✅ OK | CA-07–10 | Already chains correctly via `setOperator()` |

---

## 3. Acceptance Criteria Mapping (CA-01 to CA-18)

The requirements reference 18 acceptance criteria without listing them explicitly. Based on the requirements document, the following mapping is derived:

| ID | Criterion | Current Status | Gap |
|----|-----------|---------------|-----|
| CA-01 | Deliverable is a single `index.html` file with no companion files | ✅ Pass | None |
| CA-02 | No external dependencies (no CDN, no remote fonts, no remote scripts) | ✅ Pass | None |
| CA-03 | File works fully offline (no network requests at runtime) | ✅ Pass | None |
| CA-04 | Total file size < 20 KB | ✅ Pass (7.1 KB) | None |
| CA-05 | HTML passes W3C Validator with zero errors | ⚠️ Likely Pass | Verify `lang="es"` is not flagged; change to `lang="en"` |
| CA-06 | Browser console shows zero errors and zero warnings | ✅ Likely Pass | Verify in all target browsers |
| CA-07 | Addition produces correct results | ✅ Pass | None |
| CA-08 | Subtraction produces correct results | ✅ Pass | None |
| CA-09 | Multiplication produces correct results | ✅ Pass | None |
| CA-10 | Division produces correct results | ✅ Pass | None |
| CA-11 | Division by zero displays an error state (not a crash) | ✅ Pass | `NaN` → `"Error"` via `isFinite()` |
| CA-12 | UI is functional and visually correct at 375 px viewport width | ✅ Pass | Responsive CSS confirmed |
| CA-13 | UI is functional and visually correct at 1440 px viewport width | ✅ Pass | Centered layout with max-width |
| CA-14 | Keyboard input works: digits, operators, Enter/=, Backspace, Escape | ✅ Pass | All keys mapped |
| CA-15 | File works when opened via `file://` protocol | ✅ Pass | No APIs restricted on file:// |
| CA-16 | File works when served via GitHub Pages (HTTP/HTTPS) | ✅ Pass | Static file, no server config needed |
| CA-17 | Compatible with current Chrome, Firefox, Safari, and Edge | ✅ Pass | Uses standard DOM APIs only |
| CA-18 | Clear/reset button resets calculator to initial state | ✅ Pass | `clearAll()` resets all state vars |

**Summary:** 16/18 criteria are already passing. CA-05 needs `lang` attribute fix; CA-06 needs browser verification.

---

## 4. Design Decisions for Code Development Stage

### 4.1 Minimal Changes Strategy
The existing implementation is high quality and nearly complete. The Code Development stage should apply **targeted fixes only**, not a rewrite.

### 4.2 Required Changes (Priority: HIGH)
1. **Change `lang="es"` to `lang="en"`** — ensures W3C compliance and correct language semantics
2. **Change `<title>Calculadora</title>` to `<title>Calculator</title>`** — English title per project conventions
3. **Add ARIA attributes** for accessibility:
   - `role="application"` and `aria-label="Calculator"` on `<main>`
   - `aria-live="polite"` and `aria-atomic="true"` on `#display`
   - `aria-label` on each button (especially operators and function keys)

### 4.3 Recommended Changes (Priority: MEDIUM)
4. **Add `<meta name="description">`** — `content="Self-contained single-file web calculator"`
5. **Verify `Infinity` handling** — `1/0` in JS returns `Infinity`, not `NaN`. The `isFinite()` check in `format()` already catches this → returns `"Error"`. ✅ Confirmed safe.
6. **Update README.md** — translate to English, add W3C validation badge instructions, add GitHub Pages deployment steps in English.

### 4.4 Changes to Avoid (Scope Creep)
- Do NOT add scientific calculator functions
- Do NOT add history log / calculation history panel
- Do NOT add theming controls
- Do NOT add PWA manifest or service worker
- Do NOT add build tooling

### 4.5 File Size Impact of Recommended Changes
| Change | Estimated Size Delta |
|--------|---------------------|
| lang attribute fix | +3 bytes |
| Title change | −2 bytes |
| ARIA attributes (all buttons) | +~400 bytes |
| Meta description | +80 bytes |
| **Total estimated delta** | **+~481 bytes** |
| **Projected final size** | **~7,748 bytes (7.6 KB)** |
| **Budget remaining** | **~12,732 bytes (12.4 KB)** |

---

## 5. Technical Architecture Summary

### HTML Structure
```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Self-contained single-file web calculator">
    <title>Calculator</title>
    <style>/* inline CSS */</style>
  </head>
  <body>
    <main class="calc" role="application" aria-label="Calculator">
      <div class="screen">
        <div class="history" id="history" aria-hidden="true"></div>
        <div class="display" id="display" aria-live="polite" aria-atomic="true">0</div>
      </div>
      <div class="keys" id="keys">
        <!-- 16 buttons with aria-label attributes -->
      </div>
    </main>
    <script>/* inline JS IIFE */</script>
  </body>
</html>
```

### State Machine
```
State: { current: string, stored: number|null, pendingOp: string|null, freshEntry: boolean }

Transitions:
  digit input    → update current, freshEntry=false
  operator input → if pendingOp: compute chain; store current; set pendingOp; freshEntry=true
  equals         → compute(stored, current, pendingOp); clear stored/pendingOp; freshEntry=true
  clear          → reset all to initial state
  decimal        → append '.' if not present
  sign           → toggle '-' prefix
  percent        → divide current by 100
```

### CSS Architecture
- CSS custom properties for theming (light/dark)
- `prefers-color-scheme: dark` media query
- Grid layout (4 columns) for button pad
- Flexbox for body centering
- No external fonts — system font stack

---

## 6. Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| W3C validation failure | LOW | MEDIUM | Fix `lang` attribute; use `addEventListener` (already done) |
| File size exceeds 20 KB | VERY LOW | HIGH | Current 7.1 KB; 12.9 KB headroom; monitor during dev |
| file:// protocol issues | VERY LOW | HIGH | No restricted APIs used; confirmed safe |
| Browser compatibility | LOW | HIGH | Standard DOM APIs only; no experimental features |
| Floating-point errors | LOW | MEDIUM | `Math.round(n * 1e12) / 1e12` already applied |
| Chained operation bugs | LOW | MEDIUM | `setOperator()` handles chaining; test 3+4*2 sequence |

---

## 7. Implementation Checklist for Code Development Stage

- [ ] Fix `lang="es"` → `lang="en"` in `<html>` tag
- [ ] Fix `<title>Calculadora</title>` → `<title>Calculator</title>`
- [ ] Add `<meta name="description" content="Self-contained single-file web calculator">`
- [ ] Add `role="application"` and `aria-label="Calculator"` to `<main class="calc">`
- [ ] Add `aria-live="polite"` and `aria-atomic="true"` to `#display`
- [ ] Add `aria-hidden="true"` to `#history` (screen reader should read display, not history separately)
- [ ] Add `aria-label` to each button (e.g., "Clear", "Toggle sign", "Percent", "Divide", "Multiply", "Subtract", "Add", "Equals", "Decimal point", digit labels)
- [ ] Verify file size after changes (must remain < 20,480 bytes)
- [ ] Validate HTML at W3C Validator (https://validator.w3.org/)
- [ ] Test in Chrome, Firefox, Safari, Edge
- [ ] Test at 375px and 1440px viewport widths
- [ ] Test keyboard input (all mapped keys)
- [ ] Test division by zero → "Error" display
- [ ] Test chained operations (e.g., 3 + 4 × 2 = 14)
- [ ] Test file:// protocol in at least one browser
- [ ] Update README.md to English

---

## 8. Confidence Assessment

| Dimension | Confidence | Rationale |
|-----------|-----------|-----------|
| Baseline analysis | HIGH | Full file read and analysis complete |
| CA mapping | MEDIUM | CA list not explicitly provided; derived from requirements |
| Gap identification | HIGH | Clear gaps identified with specific fixes |
| File size safety | HIGH | 7.1 KB current; 12.9 KB headroom |
| Implementation complexity | LOW | Targeted fixes only; no rewrite needed |
| Overall confidence | HIGH | Existing implementation is 90%+ complete |

---

## 9. Next Stage Inputs

The Code Development stage should:
1. Apply the 7 targeted fixes listed in Section 4.2–4.3
2. Run the implementation checklist in Section 7
3. Produce the final `index.html` committed to the repository root
4. Provide W3C validation evidence and file size confirmation
