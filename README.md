# Spiro Design System

Single source of truth for the Spiro brand — colors, typography, spacing, shadows, gradients, and 14 components — distributed as npm packages and W3C-spec JSON, and mirrored in the Figma library file.

## Packages

| Package                | What                                                             |
| ---------------------- | ---------------------------------------------------------------- |
| **`@aslicopper/tokens`**    | CSS variables, JS/TS constants, W3C tokens.json, Tailwind preset |
| **`@aslicopper/react`**     | React components (`Button`, more coming) styled with the tokens  |

Code packages are generated from `figma-import.json`. The Figma library file is kept in step with it directly (see [Figma ↔ repo sync](#figma--repo-sync)).

## Install

Spiro uses **GitHub Packages** as the private npm registry. Each consumer repo needs a one-time setup:

```bash
# .npmrc — at the root of any repo that consumes @aslicopper packages
@aslicopper:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=${NPM_TOKEN}
```

Then `NPM_TOKEN` is a GitHub PAT with `read:packages` scope, set in each developer's shell or in CI as a secret.

```bash
npm install @aslicopper/tokens
npm install @aslicopper/react
```

See per-package READMEs for usage.

## Quick start (vanilla web)

```html
<link rel="stylesheet" href="https://unpkg.com/@aslicopper/tokens/dist/tokens.css" />
<button class="spiro-btn spiro-btn--primary spiro-btn--md">Swap battery</button>
```

(Replace `unpkg.com` with the GitHub Packages URL once published privately, or copy `tokens.css` into your repo for offline use.)

## Quick start (Tailwind)

```js
// tailwind.config.js
module.exports = {
  presets: [require('@aslicopper/tokens/tailwind')],
  content: ['./src/**/*.{ts,tsx,jsx,html}'],
};
```

```jsx
<button className="bg-accent-default text-fg-on-accent rounded-pill px-5 py-2 shadow-md">
  Swap battery
</button>
```

## Quick start (React)

```tsx
import '@aslicopper/tokens/css';      // tokens
import '@aslicopper/tokens/fonts';    // self-hosted Clash Grotesk + DM Sans + Kalam
import '@aslicopper/react/styles.css'; // component styles
import { Button } from '@aslicopper/react';

export const App = () => <Button variant="primary">Swap battery</Button>;
```

## Icons

Spiro uses [Phosphor Icons](https://phosphoricons.com) 2.1 (MIT) in Figma and in code.

- **Figma:** the [Spiro Icons](https://www.figma.com/design/bLbrkvqUsgdEVen8TLJGFi) library, a separate file from the component library.
- **Code:** `@aslicopper/react/icons`. The name is the Figma name plus `Icon`, so `Wrench` is `WrenchIcon`.

```tsx
import { Button } from '@aslicopper/react';
import { WrenchIcon, HouseIcon } from '@aslicopper/react/icons';

<Button leadingIcon={<WrenchIcon />}>Book service</Button>  // Button sets the size
<HouseIcon size={24} weight="fill" />                       // active tab
```

| Setting | Use |
| --- | --- |
| Format (Figma only) | Always **Outline**. It recolours with one fill and scales cleanly |
| Weight | **Regular** by default. **Fill** for active tabs, and for map and service icons |
| Colour | Icons take the text colour. Set `color` with a `--spiro-*` token |

In Next.js, use the icons in client components (`'use client'`).

**Keeping icons up to date.** Neither side updates itself. Check for a new Phosphor version every six months, or when an icon is missing, and update both sides in the same piece of work:

1. **Figma:** add new or changed icons to the existing Spiro Icons file, then publish. Never replace the file with a fresh copy: screens are linked to this one.
2. **Code:** raise `@phosphor-icons/react` in `packages/react/package.json`, and release as usual.
3. Note the Phosphor version in the changelog and above.

Don't edit Phosphor's own icons. Icons that Phosphor doesn't have, such as swap station, go on a separate "Spiro custom" page in the Figma file and in `packages/react`. None have been added yet.

## Releasing

```
git tag v0.20.0 && git push --tags
```

The `Publish` GitHub Action builds every package, pushes to GitHub Packages, and creates a GitHub Release with generated notes.

## Editing tokens

The source of truth for code is `packages/tokens/src/figma-import.json`. Edit it, run `npm run build:tokens`, commit. Then make the same change in the Figma library file (see below).

## Figma ↔ repo sync

Figma library: [Design System – Consumer Side](https://www.figma.com/design/TwQ505jga5Nz5zJAVPmD8s/Design-System---Consumer-Side)

There's no import plugin; it was removed in 0.17.0. Keep the two in step directly instead:

- **Figma → repo:** read variables and text styles through the Figma MCP and update `figma-import.json`.
- **Repo → Figma:** write variables and styles through the Figma MCP, or add them by hand.
- **Fonts:** Clash Grotesk, DM Sans and Kalam are all available to the Figma organisation, so the Figma MCP can create and edit every text style, display styles included.

Status as of 2026-12-02:

| Area | State |
| --- | --- |
| Variables (colour, spacing, radius, stroke, opacity: 408) | Identical in Figma and repo |
| Text styles (41) | Identical in Figma and repo. |
| Effect styles (10), gradient paint styles (45) | Same names |
| Typography variables (`fontSize/*`, `fontFamily/*` …) | In `tokens-studio.json`, not `figma-import.json` |
| Components | 14 in both, plus 3 that exist only in Figma (below). Toast is pills only; the status strip under the Consumer App hero (`Hero/Toast`) stays in the app file |

Components in Figma that aren't in the repo yet:

| Component | Variants | Notes |
| --- | --- | --- |
| Top Nav | Default, Zero balance, Variant3 | 375×72. Avatar, Spiro wordmark and wallet pill |
| Wallet Chip | Alert = No / Yes | White pill with wallet icon and "KES" amount. Alert adds a `danger/default` dot |
| Attention card | Tone = neutral / warning / danger | 64 tall, 300 wide in a rail or full width when alone. Title, Detail and Icon properties, with a dark xs Button whose Label is editable from the card |

## Repository layout

```
spiro-design-system/
├── packages/
│   ├── tokens/              # @aslicopper/tokens
│   │   ├── src/figma-import.json   ← single source of truth
│   │   ├── scripts/build.js
│   │   └── dist/            # generated: tokens.css/.js/.cjs/.json/.d.ts + tailwind preset
│   ├── react/               # @aslicopper/react
│   │   └── src/Button/
│   └── preview/             # @aslicopper/preview (private visual preview site)
│       └── scripts/build.py
├── .github/workflows/publish.yml
└── package.json             # npm workspaces root
```

## Contributing

1. Open a PR that changes `packages/tokens/src/figma-import.json` (or a component file).
2. CI runs `npm run build` to verify everything compiles and the W3C JSON, CSS, Tailwind preset, and types regenerate cleanly.
3. After merge, bump the relevant package version with `npm version` and push a tag — the Publish workflow does the rest.

Versioning is semver: token value change = patch, new token = minor, rename or removal = major (with a deprecation alias for one minor version before deletion).
