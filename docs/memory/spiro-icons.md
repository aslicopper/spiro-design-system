---
name: spiro-icons
description: "Icon set decision (Phosphor), where Spiro Icons lives in Figma, how Figma and code stay in step, CommonJS and publishing traps"
type: project
---
Ronak chose Phosphor as Spiro's icon set (confirmed 2026-12-29, after comparing it with the Solar, Vadivam, Sticker and Pixelarticons sets on icons.d2studio.dev).

- **Figma:** separate library file "Spiro Icons" (key bLbrkvqUsgdEVen8TLJGFi), not part of "Design System - Consumer Side". It is a copy of Phosphor 2.1: 1,512 icons, each a set with Format (Outline / Stroke) × Weight (6). Published to the whole organisation on 2026-12-29.
- **Code:** `@aslicopper/react/icons` re-exports `@phosphor-icons/react`. Rules and update steps are in README → Icons.
- **Why not the others:** Solar has no wrench or motorbike and needs on-screen credit (CC BY 4.0). Vadivam has no filled icons. Phosphor had everything on the app's list except a crossed-out map pin.
- **Still custom:** swap station, dues, swap history and the crossed-out map pin are not in Phosphor. They are not in Spiro Icons or the React package yet.
- **Trap, CommonJS:** `@phosphor-icons/react` 2.1.10 ships a CommonJS file that Node can't `require()` (a `.js` file in a `"type": "module"` package). So `./icons` is ES modules only; don't add a `require` build for it.
- **Trap, publishing in Figma:** the file could not be published from the Global Design System folder ("Your plan does not support team libraries"). Moving it to the Consumer Domain folder fixed it.

**Why:** the choice was compared once with evidence; the traps each cost time.
**How to apply:** use Phosphor for new icons, and update Figma and code to the same Phosphor version together.
