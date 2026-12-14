---
name: figma-ds-file-sync
description: "Spiro consumer DS Figma file — how Claude can write to it, Clash Grotesk (now loadable), letter-spacing gotcha, drift vs the repo"
type: project
---
Figma file "Design System - Consumer Side" (key TwQ505jga5Nz5zJAVPmD8s) holds the Spiro components and tokens; the repo's `packages/tokens/src/figma-import.json` mirrors it.

- Claude can create/edit text styles there via the Figma MCP `use_figma` for DM Sans / Kalam (Google fonts). The `vertical-trim-12/14/16/18` styles (DM Sans SemiBold, cap-height trim) were made by Claude in earlier spiro-credtrack sessions.
- 2026-12-03: Clash Grotesk is now uploaded at Figma org level and loads via the Figma MCP (all 6 weights), so display styles can be created/edited by Claude. Gotcha: binding a text style's letterSpacing to a Typography variable makes it PIXELS (that's how display-72 became −2px); for %-based tracking, leave letterSpacing unbound and set unit PERCENT. display-72 fixed to −2% on 2026-12-03.
- The Figma importer plugin was removed from the repo in 0.17.0 (user's decision, 2026-12-01): stale, no source. Sync Figma ↔ repo directly via the Figma MCP; don't suggest bringing the plugin back.
- 2026-12-01: repo reconciled to Figma (39 text styles; 388 variables checksum-identical). Sync status table lives in root README "Figma ↔ repo sync". Open items: Top Nav, Wallet Chip, compact Toast exist only in Figma.

- Naming rule chosen by user (2026-12-01, v0.17.0): alpha colour tokens are named after their solid base token + opacity% (fg/default-80/60/40, fg/onAccent-80/60/40, bg/inverse-6; only exception border/blend-20, since no solid border token is #71717A); solid colours keep role names. Old 0.16 CSS names kept as deprecated aliases in build.cjs until 0.18.0. Plugin API can't reorder variables, so new ones land at the end of the collection; user drags them in Figma. Plugin API also can't publish libraries; user publishes.
- Component audit is deferred to a separate session (user, 2026-12-01).
- 2026-12-02: v0.18.0 published (deprecated 0.16 CSS aliases removed). Added bg/contrast-80/60/40, {accent,danger,warning,success,info}/border, place/{service,charging,dealership,swap}/{default,bg} (user chose `place/` family; no icon tokens — icons use fg/onAccent, dealership fg/onInverse; charging is emerald 600/500 for white-icon contrast, service stays orange 500), shadow/md-blur (Figma-only), vertical-trim-12/14-regular (DM Sans Regular, normal case, −2%, cap trim; renamed in place 2026-12-02 from uppercase label-12/14-regular, which were a mistake — when the user asks for a "regular trimmed" style they mean a Regular-weight vertical-trim, never an uppercase label). Sync: 408 vars, 41 text styles, 10 effects.
- 2026-12-01: v0.17.0 is the FIRST successful publish of @aslicopper/tokens + react to GitHub Packages (v0.16.0 never published). Publish needed NPM_TOKEN set in CI because the root .npmrc reads ${NPM_TOKEN} (PR #3).

**Why:** avoids re-discovering the font blocker and wrongly denying past work.
**How to apply:** reconcile Figma-only styles into the repo when syncing.
