---
title: "digging.it: Leak Guards, AGENTS.md, PaperMod Polish & First Blog Post"
slug: "hardening-and-blog"
date: 2026-12-05T02:20:00Z
draft: false
categories: ["Diary"]
tags: ["digging-it", "hugo", "papermod", "security", "gitleaks", "agents-md", "workflow"]
summary: "Shortening site URLs, adding local pre-commit and CI Gitleaks guards, tightening branch rulesets, creating a repo-root AGENTS.md, upgrading PaperMod, expanding Reference, and publishing the first Blog post."
---

A long, productive session hardening **digging.it**, tightening how the site is structured and previewed, and shipping both new Reference entries and the site's first full Blog post.

## Shorter URLs & Publishing the Backlog

I started by polishing and publishing the November 26 diary entry ([first-posts](/diary/first-posts/)), bumping its timestamp slightly so it sorted cleanly after the [ICM](/reference/icm/) reference entry it linked to.

With only four posts live, it was the right moment to lock in a cleaner URL pattern before links spread. I kept descriptive dated filenames on disk (great for browsing `content/`) while shortening every `slug:` to 2–3 words (`/diary/gemtop-v0-8-3/`, `/diary/gemtop-v0-8-5/`, `/diary/first-posts/`, `/reference/icm/`) as a clean break without redirect aliases.

## Repo Hardening & Two-Layer Leak Prevention

Next, I audited the repository's GitHub settings via `gh api`. Secret Scanning, Push Protection, Dependabot (`0` open PRs), and CodeQL were already active with zero alerts, but the branch ruleset had a subtle snag: it targeted `["~DEFAULT_BRANCH", "~ALL"]`, which protected `development` as intended but would also block deleting temporary or Dependabot PR branches after merge. I narrowed the ruleset (`main & development protection`) to `~DEFAULT_BRANCH` and `refs/heads/development`, added `required_linear_history` and `required_signatures`, and enabled `delete_branch_on_merge`.

For a **public** blog repo, GitHub Actions alone cannot stop a leak — once a local path, `CHECKPOINT.md`, or generic secret hits `origin/development`, it is already public even if CI fails. To close that gap, I added two lightweight layers:

- **Local `.git/hooks/pre-commit`:** Zero-dependency POSIX shell hook running on staged text blobs (safely skipping binaries and submodules like `themes/PaperMod`) that blocks `CHECKPOINT.md`, `.env*`, key/cert files, common API key prefixes, private RFC1918 IPs, and local home-directory paths before a commit is ever created.
- **CI Gitleaks & hygiene check:** Added SHA-pinned `gitleaks/gitleaks-action@v3.0.0` (Node 24) and a tracked-file `git ls-files` / `git grep` guard into `.github/workflows/pages.yml`'s `lint` job so both `development` pushes and `main` deploys are gated.

## Repo-Root `AGENTS.md` & Browser Preview Flow

With leak checks in place locally and in CI, I separated durable project rules from ephemeral session state by adding a lean 31-line `AGENTS.md` at the repo root (alongside global `~/.agents/AGENTS.md` and unversioned `CHECKPOINT.md`) and adding `AGENTS.md` to CI's Markdown lint globs.

It captures two habits that immediately reduced friction in this session:

- Keeping `hugo server -D --disableFastRender --cleanDestinationDir --port 1313` running and restarting it cleanly after branch switches or slug changes so browser preview (`http://localhost:1313/`) stays live and never serves stale Fast Render routes.
- Using `ff` / `fwd` as shorthand for the full publish pipeline (`development` → CI green → fast-forward `main` → switch back to `development` → restart Hugo).

## PaperMod Upgrade, Unified Feed & `Blog` Rename

Auditing the site turned up three quiet rough edges: empty zero-byte `_index.md` files (leaving `/diary/` and `/reference/` with no section headings or page titles), an unset `mainSections` key (meaning PaperMod would silently flip the homepage if `reference` ever outgrew `diary`), and two Hugo `0.158+` deprecation warnings from an older `themes/PaperMod` pin.

I updated `themes/PaperMod` to `11811969` (clearing all build warnings), populated `_index.md` frontmatter for all sections, renamed `Articles` → `Blog` before publishing anything there, set `mainSections = ["diary", "blog", "reference"]` explicitly, and added a subtle `Date · Category · Reading time` badge via a minimal `layouts/_partials/post_meta.html` + `assets/css/extended/custom.css` override.

I briefly tried rendering full Reference post bodies inline on the front page while keeping Diary entries compact, but as soon as three new Reference posts landed it became obvious the homepage was far easier to scan with compact summary cards everywhere — letting me delete the custom `layouts/list.html` override entirely and rely on PaperMod's native template.

## Expanding Reference & First Blog Post

Finally, I added three new Reference entries — [Aider](/reference/aider/) (documenting its LiteLLM neutrality and full support across Anthropic, OpenAI, Google, and DeepSeek), [OpenCode](/reference/opencode/), and a deliberately brief bookmark for [LM Studio](/reference/lm-studio/) noting the fast-moving Bionic desktop agent — and standardised all four Reference titles into concise, jargon-free headers.

I also drafted, fact-checked, and published the first Blog post: [From AI IDEs to No Editor: Choosing an AI Coding Workflow](/blog/ai-coding-workflows/). Along the way, a quick check caught that the initial VS Code draft had been saved inside `public/blog/` instead of `content/blog/` (rescued before `--cleanDestinationDir` could wipe it), and verifying claims before publishing ensured accurate multi-model comparisons across Google Antigravity (`agy`), Claude Code, and Codex CLI alongside primary links for the "No Editor" / Post-IDE discussion.

## Takeaways

- **On a public repo, stop leaks *before* `git push`:** CI scanners are great safety nets, but a fast local `.git/hooks/pre-commit` paired with GitHub Push Protection is what prevents secrets, `CHECKPOINT.md`, or local paths from ever hitting public history.
- **Don't target `~ALL` in a branch deletion ruleset if you use PR branches:** Explicitly naming `~DEFAULT_BRANCH` and `refs/heads/development` keeps both permanent branches locked down without breaking automatic cleanup of Dependabot branches.
- **Set `mainSections` explicitly in Hugo:** Relying on PaperMod's automatic largest-section heuristic works until another section grows larger and silently hijacks your homepage feed.
- **Keep theme overrides minimal and verify fast:** Deleting an experiment (`layouts/list.html`) once real content showed compact cards worked better kept the site both cleaner to read and easier to upgrade alongside `themes/PaperMod`.
- **Verify quotes, links, and future timestamps before shipping:** Checking rendered output caught a future-dated post Hugo silently skipped, broken placeholder links in an AI-assisted draft, and unverified quotes — saving the live site from avoidable errors.
