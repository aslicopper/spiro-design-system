# Changelog

All notable changes are documented here. The format is based on [Keep a Changelog](https://keepachangelog.com/) and the project follows [SemVer](https://semver.org/).

## Unreleased

### Breaking — Button simplified to match how it's used
A scan of every Button instance in Consumer App 2.0 and Credtrack (2,774 in total) found no `lg` buttons, no `light` buttons in Consumer App, and only 4 buttons with an icon. The Figma component set went from 108 variants to 30 (20 after the cleanup, plus 10 for the new xs size), and the React Button now matches it.

| | Before | After |
| --- | --- | --- |
| Variants | primary, secondary, ghost, destructive, dark, **light** | primary, secondary, ghost, destructive, dark |
| Sizes | sm, md, **lg** | **xs** (new), sm, md |
| Icons (Figma) | `Icon` variant: none / prefix / suffix | `Leading icon` and `Trailing icon` toggles, each with an icon swap (default `Icon / Placeholder`) |
| Figma components | 108 | 30 |

- **React:** `variant="light"` and `size="lg"` are removed from the types and CSS. Use `secondary` (or `dark` inside a Dark-mode section) instead of `light`, and `md` instead of `lg`.
- **React sizes now match Figma:** sm is 40px tall with a 14px label and md is 50px with an 18px label, up from 32px and 40px. Horizontal padding is 20px and 32px, and the gap is 8px and 12px.
- **New `xs` size (32px):** for compact inline actions, such as the "Pay" / "Swap now" button on the Home attention card in Consumer App 2.0, which was a local component (`Home/Attention action`). xs uses `vertical-trim-12`, 12px horizontal padding, a 4px gap and 14px icons. `variant="dark" size="xs"` matches the attention-card button exactly (45×32 for "Pay").
- **Labels use the vertical-trim styles:** xs uses `vertical-trim-12`, sm uses `vertical-trim-14` and md uses `vertical-trim-18`, so the label box is trimmed to cap height and baseline and sits optically centred next to icons. In Figma the vertical padding is 0 and the height is fixed at 32 / 40 / 50. In CSS the label gets `text-box: trim-both cap alphabetic`. sm buttons are about 13px narrower than before because the label went from 16px to 14px; md widths are unchanged.
- **`dark` uses theme tokens:** the fill is `bg/inverse` and the label is `fg/onInverse`, in Figma and CSS. In Light mode it looks the same as before (`#0F0E25` with a `#FBFAF7` label). In Dark mode it now flips to a cream fill.

### Fixed
- Figma `display-72` letter spacing is now −2%, matching the repo and the other display styles. It was bound to the `letterSpacing/tighter` variable, which Figma always reads as pixels, so it came out as −2px.
- Button labels had no font size: the CSS used `--spiro-font-size-sm/base/lg`, which don't exist. They now use `--spiro-font-size-14/18`.
- Button letter spacing used a variable that doesn't exist (`--spiro-letter-tight`). It now uses `--spiro-letter-spacing-tighter` (−2%).
- Button label weight is now SemiBold (600) to match the text styles. It was Medium (500).

## 0.17.0 — 2026-12-01

This release also brings `figma-import.json` back in line with the Figma library file ("Design System – Consumer Side"). Variables and text styles now match Figma exactly.

### Breaking — alpha tokens renamed to put the opacity in the name
A see-through (alpha) colour token is now named after the solid token it's based on, plus its opacity %: `fg/default-60` is `fg/default` at 60%, and `fg/onAccent-80` is `fg/onAccent` at 80%. The one exception is `border/blend-20`: no solid border token has its colour (`#71717A`), so it keeps "blend" in its name. Solid colours keep their role names (`fg/muted`, `fg/subtle`). This also ends the confusion between `fg/muted` (solid grey) and `fg/muted-blend` (60% of `fg/default`).

| 0.16.0 | 0.17.0 | Value (Light / Dark) |
| --- | --- | --- |
| `fg/muted-blend` | `fg/default-60` | `#18181B` 60% / `#FBFAF7` 60% |
| `fg/subtle-blend` | `fg/default-40` | `#18181B` 40% / `#FBFAF7` 40% |
| `bg/blend` | `bg/inverse-6` | `#0F0E25` 6% / `#FBFAF7` 6% |
| `border/blend` | `border/blend-20` | `#71717A` 20% / same |

- **CSS:** the old variable names (`--spiro-fg-muted-blend`, `--spiro-fg-subtle-blend`, `--spiro-bg-blend`, `--spiro-border-blend`) still work as deprecated aliases that point at the new variables. They will be removed in 0.18.0.
- **JS and Tailwind:** the old names are gone. Rename `colorFgMutedBlend` to `colorFgDefault60`, and do the same for the others.
- **Figma:** the variables were renamed in place, so their keys and every existing binding carry over. Files that use the library pick up the new names when they accept the library update.

### Added
- `fg/default-80`: `fg/default` at 80% (`#18181BCC` Light / `#FBFAF7CC` Dark). Secondary text that needs more contrast than `fg/default-60` (8.4–9.4:1 on cream).
- `fg/onAccent-80`, `fg/onAccent-60` and `fg/onAccent-40`: `#FBFAF7` at 80%, 60% and 40%, the same in Light and Dark. Use them for secondary text on dark or brand-coloured surfaces, where `fg/onAccent` is the primary text. They're needed because the `fg/default-*` tokens flip to dark text in Light mode, so they can't be used on dark cards. Scopes match `fg/onAccent` (text fill, shape fill, stroke).
  - `fg/onAccent-80` is for body text. It passes WCAG AA on every dark card, with the lowest at about 4.7:1 on `#2E57B4`. At 75% it would drop to about 4.1:1 and fail, so don't go lower. It's first used for the subtext on the Consumer App "For you" offer cards.
  - `fg/onAccent-60` is for large text and icons only. It's 3.2–3.4:1 on `#2E57B4` and the accent blue.
  - `fg/onAccent-40` is decorative only (dividers, inactive marks).
  - CSS `--spiro-fg-on-accent-80/60/40`, JS `colorFgOnAccent80/60/40`, Tailwind `text-fg-onAccent-80`.
- All of these are also in the Figma library "Design System – Consumer Side", in the Color collection.
- Display text styles `display-28`, `display-24`, `display-20`, `display-18`, `display-16`, so the display ramp now runs from 72 down to 16. Their line heights match the heading style of the same size.
- `heading-14` (DM Sans SemiBold 14 / 21.4px) and `button-14` (DM Sans SemiBold 14 / 15px). Both already existed in Figma.
- `vertical-trim-12`, `-14`, `-16` and `-18`: DM Sans SemiBold with line height equal to font size, trimmed to cap height and baseline (`"leadingTrim": "CAP_HEIGHT"`). Use them for single-line text beside an icon or inside a pill. In CSS this is `text-box: trim-both cap alphabetic`.
- Text style entries can now carry optional `leadingTrim` and `description` fields.
- Preview type table rows for all 11 new styles.

### Changed
- Version 0.16.0 → 0.17.0 for all packages. `@aslicopper/react` now depends on `@aslicopper/tokens@^0.17.0`.

### Fixed
- `@aslicopper/react` build: type generation failed with `Cannot find module './Button'` because the package had no `tsconfig.json`. Added one that uses bundler module resolution and React's JSX transform, so `npm run build`, and with it the publish workflow, now succeeds.

### Removed
- **Figma importer plugin** (`packages/figma-plugin`, `spiro-figma-importer.zip`). Its tokens were frozen at 0.16.0 and its source isn't in this repo, so it couldn't be rebuilt. Running it against the library file could also delete newer work. Keep Figma and the repo in step directly instead; see "Figma ↔ repo sync" in the README. GitHub Releases no longer include a `.zip` attachment. The `obsolete*` lists in `figma-import.json` stay as a history of renames.

### Notes
- There are now 39 text styles, up from 28.
- Figma has three components that aren't in this repo yet: **Top Nav**, **Wallet Chip** and a compact pill **Toast** (Generic / Info / Success / Alert / Error). See "Figma ↔ repo sync" in the README.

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
