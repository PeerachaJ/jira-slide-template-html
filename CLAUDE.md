# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this project is

A **single-file, browser-based slide deck** for Jira user training. The entire
application — markup, styling, and behavior — lives in **`index.html`**. There is
**no build system, no framework, no package manager, and no server.** The deck is
opened directly as a `file://` URL.

When verifying a change, just open `index.html` in a browser (`start index.html` on
Windows). For automated checks, render it headless with Playwright against the
`file://` path and screenshot specific slides by toggling the `.active` class.

## Architecture (all inside `index.html`)

- **`:root` CSS variables** — the single source of truth for the theme (colors, the
  three font families, sidebar widths). Re-theme here; don't hardcode values elsewhere.
- **`.app`** — flex shell: `.sidebar` (left) + `.main` (right). Adding the
  `collapsed` class to `.app` shrinks the sidebar.
- **`.stage`** — a **fixed `1280×720`** element. JS scales it with
  `transform: scale()` so it always fits the viewport with **no scrolling**. This is
  the core constraint of the whole deck.
- **`.slide`** — each is a `<section class="slide">` absolutely positioned inside
  `.stage`; only the one with `.active` is shown. Carries `data-section` and
  `data-title` attributes.
- **`<script>`** at the bottom — vanilla JS, no dependencies. It:
  - builds the sidebar nav from the slides' `data-section` / `data-title`,
  - handles `goToSlide()`, keyboard nav, Prev/Next, counter, progress bar,
  - runs `fitStage()` on load / resize / sidebar toggle.

## Non-negotiable constraints

1. **Never introduce scrolling in the slide area.** Content must fit within the
   `1280×720` canvas. If it doesn't fit, **split it across multiple slides** — do not
   shrink text to illegibility or let content overflow. (The sidebar nav itself may
   scroll; the slide surface must not.)
2. **Keep it a single self-contained file.** Do not split CSS/JS into separate files
   or add a build step / npm dependencies unless the user explicitly asks. Google
   Fonts via `<link>` is the only external resource.
3. **Sidebar + counter are auto-generated** from the slide sections. To add/reorder
   slides, edit the `<section>` markup — do not hand-edit the nav list or counter.
4. **Preserve the design language.** Use the existing CSS variables and the
   established slide-layout classes (`.kicker`, `.slide-title`, `.bullet-list`,
   `.steps`, `.split`, `.media-frame`, `.agenda`, `.callout`, `.cover`). Don't invent
   parallel styles for the same purpose.

## Adding a slide (the normal task)

Copy an existing `<section class="slide" data-section="…" data-title="…">` block,
place it in the desired order inside `#stage`, and edit its content. See
**`CONTENT_GUIDE.md`** for the full catalog of layouts and copy-paste templates —
that file is the canonical reference for slide structure; keep it in sync if you
add a new layout pattern.

## Media

- Local assets go in `images/` and are referenced relatively (e.g.
  `images/foo.png`). Local `<video>` works offline; external `<iframe>` embeds
  (YouTube/Loom) require internet.
- All media sits inside a `.media-frame`, which constrains it (`object-fit: contain`)
  so it can never overflow the slide.

## Environment

- Windows host. Use the **PowerShell** tool for shell commands (`start`, `Remove-Item`,
  etc.), not Bash.
- Clean up any temporary verification scripts/screenshots (e.g. `_shot*.png`,
  `_shot.py`) before finishing — they are not part of the deliverable.
