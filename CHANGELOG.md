# Changelog

All notable changes are documented here. The format is based on [Keep a Changelog](https://keepachangelog.com/) and the project follows [SemVer](https://semver.org/).

## Unreleased

Brings `figma-import.json` back in line with the Figma library file ("Design System – Consumer Side"). After this change, variables and text styles match Figma one to one.

### Added
- Display text styles `display-28`, `display-24`, `display-20`, `display-18`, `display-16`, so the display ramp now runs from 72 down to 16. Their line heights match the heading style of the same size.
- `heading-14` (DM Sans SemiBold 14 / 21.4px) and `button-14` (DM Sans SemiBold 14 / 15px). Both already existed in Figma.
- `vertical-trim-12`, `-14`, `-16` and `-18`: DM Sans SemiBold with line height equal to font size, trimmed to cap height and baseline (`"leadingTrim": "CAP_HEIGHT"`). Use them for single-line text beside an icon or inside a pill. In CSS this is `text-box: trim-both cap alphabetic`.
- Text style entries can now carry optional `leadingTrim` and `description` fields.
- Preview type table rows for all 11 new styles.

### Notes
- There are now 39 text styles, up from 28.
- Figma has three components that aren't in this repo yet: **Top Nav**, **Wallet Chip** and a compact pill **Toast** (Generic / Info / Success / Alert / Error). See "Figma ↔ repo sync" in the README.
- The Figma importer plugin `.zip` is outdated. Its tokens are baked into the build, so it doesn't include anything in this release. See `packages/figma-plugin/README.md`.

## 0.16.0 — 2026-04-25

Initial public bundle. Everything below was promoted from the in-house preview build.

### Added
- `@aslicopper/tokens` package with CSS variables, ESM/CJS constants, W3C tokens.json, and a Tailwind preset.
- `@aslicopper/react` package with the `Button` component.
- `@aslicopper/figma-plugin` distribution (.zip).
- 353 colour variables across Light / Dark modes; spacing / radius / stroke / opacity number scales; 9 elevation shadows; 28 text styles; 45 gradient paint styles; 14 components.
- Build script `packages/tokens/scripts/build.cjs` that regenerates every dist artifact from `packages/tokens/src/tokens-studio.json` (the Tokens Studio for Figma source of truth).

### Fixed
- Light-theme shadow CSS variables now declared inside `:root` (previously sat inside the dark block, leaving light mode with no shadows).
