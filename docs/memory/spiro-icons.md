---
name: spiro-icons
description: "Icon set decision (Phosphor), where Spiro Icons lives in Figma, how Figma and code stay in step, CommonJS and publishing traps"
type: project
---
Ronak chose Phosphor as Spiro's icon set (confirmed 2026-12-29, after comparing it with the Solar, Vadivam, Sticker and Pixelarticons sets on icons.d2studio.dev).

- **Figma:** separate library file "Spiro Icons" (key bLbrkvqUsgdEVen8TLJGFi), not part of "Design System - Consumer Side". It is a copy of Phosphor 2.1: 1,512 icons, each a set with Format (Outline / Stroke) × Weight (6). Published to the whole organisation on 2026-12-29.
- **Code:** `@aslicopper/react/icons` re-exports `@phosphor-icons/react`. Rules and update steps are in README → Icons.
- **Why not the others:** Solar has no wrench or motorbike and needs on-screen credit (CC BY 4.0). Vadivam has no filled icons. Phosphor had everything on the app's list except a crossed-out map pin.
- **Line weight (Ronak, 2026-12-29):** Stroke format, 1.5 by default and 1.75 when the icon leads. Decided on trial copies of Home, Support and More. The rule is in README → Icons.
- **Colour (2026-12-31):** every Phosphor icon layer is linked to `fg/default`. Phosphor's colour was a remote style, `stone`, that can't be edited from our file, so each layer is linked directly. New icons added from Phosphor arrive with `stone` and need the same.
- **Trap, swapping in Figma:** when an old icon is swapped for a Stroke one, its stroke and fill overrides land on Phosphor's invisible bounding box and draw a square. Clear strokes and fills on layers that have none in the Phosphor component. Some old icons are plain frames, not instances, so a search for instances misses them.
- **Trap, icon colour in components:** a swapped icon doesn't take its colour from the component; some lines stay dark. Button solves it with a `mask` frame holding the icon and a `colour` rectangle with the label's fill. Set the mask on the frame, not on the icon, because a swap clears it. Use the same setup for other icon slots. Attention card and Input use it too. Two catches: read the colour before changing the default icon, because swapping one variant's icon changes the property's default for all of them; and a line weight set on the default icon only carries over to as many lines as that icon has, so check icons with more lines after a swap.
- **All 12 styles stay** in Spiro Icons (Ronak, 2026-12-29); only Stroke / Regular is linked to `stroke/1-5`.
- **Still custom:** swap, service and swap station icons, map pins, the wallet and the Spiro logo stay as Spiro's own (Ronak, 2026-12-29). Added to Spiro Icons on 2026-12-31, on their own page "Spiro custom" so a Phosphor update never touches them. Ronak's order: the core place icons first (SpiroSwap, SpiroService, SpiroCharging, always solid, never outline), then their pins (SpiroMapPin, built from those icons), then SpiroWallet, SpiroBike, SpiroInfo and SpiroBattery. The sources in the app file are `Map/Pin`, `Hero/Bike state` and `Hero/Battery`; a first set drawn from other icons in the file was rejected as looking wrong. The `Spiro` prefix avoids a clash with Phosphor's own names. The logo is a component in the design system library, not an icon. None are in the React package yet. SpiroWallet keeps its own colours, so a component that recolours its icon (mask + colour) turns it flat.
- **Trap, CommonJS:** `@phosphor-icons/react` 2.1.10 ships a CommonJS file that Node can't `require()` (a `.js` file in a `"type": "module"` package). So `./icons` is ES modules only; don't add a `require` build for it.
- **Trap, publishing in Figma:** the file could not be published from the Global Design System folder ("Your plan does not support team libraries"). Moving it to the Consumer Domain folder fixed it.

**Why:** the choice was compared once with evidence; the traps each cost time.
**How to apply:** use Phosphor for new icons, and update Figma and code to the same Phosphor version together.
