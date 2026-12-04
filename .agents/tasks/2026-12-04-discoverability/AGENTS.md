# Improve repository discoverability

Date: 2026-12-04. Branch: `docs/improve-discoverability`.

## Objective

Make the repository easier to find and easier to understand on first visit, without overstating what the alpha does.

## Scope and decisions

- Repository files only. No release, tag, npm publish, or directory submission.
- GitHub description and topic updates were attempted through the API and refused by the session's proxy. Suggested values are recorded in `docs/launch.md` for the maintainer.
- `package.json` `files` narrowed from `.agents` to `.agents/plugins` so task records are not shipped.
- Version pins left at `0.1.0-alpha.2`; no release was cut.
- Graphify was not set up: it is not installed in the hosted session and the task was documentation and metadata only.

## Files

`README.md`, `package.json`, `CHANGELOG.md`, `docs/llms.txt`, `docs/launch.md`, `.github/workflows/pages.yml`, `.github/ISSUE_TEMPLATE/*`, `AGENTS.md`, `CLAUDE.md`.

## Verification

`npm run check`, `npm test` (106 passing), and `npm pack --dry-run` on 2026-12-04. The Pages workflow change and issue forms are unverified until merged to `main`.

## Next action

Maintainer: review and merge the branch, then work through the open items in `docs/launch.md`.
