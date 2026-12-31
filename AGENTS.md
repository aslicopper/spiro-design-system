# Spiro Design System: agent instructions

This repo is the single source of truth for Spiro's tokens (colour, type, spacing, radius,
shadows, gradients) and its React components. It is published to GitHub Packages as
`@aslicopper/tokens` and `@aslicopper/react`. It is mirrored in the Figma library file
"Design System – Consumer Side". The rider app (`spiro-consumer-app`), Credtrack
(`spiro-credtrack`) and the website (`spiro-web-kit`) all build on it.

Read `README.md` first (packages, install, and the Figma ↔ repo sync rules). Then read
`CHANGELOG.md`, which explains why each token and component looks the way it does.

## How work is done here

- **Tokens are generated.** Edit `packages/tokens/src/figma-import.json` (and
  `tokens-studio.json` for typography variables). Then run `node scripts/build.cjs` in
  `packages/tokens` and commit `dist/` with the source change. Never hand-edit `dist/`.
- **Figma and the repo move together.** When a variable or text style changes on one
  side, change the other in the same piece of work (README → Figma ↔ repo sync).
- **One change per branch and PR** into `main`. Commit messages follow Conventional
  Commits (`feat(tokens):`, `fix(button):`, `chore(release):`), with `!` for breaking
  changes.
- **Every change gets a CHANGELOG entry.** Keep a Changelog format, under
  `## Unreleased` until a release. Releases follow SemVer, and a breaking change bumps the
  minor version while the major version is 0.
- **Checks before a PR:** `tsc --noEmit -p packages/react`, the tokens build, and
  `python3 packages/preview/scripts/build.py`. Every `var(--spiro-*)` a component uses must
  exist in `packages/tokens/dist/tokens.css`.
- Push and open PRs only when Ronak asks. Publishing to GitHub Packages runs from CI
  (`.github/workflows/publish.yml`), not by hand.

## Project memory

Lasting knowledge from past work on this repo (decisions, rules from Ronak, gotchas,
where things live) is in `docs/memory/`, one note per topic. This file and those notes
are read by every agent: Claude Code (through `CLAUDE.md`), Codex, Cursor and others.

- **Before a task**, skim the index below and open the notes that touch it. Notes are
  dated; if one conflicts with the code or with something you can check, trust the
  check and fix the note.
- **When you learn something lasting** (a decision, a rule from Ronak, a trap that cost
  time), add or update a note in `docs/memory/` and its line here, in the same commit as
  the work. One topic per file, `kebab-case.md`, with `name`, `description` and `type`
  (`project`, `feedback` or `reference`) at the top. Absolute dates, no secrets.
- Don't keep project knowledge only in a tool's private memory: other tools and other
  machines can't see it.

### Index

- [Figma DS file sync](docs/memory/figma-ds-file-sync.md) — Figma file key, Clash now loadable + letterSpacing px gotcha, vertical-trim origin, stale plugin, repo drift
- [Spiro Icons](docs/memory/spiro-icons.md) — Phosphor is the icon set, Figma file key, custom icons still missing, CommonJS and publishing traps
- [Figma library update checks](docs/memory/figma-library-update-checks.md) — what breaks in screens when a library update is accepted: button heights, default labels, hand-set colours; how to compare
