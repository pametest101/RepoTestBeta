# Calculator

A self-contained single-file web calculator. No dependencies, no build step.

## Usage

Open `index.html` in any modern browser (Chrome, Firefox, Safari, Edge).

Works directly from the filesystem (`file://` protocol) and via GitHub Pages.

## Features

- Core arithmetic: `+ − × ÷`, percentage, sign toggle
- Keyboard support: digits, `. ,`, `+ - * /`, `Enter`, `Backspace`, `Esc`, `%`
- Automatic light/dark theme (follows system preference)
- Responsive layout (375 px mobile through 1440 px desktop)
- Zero external dependencies — fully offline capable
- Single file under 20 KB

## GitHub Pages Deployment

```bash
git add index.html README.md
git commit -m "feat: self-contained single-file web calculator"
git push origin main
```

Then go to **Settings → Pages → Deploy from branch → `main` / root** and save.

Your calculator will be live at `https://<username>.github.io/<repo>/`.

> **Note:** After pushing an update, do a hard refresh (`Ctrl+Shift+R` / `Cmd+Shift+R`) to bypass any cached version.
