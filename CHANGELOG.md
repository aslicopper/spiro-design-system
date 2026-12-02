# Changelog

All notable changes are documented here. The format is based on [Keep a Changelog](https://keepachangelog.com/) and the project follows [SemVer](https://semver.org/).

## 0.18.1 — 2026-12-02

### Fixed
- The Regular-weight trimmed text styles added in 0.18.0 were made by mistake as uppercase labels (`label-12-regular`, `label-14-regular`). They are now `vertical-trim-12-regular` and `vertical-trim-14-regular`: Regular versions of `vertical-trim-12` and `vertical-trim-14`, in normal case with −2% letter spacing, line height equal to font size, trimmed to cap height and baseline. In Figma the two styles were renamed in place, so anything already using them keeps the link and picks up the change with the next library update. There are still 41 text styles.

## 0.18.0 — 2026-12-02

### Breaking — deprecated CSS aliases removed
The four CSS names that 0.17.0 kept as aliases are gone, as announced. Switch to the new names before upgrading:

| Removed | Use instead |
| --- | --- |
| `--spiro-fg-muted-blend` | `--spiro-fg-default-60` |
| `--spiro-fg-subtle-blend` | `--spiro-fg-default-40` |
| `--spiro-bg-blend` | `--spiro-bg-inverse-6` |
| `--spiro-border-blend` | `--spiro-border-blend-20` |

### Changed
- Version 0.17.0 → 0.18.0 for all packages. `@aslicopper/react` now depends on `@aslicopper/tokens@^0.18.0`.
- `figma-import.json` `version` field set to `0.18` (it had been left at `0.16`).
- Root `npm run build` now builds `tokens` first, then `react`, then `preview`. Before, workspaces built alphabetically, so the preview copied in the previous `tokens.css`.

### Added
- `bg/contrast-80`, `bg/contrast-60` and `bg/contrast-40`: `bg/contrast` at 80%, 60% and 40%. That's white in Light mode (`#FFFFFFCC` / `99` / `66`) and black in Dark mode (`#000000CC` / `99` / `66`). Use them for frosted or translucent surfaces (sheets, glass chips, scrims) over imagery or colour. Scopes match `bg/contrast` (frame fill, shape fill, stroke).
  - CSS `--spiro-bg-contrast-80/60/40`, JS `colorBgContrast80/60/40`, Tailwind `bg-bg-contrast-80`.
  - Also in the Figma library, in the Color collection.
- Border tokens for each semantic colour, for outlining tinted surfaces such as alerts, banners and selected cards. Light mode uses the 200 step of each ramp and Dark mode the 800 step (700 for blue). Scopes match `border/*` (stroke only).

  | Token | Light | Dark |
  | --- | --- | --- |
  | `accent/border` | `color/blue/200` `#B7BEFE` | `color/blue/700` `#181EB8` |
  | `danger/border` | `color/red/200` `#FECACA` | `color/red/800` `#991B1B` |
  | `warning/border` | `color/amber/200` `#FDE68A` | `color/amber/800` `#92400E` |
  | `success/border` | `color/emerald/200` `#A7F3D0` | `color/emerald/800` `#065F46` |
  | `info/border` | `color/sky/200` `#BAE6FD` | `color/sky/800` `#075985` |

  CSS `--spiro-accent-border` and so on, JS `colorAccentBorder`, Tailwind `border-accent-border`.
- Effect style `shadow/md-blur`: the two `shadow/md` drop shadows plus a 12px background blur. It's a Figma effect style only, because CSS can't fold a backdrop blur into `box-shadow`. In code, use `box-shadow: var(--spiro-shadow-md); backdrop-filter: blur(12px);`.
- Text styles `label-12-regular` and `label-14-regular`: DM Sans Regular 12 and 14, with line height equal to font size, trimmed to cap height and baseline. They follow the other label styles: uppercase with 0% letter spacing.
- `place/*`: map and place colours, one family per place type. Each type has `default` (solid pin or marker) and `bg` (light tint for chips, list rows and sheet headers). There's no icon token. Use `fg/onAccent` (white) on the solid pin, except dealership, which uses `fg/onInverse` because that pin flips to cream in Dark mode. For the colour ramps, `default` follows the accent pattern (500 in Light, 400 in Dark) and `bg` follows the soft decorative tints (50 in Light, 950 in Dark). Charging is one step darker (600 / 500) so white icons stand out enough. Dealership uses the brand neutrals instead.

  | Place | `default` Light / Dark | `bg` Light / Dark |
  | --- | --- | --- |
  | `place/service` (service centre) | orange `#F97316` / `#FB923C` | `#FFF7ED` / `#431407` |
  | `place/charging` (charging point) | emerald `#059669` / `#10B981` | `#ECFDF5` / `#022C22` |
  | `place/dealership` | navy `#0F0E25` / cream `#FBFAF7` | cream `#EEEBE1` / navy `#1A1833` |
  | `place/swap` (swap station) | Spiro Blue `#3038FC` / `#5F6EFD` | `#EEF0FF` / `#080B3D` |

  CSS `--spiro-place-service-default`, JS `colorPlaceServiceDefault`, Tailwind `bg-place-service-default`.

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
