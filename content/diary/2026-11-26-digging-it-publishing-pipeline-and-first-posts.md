---
title: "digging.it: First Posts, Markdown Lint & Hardened Pages CI"
slug: "digging-it-publishing-pipeline-and-first-posts"
date: 2026-11-26T02:00:00Z
draft: false
categories: ["Diary"]
tags: ["digging-it", "hugo", "papermod", "github-pages", "github-actions", "security", "workflow", "agents-md", "icm"]
summary: "Polishing and publishing the first two diary entries, adding zero-dependency Markdown linting with GitHub Actions, fixing a same-job Pages deploy race, filling out About/Projects/README, and setting up a cross-agent global AGENTS.md."
---

A focused session getting **digging.it** from an empty Hugo skeleton with two rough drafts into a live, linted, and CI-hardened site.

## Diary Format & Takeaways

I reworked both migrated `gemtop` drafts (`v0.8.3` and `v0.8.4–v0.8.5`) from dense checkpoint-style bullet logs into readable first-person diary prose with shorter titles and cleaner headings for PaperMod's Table of Contents.

Because the diary serves two purposes — offloading memory day to day and feeding entries into future Getting Things Done (GTD) weekly reviews or AI sessions to distil patterns — I settled on ending each post with a short, hand-picked **`## Takeaways`** block. Keeping takeaways selective (3–5 practical lessons rather than every low-level technical detail) keeps the signal high. After a privacy and security scrub of the files and git metadata, I flipped both entries to `draft: false` and published them.

## KISS Markdown Linting

Rather than installing Node or extra CLI linters locally, I kept the workflow minimal:

- **Locally:** VS Code's Markdown Lint extension handles instant checks in the editor.
- **In CI:** GitHub Actions runs `DavidAnson/markdownlint-cli2-action` on `development` pushes, PRs, and `main` deploys.
- **One shared config:** Both read `.markdownlint.json` at the repository root (`default: true`, with `MD013: false` so prose wraps naturally).

One minor git catch along the way: a broad `.markdown*` rule in my global gitignore silently ignored `.markdownlint.json`, requiring a one-time `git add -f` so Git tracks it going forward.

## Hardening Pages CI & Fixing a Deploy Race

To match the supply-chain hygiene from `gemtop`, I pinned all five Actions in `.github/workflows/pages.yml` to immutable 40-character commit SHAs, bumped `actions/checkout`, `actions/upload-pages-artifact`, and `actions/deploy-pages` to their latest Node 24 releases (clearing Node 20 deprecation warnings), and added `.github/dependabot.yml` with weekly grouped updates targeting `development`.

The first live deploy to `main` surfaced a real CI bug: `actions/deploy-pages@v5.0.1` failed with `No artifacts named "github-pages" were found` even though the artifact had just uploaded. Checking the action's repository confirmed a known intermittent race (`actions/deploy-pages#451`) when `upload-pages-artifact` and `deploy-pages` run back-to-back in the same job before GitHub's artifact API finishes indexing.

Splitting the workflow into three distinct jobs — **`lint` → `build` → `deploy`** — resolved the race immediately and tightened permissions so `pages: write` and `id-token: write` apply only to `deploy`. I also added a per-ref `concurrency` guard (`cancel-in-progress: false`) so back-to-back pushes to `main` never clash.

## Filling Out the Site

With the pipeline green, I tidied up the remaining site gaps:

- Added `content/about.md` so the navbar **About** link no longer 404s, and populated `content/projects/_index.md` with `diggingdotit.github.io` and `gemtop` (linked to `/tags/gemtop/` while the repo remains private).
- Expanded **Reference** to cover curated links to articles, videos, tools, and products alongside notes, and updated the homepage subheader to `"while building software with AI"`.
- Added a top-level `README.md` (included in the CI Markdown Lint globs), switched `hugo.toml` from deprecated `languageCode` to `locale = "en-gb"`, and fixed `.gitignore` (which had been ignoring itself).

## Cross-Agent Global `AGENTS.md` & ICM Pointers

To make session continuity consistent across every project — not just `gemtop` and `digging.it` — I added a local, unversioned `CHECKPOINT.md` for this repo and persisted the habit as a global rule.

Rather than locking the rule into tool-specific frontmatter or using symlinks, I followed the `AGENTS.md` open standard and Jake Van Clief's **Interpretable Context Methodology (ICM)** plain-Markdown routing pattern:

- **`~/.agents/AGENTS.md`** is the single canonical source of truth (read `CHECKPOINT.md` at startup when present, **ask first** before updating it on wrap-up, keep it concise and unversioned, never store secrets).
- **`~/.gemini/AGENTS.md`** is a one-line Layer 0 redirect (`@[Global Agent Rules](~/.agents/AGENTS.md)`) pointing *inward* to the canonical file.

Direction matters here: every coding agent auto-discovers its own global file (`~/.gemini/AGENTS.md`, `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`), not `~/.agents/AGENTS.md`. Having each tool-specific entrypoint redirect inward means only one file is ever maintained, with zero symlinks and zero vendor drift.

I also published the first **Reference** article on the site — [Interpretable Context Methodology (ICM)](/reference/interpretable-context-methodology/) — summarising the methodology and linking directly to Van Clief and McDermott's arXiv paper and Van Clief's YouTube channel as a starting point to revisit later.

## Takeaways

- **End diary entries with curated takeaways:** A short `## Takeaways` block turns build logs into high-signal input for GTD weekly reviews and future AI distillation.
- **Don't install a local CLI linter if your editor already has one:** Sharing one `.markdownlint.json` between VS Code locally and `markdownlint-cli2-action` in GitHub Actions gives exact rule parity with zero local dependencies.
- **Split GitHub Pages `build` and `deploy` into separate jobs:** Running `upload-pages-artifact` and `deploy-pages` back-to-back in one job can trigger artifact discovery races; separate jobs fix the race and isolate deploy permissions.
- **Point tool-specific agent files inward to one canonical `AGENTS.md`:** Following ICM's plain-Markdown routing pattern (no symlinks), each agent's auto-loaded global file redirects to a single `~/.agents/AGENTS.md` so only one file is ever maintained.
- **Audit your own nav links and config warnings early:** Even a minimal static site can ship a dead `/about/` route, deprecated config keys, or a self-ignoring `.gitignore` if you don't check end to end.
