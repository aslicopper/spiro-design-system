---
name: figma-library-update-checks
description: What breaks in screens when a design system library update is accepted in an app file, and how to check for it
type: project
---

Learned on 2026-12-31, when the component clean-up was accepted in the two app files. Text and colours mostly survive an update. These did not:

- **Button height.** Button has no minimum height. A button set to fill the height of a row that hugs its content collapses to the height of its text (10px), and one fixed at a tiny height stays tiny. Give buttons a fixed height (40 for `sm`). To find them, look for fill height and for a fixed height below the size's own.
- **Labels nobody typed.** A label that was never edited shows the component's default text, so it changes when the default changes ("Pending" became "Status"). Type the label in on the screen, even when it matches the default.
- **Colours set by hand.** A background set on the instance stays while the text colour follows the new variant, which can leave dark text on dark. Use a variant instead of a hand-set fill.
- **Icons in a recoloured button.** The icon's colour is a separate `colour` layer, so a hand-set label colour doesn't reach it.
- **New parts that are on by default.** Accordion's arrow appeared beside arrows the screens already drew. Turn `Show arrow` off there.

**How to check:** save a version, record each instance's size, colours and text before accepting, and compare after. With `figma.skipInvisibleInstanceChildren = true`, the first scan of a page can miss nested instances, so run it twice and compare the totals.
