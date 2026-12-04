# Grok Bridge

CLI and agent skills for task handoffs between Grok Bot and Codex, Claude Code, Cursor, Antigravity, and Muse Code. Experimental alpha. Node.js 22 or newer, ES modules, no runtime dependencies, no build step.

## Layout

- `bin/grok-bridge.js`: CLI entrypoint. `src/`: one adapter per destination plus `process.js` (subprocess limits) and `local.js`.
- `skills/grok-bridge/`: canonical shared skill. `plugins/grok-bridge/`: Codex, Claude Code, and Cursor plugin. `integrations/`: Antigravity and Muse Code skills.
- `.claude-plugin/`, `.cursor-plugin/`, `.agents/plugins/`: marketplace manifests.
- `docs/`: setup guides, [architecture](docs/architecture.md), [acceptance record](docs/acceptance.md), and the GitHub Pages site (`index.html`, `site.css`, `site.js`). `.github/workflows/pages.yml` copies a fixed file list, so add new site files there.

## Commands

```sh
npm run check
npm test
npm pack --dry-run
```

## Constraints

- Follow [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).
- No `prepare`, `prepack`, or install-time scripts; no runtime dependencies. `test/package.test.js` enforces both.
- Keep the version in `package.json`, every plugin and marketplace manifest, and the pinned install commands in the README, docs, skills, and `docs/index.html` aligned. `test/site.test.js` asserts the exact install command.
- State only what was tested. Keep offline tests separate from live provider evidence, and report a block as a block.
- Never commit credentials, Bot account IDs, or private transcripts.
- The npm registry package is not published. Do not document `npm install grok-bridge` until it is.

## Task records

Each task keeps notes in `.agents/tasks/<date>-<short-id>/AGENTS.md`. These are not shipped in the package.

- [2026-12-04 discoverability](.agents/tasks/2026-12-04-discoverability/AGENTS.md)
