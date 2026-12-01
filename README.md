# Spiro Design System

Single source of truth for the Spiro brand — colors, typography, spacing, shadows, gradients, and 14 components — distributed as npm packages, a Figma plugin, and W3C-spec JSON.

## Packages

| Package                | What                                                             |
| ---------------------- | ---------------------------------------------------------------- |
| **`@aslicopper/tokens`**    | CSS variables, JS/TS constants, W3C tokens.json, Tailwind preset |
| **`@aslicopper/react`**     | React components (`Button`, more coming) styled with the tokens  |
| **`@aslicopper/figma-plugin`** | Plugin .zip that imports the system into Figma (**outdated**, see below) |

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

## Releasing

```
git tag v0.17.0 && git push --tags
```

The `Publish` GitHub Action builds every package, pushes to GitHub Packages, and attaches the Figma plugin .zip to the GitHub Release.

## Editing tokens

The source of truth for code is `packages/tokens/src/figma-import.json`. Edit it, run `npm run build:tokens`, commit. Then make the same change in the Figma library file (see below).

## Figma ↔ repo sync

Figma library: [Design System – Consumer Side](https://www.figma.com/design/TwQ505jga5Nz5zJAVPmD8s/Design-System---Consumer-Side)

The importer plugin in `packages/figma-plugin` is outdated (its tokens are frozen at 0.16.0), so don't re-run it against the library. Keep the two in step directly instead:

- **Figma → repo:** read variables and text styles through the Figma MCP and update `figma-import.json`.
- **Repo → Figma:** write variables and styles through the Figma MCP, or add them by hand.
- **Font limit:** Clash Grotesk isn't uploaded to the Figma organisation, so automated tools can't create or edit display styles. Add those by hand until it's uploaded. DM Sans and Kalam work.

Status as of 2026-12-01:

| Area | State |
| --- | --- |
| Variables (colour, spacing, radius, stroke, opacity: 392) | Identical in Figma and repo |
| Text styles (39) | Identical in Figma and repo, except `display-72`'s letter spacing, which is −2px in Figma and −2% in the repo. Figma needs fixing. |
| Effect styles (9), gradient paint styles (45) | Same names |
| Typography variables (`fontSize/*`, `fontFamily/*` …) | In `tokens-studio.json`, not `figma-import.json` |
| Components | 14 in both, plus 3 that exist only in Figma (below) |

Components in Figma that aren't in the repo yet:

| Component | Variants | Notes |
| --- | --- | --- |
| Top Nav | Default, Zero balance, Variant3 | 375×72. Avatar, Spiro wordmark and wallet pill |
| Wallet Chip | Alert = No / Yes | White pill with wallet icon and "KES" amount. Alert adds a `danger/default` dot |
| Toast (compact) | Generic, Info, Success, Alert, Error | Dark pill with a tone icon. Separate from the 360px Toast with a close button |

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
│   └── figma-plugin/        # @aslicopper/figma-plugin
│       └── spiro-figma-importer.zip
├── .github/workflows/publish.yml
└── package.json             # npm workspaces root
```

## Contributing

1. Open a PR that changes `packages/tokens/src/figma-import.json` (or a component file).
2. CI runs `npm run build` to verify everything compiles and the W3C JSON, CSS, Tailwind preset, and types regenerate cleanly.
3. After merge, bump the relevant package version with `npm version` and push a tag — the Publish workflow does the rest.

Versioning is semver: token value change = patch, new token = minor, rename or removal = major (with a deprecation alias for one minor version before deletion).
