# AGENTS.md — diggingdotit.github.io

Static Hugo (`PaperMod`) site for **digging.it**, deployed to GitHub Pages.

## Commands

- **Local preview (always spin up automatically):** `hugo server -D --disableFastRender --cleanDestinationDir --port 1313`
  - Whenever adding or editing any diary, blog, or reference post, automatically start (or verify running) the local Hugo preview server and share the direct `http://localhost:1313/...` preview URL without waiting to be asked.
  - Restart cleanly after branch switches, config changes, or slug edits so browser preview (`http://localhost:1313/`) stays live and accurate.
- **Production build check:** `hugo --gc --minify`

## Tech Stack & Layout

- **Generator & theme:** Hugo Extended (`0.168.0` in CI) + `themes/PaperMod` (git submodule).
- **Content sections:** `content/diary/`, `content/reference/`, `content/blog/`, `content/projects/`, `content/about.md`.
- **Locale:** UK English (`en-gb` in `hugo.toml`).

## Content Conventions

- **Short URLs:** Keep descriptive dated filenames (e.g. `YYYY-MM-DD-topic.md`), but use concise 2–3 word `slug:` values (e.g. `gemtop-v0-8-5`, `first-posts`, `icm`).
- **Diary entries:** Draft on `development` with `draft: true`; scrub for secrets, PII, and local paths before setting `draft: false`; end with 3–5 curated `## Takeaways`.
- **Markdown lint:** Follow `.markdownlint.json` (`default: true`, `MD013: false`). No local Node/CLI linter required — CI enforces it remotely.

## Git & Publishing Flow

- **Branches:** Do all work on `development`. Both `main` and `development` are protected (no deletion, no force-push, signed commits, linear history).
- **Publish:** Commit on `development` → push `development` (runs Gitleaks, hygiene check, and Markdown lint) → fast-forward merge `development` into `main` → push `main` (`lint` → `build` → `deploy`) → switch back to `development` and restart local Hugo.
- **Shorthand (`ff` / `fwd`):** When the user replies `ff`, `fwd`, or `fast-forward`, run the full publish flow above.

## Boundaries

- **Never commit:** `CHECKPOINT.md`, `.env*`, private keys, tokens, private IPs, or absolute local home-directory paths. Both `.git/hooks/pre-commit` and CI enforce this.
- **Ask before:** Deploying breaking URL changes, modifying GitHub repo/Pages settings, or updating `CHECKPOINT.md`.
