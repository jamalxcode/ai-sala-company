# CLAUDE.md

This file gives Claude Code guidance for working in this repository.

## Overview

"Ultimate AI Website Resources Directory" is a curated, single-page directory of AI tools, live at https://ai.sala.company. It groups tools into 12 categories (Presentations & Slides, Research & Productivity, Image Generation, Writing & Copywriting, Video, Audio & Voice, Meeting & Productivity, Website Building, Design & Creative, SEO & Marketing, Chat & Assistants, Educational & Learning), plus a "Quick Reference: Anonymous & Free Tools" box. It is a static, hand-written page: plain HTML with an inline `<style>` block and a small inline script. There is no framework, no build step, no dependencies and no tests.

## Commands

No package.json or tooling exists. To preview, open `index.html` in a browser or serve the folder with any static server, for example:

```bash
python3 -m http.server 8000
```

There is no build, lint or test command.

## Architecture

The repo has only `index.html`, `README.md`, `LICENSE` and `CNAME`.

- `index.html` contains everything:
  - `<style>` in `<head>`: gradient background, card container (max-width 1200px), table styling, and one `@media (max-width: 768px)` block for mobile.
  - The body has one `<h2>` and a `.section-description` paragraph per category, followed by a `<table>` with the columns **Tool | URL | Free/Anonymous Use | Best For & Key Features**.
  - The row markup pattern to copy when adding a tool:
    ```html
    <tr>
        <td class="tool-name">Name</td>
        <td><a href="https://example.com" class="url-link" target="_blank" rel="noopener noreferrer">example.com</a></td>
        <td><span class="free-status free-limited">Yes (limited)</span></td>
        <td class="features"><strong>Headline</strong> rest of description.</td>
    </tr>
    ```
    The status classes are `free-yes`, `free-limited` and `free-no`.
  - `.quick-reference`: a hand-maintained summary list. Update it when a tool's free/anonymous status changes.
  - `.note` disclaimer, then a `.scroll-top` button.
  - Inline script: smooth scrolling for `#` anchors, and shows the scroll-to-top button once the page has scrolled past 300px.
- No external data, APIs, storage or service worker.

## Deployment

There is no `.github/workflows` directory and no `.nojekyll` file, so the site is published by GitHub Pages' branch-based deploy ("Deploy from a branch", configured in the repo settings rather than in this repo), serving `main` as-is. The custom domain comes from `CNAME` (`ai.sala.company`). **Treat every push to `main` as a live deploy.** Don't delete or rename `CNAME`.

## Conventions and gotchas

- The GoatCounter analytics snippet at the end of `<body>` (endpoint `https://salacompany.goatcounter.com/count`, skipped on localhost, paths prefixed with `location.host` so all `*.sala.company` apps share one dashboard) must stay intact.
- Every external link uses `target="_blank" rel="noopener noreferrer"`. Keep that on new links.
- Keep the MIT copyright header comment at the top of `index.html`.
- The page is English-only (`lang="en"`, LTR). Check the 768px breakpoint when changing the table layout, because tables are wide on phones.
- Some listed entries are dated (e.g. "Google Bard" in the quick reference). Verify facts before editing tool descriptions, and don't invent pricing details.
