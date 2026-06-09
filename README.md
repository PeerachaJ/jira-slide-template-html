# Jira User Training — Slide Deck

A self-contained, browser-based presentation for onboarding new team members to Jira.
No build step, no dependencies, no server required — just open the file.

---

## Quick start

Open **`index.html`** in any modern browser:

- **Double-click** `index.html` in your file explorer, **or**
- From a terminal:
  ```powershell
  start index.html        # Windows (PowerShell)
  ```
  ```bash
  open index.html         # macOS
  xdg-open index.html     # Linux
  ```

That's it. The deck loads instantly.

> **Note on video slides:** the video-embed demo uses an external `<iframe>`, so the
> *video* needs an internet connection to play. Everything else works fully offline.

---

## How to use the deck

| Action | How |
| --- | --- |
| Next slide | `→` · `Space` · `PageDown` · **Next ›** button |
| Previous slide | `←` · `PageUp` · **‹ Prev** button |
| Jump to a slide | Click its title in the left sidebar |
| First / last slide | `Home` / `End` |
| Collapse / expand sidebar | The **≡** button at the top of the sidebar |

The current position and a progress bar are shown in the bottom control bar.

---

## Layout & behavior

- **Fixed 16:9 canvas** — every slide is a fixed `1280×720` surface that is
  scaled (letterboxed) to fit the window. **There is never any scrolling**, at any
  window size. Content that doesn't fit on one slide should be split across slides.
- **Collapsible left sidebar** — lists all slides grouped by section, with the active
  slide highlighted. The main area re-fits automatically when you collapse/expand it.
- **Single file** — all HTML, CSS, and JavaScript live in `index.html`. The sidebar
  and slide counter are generated automatically from the slides in the markup.

---

## Project structure

```
jira-training-slide-html/
├── index.html          ← the entire deck (HTML + CSS + JS inline)
├── images/             ← image & video assets referenced by slides
│   └── board-placeholder.svg
├── README.md           ← this file
├── CLAUDE.md           ← guidance for Claude Code when editing this project
└── CONTENT_GUIDE.md    ← how to author / add slide content
```

---

## Adding or editing content

See **[CONTENT_GUIDE.md](CONTENT_GUIDE.md)** for the full authoring guide — it covers
every slide layout (bullets, steps, text+image, text+video, agenda), copy-paste
templates, and how to hand content to Claude to have it built for you.

The short version: each slide is a `<section class="slide">` inside the `#stage`
container in `index.html`. Copy an existing section, change its `data-section`,
`data-title`, and inner content, and the sidebar + counter update themselves.

---

## Design

The deck uses an **editorial / Swiss-tech** aesthetic:

- **Type:** Fraunces (display) · Archivo (UI/body) · Space Mono (labels) — loaded from Google Fonts.
- **Palette:** deep ink-navy canvas, warm off-white slide surface, electric-blue accent,
  warm-coral spark. Defined as CSS custom properties in the `:root` block of `index.html`.

To re-theme, edit the CSS variables in `:root` (colors, fonts, sidebar width, etc.).
