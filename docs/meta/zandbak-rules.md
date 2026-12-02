---
title: How this wiki works — rules for the machine
tags: [meta, reference]
kind: reference
date: 2026-12-02
updated: 2026-12-02
---

# How this wiki works — rules for the machine

This page is the rulebook for the Rool machine when it touches the `bouwput/zandbak` repo.
**Read this before adding or changing anything.** The human (Gordon) owns the wiki; the
machine writes and pushes.

## Ownership rule

**Ask first.** Before adding a page or substantively rewriting an existing one, present the
plan (title, section, outline) and wait for Gordon's go-ahead. He decides what goes in.

## Structure

Static site built with **Zensical** (since 27-11-2026), repo `bouwput/zandbak`, published
via GitHub Pages at
<https://bouwput.github.io/zandbak/>. Pages live under `docs/`:

| Folder | Content | Never |
|---|---|---|
| `docs/guides/` | How-to instructions for rarely-done tasks | — |
| `docs/projects/` | Things being built/figured out, with dated log | — |
| `docs/products/` | Gear reviews, verdict: "would I buy it again?" | — |
| `docs/references/` | Reference material (glue types, battery voltages…) | — |
| `docs/meta/` | Pages about the wiki itself | — |
| `docs/drafts/` | Unfinished pages | Excluded from the build |

- Each section has an `index.md` — check it for that section's skeleton before writing.
- **New pages go in the correct section folder, never in the repo root.** (Lesson learned
  02-12-2026: an oven-cleaning guide first landed in the root.)
- Site config is `mkdocs.yml` at repo root; don't change it without asking.

## Page format

**Language:** pages are in English by default. Keep unobvious Dutch terms alongside the
English (first mention, e.g. *frituurpan* (deep fryer)) so the Dutch source context stays
traceable. If Gordon explicitly asks for a Dutch-language page, write it in Dutch.

Pages carry YAML frontmatter. Common fields: `title`, `tags` (the tag pages are generated
from these), `date`, and `updated` when revised.

Per-type frontmatter:

```yaml
# guide
tags: [guide, kitchen, cleaning]
difficulty: easy        # easy | medium | involved
time: 30 min

# project
tags: [project, home]
status: active          # see docs/projects/index.md

# product
tags: [product, workshop]
kind: product
verdict: buy again?     # the page must answer it

# reference
tags: [reference, motorcycle]
kind: reference
```

Suggested skeletons (**suggestions, not strict** — deviate when the content calls for it;
each section's index.md gives the house default):

- **Guide:** one-paragraph intro → `## Before you start` → `## Steps` (numbered) →
  `## Gotchas` (use `!!! warning` admonitions) → `## Done when` → `## Sources`.
- **Project:** what/why up front → dated log of decisions, newest first.
- **Product:** verdict early → findings → `## Verdict` with buy-again answer.
- **Reference:** dense, scannable; tables over prose.

## Pushing changes

- Use `~/bin/zandbak-push <local-file> <repo-path> [commit-message]`. It reads plain text
  and fetches the existing SHA itself for updates.
- **NEVER pre-encode content as base64.** The GitHub MCP `create_or_update_file` expects
  plain text in `content` and base64-encodes it itself. Pre-encoding corrupts the page
  (this happened with `adhesives.md`, fixed in commit `ed97712`, 01-12-2026).
- Only touch `docs/` content files. Don't commit `site/` output (it's gitignored anyway).
- Commits go to `main`; Actions builds and deploys automatically — no manual step.
- **After pushing, always report the link to the changed page(s) on GitHub Pages**
  (<https://bouwput.github.io/zandbak/>), not the page in the repo itself — unless the
  page lives in `drafts/`, which isn't published.
- For multi-file commits prefer the `github` MCP `push_files` tool.

## Deploy & quality

- After pushing, verify the page renders on the live site before reporting done.
- The site builds with **Zensical** (`zensical build` in CI) since 27-11-2026 — Material
  for MkDocs is no longer used. Zensical reads `mkdocs.yml` unchanged, so that file stays
  the site config (see the structure section: don't change it without asking).
- Admonitions (`!!! note` / `!!! warning`), tabs, tables and task lists all work as
  before. Search and tags are native in Zensical; no plugin entries needed for search.

## Known incidents (so they don't repeat)

- **01-12-2026:** base64-encoded content pushed literally — file was garbage until fixed.
  Use plain text, always.
- **02-12-2026:** new page created in repo root instead of `docs/guides/`. Always check
  the structure table above first.
