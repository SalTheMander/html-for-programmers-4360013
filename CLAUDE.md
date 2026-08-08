# CLAUDE.md

Guidance for AI assistants working in this repository.

## What this repository is

Exercise files for the LinkedIn Learning course **HTML for Programmers** by Emma Bostian.
It is *courseware*, not an application: a set of standalone, hand-authored HTML pages that a
learner opens in a browser while following along with the videos.

Consequences for how you work here:

- **There is no build system, package manager, test suite, linter config, or CI for the code.**
  No `package.json`, no `node_modules`, no bundler. Do not add one.
- **Every file is a complete, self-contained HTML document.** No shared CSS file, no shared JS
  file, no templating, no partials. Duplication between files is intentional — each page must
  stand alone so a learner can open just that one.
- **Pedagogy outranks best practice.** Some files are deliberately incomplete, deliberately
  broken, or deliberately non-semantic because that is the point of the lesson. Do not "fix"
  them (see [Files that are intentionally wrong](#files-that-are-intentionally-wrong)).

## Layout

```
start/      Pre-lesson state — what the learner has open when a video begins
end/        Post-lesson state — the completed solution for that video
assets/     Media referenced by the exercise files (images, .mp3, .mp4)
images/     Four PNGs, unreferenced by any HTML (see note below)
favicon.ico Repo-level favicon; not linked from any exercise file
.devcontainer/, .vscode/  Editor + Codespaces setup for learners
.github/    CODEOWNERS, issue/PR templates, branch-copy workflow
```

`start/` and `end/` mirror each other file-for-file. Adding, renaming, or deleting a file in
one almost always means doing the same in the other.

### File naming

`CC-VV-kebab-case-title.html` where `CC` is the chapter number and `VV` the video number
within that chapter:

| Chapter | Topic | Files |
| --- | --- | --- |
| 01 | HTML fundamentals | `01-03-inline-vs-block-elements`, `01-04-nesting-elements`, `01-05-non-semantic-elements` |
| 02 | Content types | `02-03-text-content`, `02-04-forms`, `02-05-tables`, `02-06-media-content` |
| 03 | Comments & debugging | `03-01-code-comments`, `03-02-debugging-html` |
| 04 | Challenges | `04-01-create-a-blog-post-list`, `04-02-create-a-class-schedule`, `04-03-create-an-office-hours-schedule`, `04-04-create-a-flower-delivery-service` |
| 05 | HTML + JavaScript | `05-01-the-dom`, `05-02-dynamically-generate-html-…` |

Numbering starts at `01-03` because the first two videos of chapter 1 have no exercise file.
This is normal for LinkedIn Learning repos — do not renumber to close the gap.

**Known naming inconsistency:** the chapter 5 finale is
`start/05-02-dynamically-generate-html-with-javascript.html` but
`end/05-02-dynamically-generate-html-elements-with-javascript.html` (the end file has the extra
word `elements`). This is the only start/end pair whose names differ. Leave it alone unless
explicitly asked to rename — the filenames may be referenced in the recorded video or course
materials.

## Conventions in the HTML

Match these exactly when editing or adding a file.

- **Boilerplate.** Every file opens with the same head, verbatim:

  ```html
  <!DOCTYPE html>
  <html lang="en">

  <head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Title Case Of The Lesson</title>
  </head>
  ```

  The `<title>` is the lesson name in Title Case (e.g. `Inline vs. Block Elements`,
  `Create A Blog Post List`) and is identical between the `start/` and `end/` copy.

- **Formatting.** 2-space indent, Prettier defaults as configured in `.vscode/settings.json`
  (`editor.formatOnSave`, `editor.tabSize: 2`). Most `end/` files have been run through
  Prettier — that is why they have blank lines around `<head>`/`<body>` and rewrapped
  paragraph text — while several `start/` files have not. A large part of the diff between a
  start/end pair is often pure reflow, not lesson content. Do not reformat a `start/` file
  just to make its diff smaller.

- **Assets are referenced as `../assets/<file>`**, relative from `start/` or `end/`. Chapter 4
  challenge solutions use `../assets/flowers.png`, `apartment.png`, `traveling.png`;
  `02-06-media-content` uses `beach.png`, `chill-out.mp3`, `writing-in-a-journal.mp4`, plus one
  remote image from `explorecalifornia.org`. Chapter 5 references `avatar-1..4.png` from
  JavaScript.

- **`images/` is dead weight.** Its four PNGs (`beach`, `ella-northridge`, `richard-klein`,
  `samson-brown`) are byte-identical duplicates of files in `assets/` and no HTML file points
  at them. Do not add new references to `images/`; use `assets/`. Do not delete `images/`
  either without being asked.

- **CSS and JS live inline or not at all.** Only the chapter 5 files contain a `<script>`, and
  it is an inline block at the bottom of `<body>`. There are no `<link rel="stylesheet">` tags
  anywhere and no `.css` or `.js` files in the repo. Keep it that way.

- **Choose the meaningful element.** `end/` solutions use real headings (`h1`–`h3`), `<p>`,
  `<ul>`/`<ol>`/`<li>`, `<table>`, `<label for>` paired with `<input id>`, and descriptive `alt`
  text rather than generic containers. `<header>`, `<nav>`, and `<main>` appear only in
  `03-02-debugging-html` and `05-01-the-dom`; `<article>`, `<section>`, and `<figure>` appear
  nowhere. `<div>`/`<span>` are used deliberately — `01-05-non-semantic-elements` is the lesson
  that *introduces* them, and the chapter 4 challenge solutions build card layouts from `<div>`.
  Don't "upgrade" those to sectioning elements.

## The start → end contract

Each pair encodes a single lesson. The recurring shapes, with the actual diffs:

1. **Markup-the-content lessons** — `start/` holds unmarked plain text (or nothing at all) and
   `end/` wraps it in the right elements. `02-03-text-content` goes from a wall of recipe text
   to `h1`/`h2`/`h3`/`p`/`ul`/`ol`. `02-04-forms`, `02-05-tables`, and `04-02`/`04-03`/`04-04`
   start from a completely empty `<body>`. `02-06-media-content` starts from three placeholder
   comments (`<!-- Images -->`, `<!-- Audio -->`, `<!-- Video -->`).
2. **Add-the-container lessons** — `start/` has flat, working markup and `end/` groups it.
   `01-05-non-semantic-elements` starts with three ungrouped `img`/`h3`/`p`/`button` runs and
   ends with each wrapped in a `<div>` plus a `<span style="color: blue;">` around the country.
   `01-04-nesting-elements` starts with an empty body and ends with one nested card.
3. **Challenge lessons** (chapter 4) — `start/` is an empty body, sometimes with the copy
   provided as a comment block (`<!-- Text: -->` followed by raw lines); `end/` is the full
   solution.
4. **Fill-in-the-script lessons** (chapter 5) — HTML is identical on both sides; only the
   inline `<script>` body differs. `05-01` gets the `childNodes` walk, `05-02` gets the
   `createElement` loop below the already-present `socials` array.
5. **Fix-the-bug lesson** (`03-02-debugging-html`) — `start/` contains deliberate errors.
6. **Formatting-only pair** — `01-03-inline-vs-block-elements` is byte-equivalent ignoring
   whitespace; the `end/` copy is just Prettier-formatted. There is no content change to make.

When you change a lesson's content, update **both** halves so the pair stays coherent: the
`start/` file must remain the honest "before" for the `end/` file's "after".

### Files that are intentionally wrong or empty

- `start/03-02-debugging-html.html` — contains a misspelled `<haeder>` opening tag closed by
  `</header>`, an unclosed `<h1>`, and improperly nested `</div>`/`</h1>`. **These are the
  exercise.** Never fix them in `start/`; the fixes belong only in `end/`. (Note that the
  `<a href="##">` on the Home link is *not* fixed in `end/` either — leave it as-is in both.)
- An empty or near-empty `<body>` in a `start/` file is correct, not a missing or truncated
  file. This applies to `01-04`, `02-04`, `02-05`, `02-06`, and all four chapter 4 files.
- `start/03-01-code-comments.html` has bare text where a comment should be; the `end/` file
  wraps it in `<!-- -->`. That one-line diff is the whole lesson.
- `start/05-01` and `start/05-02` have an empty (or partially filled) `<script>` block on
  purpose — the learner types the JavaScript during the video.

## Working with the files

There is nothing to install and nothing to run.

- **Preview a page:** open the file directly in a browser, or use the Live Server extension
  (pinned in `.devcontainer/devcontainer.json`, configured for port 5501 in
  `.vscode/settings.json`). Note that `liveServer.settings.root` is set to `/docs`, a directory
  that does not exist in this repo — if Live Server 404s, that setting is why; serve the repo
  root instead.
- **Verify a change:** open the page and look at it, and check the browser console for the
  chapter 5 files. There is no automated check to run.
- **Codespaces / devcontainer:** `.devcontainer/devcontainer.json` installs the GitHub theme,
  Prettier, ESLint, Live Server, and Stylelint. Prettier is the only one that affects the files
  in this repo.

## Git and GitHub

- Branch naming for this session's work is specified in the task instructions; follow that.
- `main` is the canonical branch. `.github/workflows/main.yml` runs
  `planetoftheweb/copy-to-branches` on **manual dispatch only** to fan `main` out to per-video
  branches — a LinkedIn Learning publishing convention. Do not trigger it, and do not assume
  other branches exist locally.
- `CONTRIBUTING.md` states this repo does not accept external pull requests. That governs
  outside contributors; it does not block work requested by the repo owner in this session.
- Licensing: LinkedIn Learning Exercise File License (`LICENSE`), Copyright 2023 LinkedIn
  Corporation (`NOTICE`). Leave the license, `NOTICE`, `CONTRIBUTING.md`, and the README's
  course-URL/thumbnail footer links intact.
- `.gitignore` covers `.DS_Store`, `node_modules`, `.tmp`, `npm-debug.log`.

## Before you finish

- Did you change a `start/` file? Confirm its `end/` counterpart is still the correct "after".
- Did you add a lesson file? Add it to **both** `start/` and `end/` with the same
  `CC-VV-title.html` name and the same `<title>`.
- Did you touch an asset path? It should be `../assets/…`, and the file should exist.
- Did you accidentally "fix" a deliberate bug in `start/03-02`, or fill in a `start/` body that
  is supposed to be empty? Revert it.
