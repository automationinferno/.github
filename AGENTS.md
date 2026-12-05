# Org Default Config (.github) — agent instructions

Special GitHub repo (`automationinferno/.github`): organization-wide defaults that GitHub applies to every org repository automatically. One concern per file — a change here propagates everywhere.

## Core rules

- Work on a branch off `main`; never commit directly to `main`.
- Treat every edit as an org-wide change. Check which repos actually consume the file before editing labels, categories, or templates.
- Keep the repo to organization defaults only. Application code, shared workflows, and actions belong in their own repos (`gha-shared-library`, app repos, etc.).
- Do not commit secrets. This repo holds only GitHub-consumed config.
- Keep durable project guidance in this `AGENTS.md`; do not add project-level custom agent definitions.

## Layout

- `.github/release-drafter.yml`: org-default `release-drafter/release-drafter` config: `name-template`/`tag-template` `v$RESOLVED_VERSION`, version resolution by labels (`breaking`/`major` → major; `feature`/`enhancement`/`minor` → minor; `fix`/`bug`/`dependencies`/`patch` → patch), release categories (Features & Enhancements, Bug Fixes, Dependency Updates, Breaking Changes), and a changelog template.
- `README.md`: describes the repo as org health/config. It claims the release-drafter default applies to "all 400+ repositories" — the org currently has far fewer; treat the count as stale and the config file as truth.

## Commands

No build or test command exists; the config is consumed by GitHub/release-drafter at runtime. Validate by:

1. Rendering the YAML and confirming the template placeholders (`$RESOLVED_VERSION`, `$CHANGES`, `$OWNER`, `$REPOSITORY`, `$PREVIOUS_TAG`) are intact.
2. Previewing a draft release on a consumer repo (for example `poc-node-app` via `gha-shared-library`'s `reusable-release-drafter`) before merging org-wide changes.
3. Confirming label names match the labels actually used in consumer repos (for example `feature`, `enhancement`, `breaking`, `dependencies`).

## Gotchas

- `reusable-release-drafter` in `gha-shared-library` references this org default config. Changing category titles or label mappings here changes every consumer's release notes.
- Because the file is a template (`template: |`), indentation is significant — validate the rendered markdown, not just the YAML parse.

## Pull requests

- Branch from `main`, push the branch, then open a PR against `main`.
- Title the PR as the eventual squash commit: Conventional Commits, imperative, ≤72 chars, for example `docs: add AGENTS.md for .github`.
- Body: `## Summary` (1–2 sentences) + `## Changes` (concrete bullets).
- Never merge without an explicit merge instruction naming the PR. Opening the PR is the end state.
