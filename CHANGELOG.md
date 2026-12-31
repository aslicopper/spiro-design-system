# Changelog

All notable changes are documented here. The format is based on [Keep a Changelog](https://keepachangelog.com/) and the project follows [SemVer](https://semver.org/).

## 0.20.0 — 2026-12-29

### Added
- **Stroke steps between the whole numbers:** `stroke/1-5`, `stroke/1-75`, `stroke/2-5` and `stroke/2-75`, in Figma and in code as `--spiro-border-1-5` and so on. The names follow `space/0-5`. 1.5 and 1.75 are the icon line weights (README → Icons); 2.5 and 2.75 have no set use yet.
- **Icons: `@aslicopper/react/icons`.** Spiro's icon set is Phosphor Icons 2.1, the same set as the new Figma library "Spiro Icons". It's a separate entry point, so apps that only use components don't load any icons. It adds `@phosphor-icons/react` as a dependency and is ES modules only, because Phosphor's CommonJS file can't be loaded by Node. Usage rules and the update routine are in the README under Icons.
- **Figma pill Toast: `Message` text property**, shared by every variant.
- **Figma Button: `Label` text property**, shared by all 30 variants, so the text can be edited from the side panel. Edited labels are kept. The sample text is now the same in every variant ("Book test ride"). React is unchanged: the label is still `children`.
- **Figma Button: icons from Spiro Icons.** `Leading icon` and `Trailing icon` now start as NavigationArrow and ArrowRight instead of a placeholder dot, and suggest common icons in the swap menu. The icon always takes the label's colour. Both are still off by default, and sizes are unchanged (14 / 16 / 18px for xs / sm / md). React already supports this with `leadingIcon` and `trailingIcon`.
- **Figma Input covers every field type.** A `Type` property switches between text, search, phone, code and masked code, built from the Consumer App's sign-in and search screens. Search is a pill with a clear button, phone puts a country code beside the number, and code is four 56px boxes for one-time codes. Masked code shows a dot in place of each digit. These four come in `lg` only.
- **Figma Input states and sizes.** New `typing` and `filled` states. `lg` is now 50px tall with 16px text on a `bg/contrast` fill, as on the sign-in screens (it was 40px with 18px text, and unused). The focus border goes from 2px `border/focus` (blue) to 1.5px `fg/default` (dark), and icon lines are 1.5px.
- **Figma Input has a message line.** `Show message` adds a line below the field, with its own text, colour (neutral, success, error) and an optional text button such as "Resend code". It turns red by itself in the error state.
- **Figma Input's `md` size is removed.** It was as short as `sm` (40px) but used the larger 16px text. Use `lg` (50px) instead. Fields already on `md` keep their look until they are swapped.
- **Figma Input's typing state** shows half-typed text and a cursor that blinks in prototypes.
- **Figma Input's `Icon` variant is replaced** by `Show prefix` and `Show suffix` switches, so a field can have both icons. No field in the app files used the old prefix or suffix variants.
- **Figma Attention card and Input: icons from Spiro Icons.** The Attention card's `Icon` starts as BatteryLow with a 1.75 line and always takes the tone's colour (red on danger). Input's `Prefix icon` and `Suffix icon` start as MagnifyingGlass and Eye, in the state's colour, with the suffix at the field's right edge.
- **Figma Attention card**, for something that needs the person's attention, with one action. It has three tones (neutral, warning, danger), `Title`, `Detail` and `Icon` properties, and the library Button (dark, xs) inside. It replaces the button version of Consumer App 2.0's local `Home/Attention card` (176 uses, no visible change); the version with a chevron stays in the app file. Icons keep their own colour, so set it on the icon for the danger tone. There is no React component yet.
- **Figma Bottom nav**, the floating bar at the bottom of an app, based on Consumer App 2.0's local `Home/Tab bar`. It has two to four tabs (`Show tab 3`, `Show tab 4`), each with its own label, icon, active icon, badge and `Active` switch. The default tabs are Home, Find us, Support and More. `Scrolled` shows icons only. Icons come from Spiro Icons (1.75 line, filled when active) and always take the tab's colour, and the badge is the library Badge. The scrolled bar is 46px tall (48px in the app file) so the labels are fully hidden. App screens still use their local version. There is no React component yet.
- **Figma Bottom strip**, the floating strip above Bottom nav, based on Consumer App 2.0's local `Home/Bottom strip item`. `Trailing` picks the ending: chevron, button, code, dismiss or stars. Title, Subtitle, Show icon, Icon and Code are properties, and the button is the library Button (dark, sm). The icon comes from Spiro Icons at the 1.75 line and always takes the accent colour. The stars version has no icon, so the title is no longer cut off, and its `Stars` setting shows a rating from 0 to 5. **Bottom strip group** holds one or more strips in a slot: one is 343 wide, two or more are 311 each. App screens still use their local version. There is no React component yet.
- **Suggested icons** in Figma for the Bottom nav tabs (16, each with its filled match), Chip (14), Dropdown and its options (14) and Bottom strip (13). Any other Spiro icon can still be chosen. Bottom strip, the Bottom nav tabs and Chip list SpiroSwap, SpiroService and SpiroCharging first.
- **Figma chat components**, based on Consumer App 2.0's support chat: Chat bubble, Chat message, Chat typing, Chat reply, Chat composer, Chat media and Chat note. Chat reply combines the app's `Chat quick reply` and `Chat option` through `Multi select`. Icons come from Spiro Icons. Chat cards, steps, issue list, topic chips, header and background stay in the app file because they are specific to support. App screens still use their local versions. There are no React components yet.
- **Figma Logo**: the Spiro word and symbol as one component. Chat message uses the symbol in its avatar.
- **Phosphor icons use our colour** in the Spiro Icons file: all 1,512 icons, in every format and weight, are linked to `fg/default` (`#18181B`). They used Phosphor's own `stone` style (`#343330`) before. Icons with a colour set by hand keep it.
- **Spiro's own icons** in the Spiro Icons file, on a separate "Spiro custom" page. They are not in the React package yet.
  - SpiroSwap, SpiroService and SpiroCharging: the place icons, solid only.
  - SpiroMapPin: the pins for those three, as `State` = default, named or focused. It uses the place icons and the `place/*` colours.
  - SpiroWallet (solid, brown), SpiroBike (idle, parked, charging, running), SpiroInfo (the 16px i button) and SpiroBattery (`Level` = 90-100, 41-89, 21-40, 1-20, 0; `Style` = bars or solid, the filled battery from Credtrack, to be tried in the app).

### Changed
- **Figma Chip is now Status chip**, a label that can't be tapped. It has six tones (neutral, accent, success, warning, danger, info) and a `Label` property, sized like the Service tag on My Tickets (18px tall). The old State, `md` size and dot icon variants are gone.
- **Figma Tabs is now Chip**, the pill people tap, for filters, time slots and quick amounts. States are default, selected (light with a dark outline, as in the Consumer App), selected dark (`bg/inverse`) and disabled, in `md` (40px) and `sm` (32px). It has optional icon and arrow. The icon sits 4px from the label and the arrow 8px, so the icon and label read as one. `Recommendation` turns on the strip below, such as "1 swap" on Add money. It replaces the solid blue pills and the 50px and 60px sizes.
- **Figma Dropdown matches Input.** Sizes are `sm` (40px, 14px text) and `lg` (50px, 16px text); `md` and the 60px size are gone. States are default, open, filled, error and disabled; `focus` is dropped because it looked the same as open. It has a real arrow, an optional icon and the same message line as Input. Open shows a menu of options (default, selected with a tick, disabled), built from the `_Option` helper.
- **Figma Badge matches the bottom nav.** The dot is 10px (was 8px) with a 2px `bg/contrast` ring. The count is a round 18px badge that widens for longer numbers, with a `Count` property. Warning counts use dark text.
- **Figma Accordion matches the Pay Later FAQ rows.** No box, a Spiro Icons arrow instead of a dot, and `Title`, `Answer`, `Show arrow` and `Show divider` properties.
- **Figma pill Toast: `Type` is now `Tone`**, with the same names as the rest of the library: Generic → neutral, Info → info, Success → success, Alert → warning, Error → danger. The variants were renamed in place, so existing toasts stay linked and keep their text. The library Toast is pills only; the Consumer App's hero status strip (`Hero/Toast`) stays in the app file.
- Version 0.19.0 → 0.20.0 for all packages. `@aslicopper/react` now depends on `@aslicopper/tokens@^0.20.0`. The tokens themselves are unchanged in this release.

### Removed
- **Figma Alert and Modal.** No screen in Consumer App 2.0 or Credtrack used them. Use the Attention card or Toast instead of Alert.
- **Figma banner Toast** (360px wide, Tone × Close, 8 variants). No screen in Consumer App 2.0 or Credtrack used it. The pill Toast is now the only Toast in the library, and the preview page shows it. The pill has no close button.

### Fixed
- **Preview page: the switch thumb and the checkbox marks show their colour.** They used a variable name that doesn't exist.
- **React Button: the destructive button keeps its red background while pressed.** The pressed style used `--spiro-color-red-700`, which doesn't exist, so the background disappeared. It now uses `--spiro-red-700`.

## 0.19.0 — 2026-12-14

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
### Changed
- Version 0.18.1 → 0.19.0 for all packages. `@aslicopper/react` now depends on `@aslicopper/tokens@^0.19.0`. The tokens themselves are unchanged in this release.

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
