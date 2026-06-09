# Content Authoring Guide

How to add and edit slides in this deck. Two ways to do it:

- **A. Hand it to Claude** — write your content as plain text/outline and let Claude
  build the slides. *(Easiest — see ["Giving content to Claude"](#giving-content-to-claude).)*
- **B. Edit the HTML yourself** — copy a slide template into `index.html`.
  *(See ["Slide templates"](#slide-templates).)*

Either way, the **sidebar and the slide counter update automatically** — they are
generated from the slides in the markup. You never edit them by hand.

---

## The golden rule: everything must fit

Each slide is a **fixed `1280×720` canvas with no scrolling.** If your content is too
long to fit, **split it across two slides** rather than cramming. A good rule of thumb
per slide:

- **≤ 5 bullets**, or **≤ 4 steps**, or **1 short paragraph + 3–4 bullets**.
- Titles: one line is ideal, two at most.

---

## Where slides live

Every slide is a `<section>` inside the `#stage` container in `index.html`:

```html
<div class="stage" id="stage">
  <section class="slide" data-section="…" data-title="…"> … </section>
  <!-- more slides … -->
</div>
```

Two attributes drive navigation:

| Attribute | Purpose |
| --- | --- |
| `data-section` | Sidebar group heading (e.g. `Core Concepts`). Consecutive slides sharing a value are grouped together. |
| `data-title` | The label shown in the sidebar for this slide. |

**To reorder slides**, move the `<section>` blocks. **To add one**, copy a template
below and drop it in the right spot.

---

## Slide templates

Copy a block, paste it into `#stage`, and edit the text. Standard content slides
follow this skeleton:

```html
<section class="slide" data-section="SECTION" data-title="SIDEBAR LABEL">
  <div class="kicker">SMALL LABEL ABOVE TITLE</div>
  <h2 class="slide-title">The slide title</h2>
  <div class="slide-body">
    <!-- layout content goes here -->
  </div>
</section>
```

### 1. Bullets

```html
<section class="slide" data-section="Core Concepts" data-title="Issue types">
  <div class="kicker">Core Concepts</div>
  <h2 class="slide-title">Issue types</h2>
  <div class="slide-body">
    <ul class="bullet-list">
      <li><strong>Story</strong> — a unit of user-facing work</li>
      <li><strong>Task</strong> — a general to-do</li>
      <li><strong>Bug</strong> — something broken to fix</li>
      <li><strong>Epic</strong> — a large body of work spanning many issues</li>
    </ul>
  </div>
</section>
```

### 2. Lead paragraph + bullets

```html
<section class="slide" data-section="Core Concepts" data-title="What is Jira?">
  <div class="kicker">Core Concepts</div>
  <h2 class="slide-title">What is Jira?</h2>
  <div class="slide-body">
    <p class="lead">Jira is a tool for planning, tracking, and managing work — break
      projects into <em class="hi">trackable pieces</em> and see progress at a glance.</p>
    <ul class="bullet-list" style="margin-top:34px">
      <li><strong>Projects</strong> — a container for a team's work</li>
      <li><strong>Issues</strong> — individual tasks, bugs, or stories</li>
    </ul>
  </div>
</section>
```

> `<em class="hi">…</em>` highlights a phrase in the accent blue.

### 3. Numbered steps (how-to)

```html
<section class="slide" data-section="How To" data-title="Creating an issue">
  <div class="kicker">How To</div>
  <h2 class="slide-title">Creating an issue</h2>
  <div class="slide-body">
    <ol class="steps">
      <li>Click the <strong>Create</strong> button in the top bar</li>
      <li>Choose the <strong>project</strong> and <strong>issue type</strong></li>
      <li>Add a clear <strong>summary</strong> and description</li>
      <li>Set the <strong>assignee</strong> &amp; priority, then <strong>Create</strong></li>
    </ol>
    <!-- optional callout -->
    <div class="callout">
      <span class="ico">✺</span>
      <span>Tip: a good summary is short and specific.</span>
    </div>
  </div>
</section>
```

The numbers (01, 02, …) are generated automatically — don't type them.

### 4. Text + image

```html
<section class="slide" data-section="Core Concepts" data-title="The Jira Board">
  <div class="kicker">Core Concepts</div>
  <h2 class="slide-title">The Jira board</h2>
  <div class="slide-body">
    <div class="split">
      <div class="col">
        <ul class="bullet-list">
          <li>Columns represent <strong>workflow stages</strong></li>
          <li>Each card is an <strong>issue</strong> you can open</li>
          <li>Drag cards across to <strong>update status</strong></li>
        </ul>
      </div>
      <div class="media-frame">
        <img src="images/board-screenshot.png" alt="Example Jira board">
      </div>
    </div>
  </div>
</section>
```

### 5. Text + video

```html
<section class="slide" data-section="How To" data-title="Video walkthrough">
  <div class="kicker">How To</div>
  <h2 class="slide-title">Video walkthrough</h2>
  <div class="slide-body">
    <div class="split">
      <div class="col">
        <p class="lead">Watch the full issue lifecycle, from creation to
          <em class="hi">Done</em>.</p>
      </div>
      <div class="media-frame">
        <!-- YouTube / Loom embed -->
        <iframe src="https://www.youtube.com/embed/VIDEO_ID"
          title="Walkthrough" allowfullscreen
          allow="encrypted-media; picture-in-picture"></iframe>

        <!-- OR a local video instead of the iframe: -->
        <!-- <video src="images/walkthrough.mp4" controls></video> -->
      </div>
    </div>
  </div>
</section>
```

### 6. Agenda (two-column index)

```html
<section class="slide" data-section="Introduction" data-title="Agenda">
  <div class="kicker">Overview</div>
  <h2 class="slide-title">What we'll cover</h2>
  <div class="slide-body">
    <div class="agenda">
      <div class="item"><span class="num">01</span><span>What is Jira?</span></div>
      <div class="item"><span class="num">02</span><span>Projects &amp; issues</span></div>
      <div class="item"><span class="num">03</span><span>The board &amp; workflow</span></div>
      <div class="item"><span class="num">04</span><span>Creating an issue</span></div>
    </div>
  </div>
</section>
```

### 7. Cover / title slide

The first slide uses the special `cover` layout (dark, asymmetric). There's normally
only one. To edit it, change the text inside the existing
`<section class="slide cover">` — the headline, `.deck-sub`, the `.cover-chip`
labels, and the three `.meta-row` items (Audience / Duration / Format).

---

## Media assets

- **Images:** put files in the **`images/`** folder and reference them relatively:
  `src="images/your-file.png"`. Always add a meaningful `alt`.
- **Video (local):** also in `images/`, used with `<video src="images/clip.mp4" controls>`.
  Plays offline.
- **Video (embed):** YouTube/Loom `<iframe>`. Requires internet to play. For YouTube,
  use the **`/embed/VIDEO_ID`** URL form, not the normal watch URL.
- All media must sit inside a `.media-frame`, which auto-fits it so it can't overflow.

---

## Formatting helpers (inside any text)

| Want | Use |
| --- | --- |
| Bold emphasis | `<strong>…</strong>` |
| Accent-colored phrase | `<em class="hi">…</em>` |
| Ampersand, `<`, `>` literally | `&amp;` `&lt;` `&gt;` |
| Line break in a title | `<br>` |

---

## Giving content to Claude

You don't have to touch HTML. Write your content as a simple outline and ask Claude
to build it. Per slide, provide:

1. **Section** (sidebar group)
2. **Title**
3. **Layout** — one of: `bullets`, `lead + bullets`, `steps`, `text + image`,
   `text + video`, `agenda`
4. **The text**, plus any **image path / video URL**

### Example you can paste to Claude

```
Section: Core Concepts
Title: Issue types
Layout: bullets
- Story — a unit of user-facing work
- Task — a general to-do
- Bug — something broken to fix
- Epic — a large body of work

---
Section: How To
Title: Assigning work
Layout: text + image
Left bullets:
- Open the issue
- Click the Assignee field
- Pick a teammate
Image: images/assign-screenshot.png

---
Section: How To
Title: Workflow demo
Layout: text + video
Lead: A 2-minute tour of moving an issue to Done.
Video: https://www.youtube.com/embed/XXXXXXXX
```

Rougher notes are fine too — Claude will structure them and show you the result to
refine. You can also save your outline as a file (e.g. `content.md`) and tell Claude
to read it.

### Other inputs Claude can take

- An existing **Word / PDF / PowerPoint** draft — Claude reads it and ports the content
  into this deck's style (it restyles, rather than copying the original formatting).
- A topic list — e.g. *"make 8 slides covering X, Y, Z"* — and Claude drafts the full
  content for you to edit.
