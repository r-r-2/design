# Rooms design system

## Overview

For walking through places rebuilt in 3D, mostly on a phone. The look is **first light, last look**: a cool dawn haze behind everything, warm teak ink for text, and one film-orange line that marks where to go and how far along you are. The 3D model is the colour on screen; the interface stays quiet around it.

Two kinds of screen share it:

- **Pages:** a front page listing places, and a page for each place with a big picture, the ways in, and a still of every room. One 960px column, serif names, a plain sans for everything else.
- **The 3D viewer:** a full-screen canvas with one row of controls at the top and one at the bottom. Controls are see-through "glass" pills and circles, at least 44px, so the model shows around them.

Built for plain HTML with no framework. Every class is prefixed `rm-`, every variable `--rm-`. Add `class="rm"` to `<html>` to switch on the base styles.

**Load it** (pinned to major version 1):

```html
<html lang="en" class="rm">
<link rel="stylesheet" href="https://design.rr2.dev/rooms/v1/brand.css">
```

For a single self-contained file, paste `https://design.rr2.dev/rooms/v1/brand.inline.min.css` into a `<style>` tag instead. Its font URLs are absolute, so it works anywhere.

## Colors

One warm neutral family on a cool page, and one accent.

- **Haze (`haze`, #dce3e8):** the page, and the sky behind the 3D view. Cool, so the warm rooms stand out.
- **Paper (`paper`, #f7f8f7):** sheets, page buttons and the space a picture fills while it loads.
- **Glass (`glass`):** paper at 92%, for every control that floats over the 3D view.
- **Ink (`ink`, #2e2620) and Muted (`muted`, #4a423c):** text, in two weights. Ink also fills the one dark button and the selected view; text on it is `on-ink`.
- **Line (`line`):** hairlines, outlines and the switch track. Never text.
- **Accent (`accent`, #ff6a13):** film orange. A **stroke, never a fill**: the 2px underline under "Step inside" and room names on hover, and the 3px progress line in the walkthrough. The loading lines are the one place it's used for text, and they're decoration (hidden from screen readers).

Text pairs (ink, muted and on-ink on their backgrounds) pass WCAG AA (4.5:1) in both themes. Orange is never relied on to carry text.

### Dark mode

Dark is **last look**: the same house at night, with dark teak glass and warm paper-white text. The accent stays the same orange, a touch brighter. It follows the system setting; to let visitors choose, set `<html data-theme="light">` or `data-theme="dark"` and store the choice. The tokens swap automatically; never write separate dark styles. Dark values:

<!-- pb:dark-table -->

## Typography

**Literata** (serif, 400 and 500) names things: place names, room names, the room you're standing in, sheet titles. **Atkinson Hyperlegible Next** (400 to 600) does everything else: it's built to stay readable at small sizes over busy backgrounds.

Use the type classes rather than setting sizes by hand:

<!-- pb:type-table -->

The page title scales from 34px on phones to 56px; use it once per page. Body text is 17px, the lede 18px and muted. Nothing below 14px.

## Layout

**Pages:** one centred **960px column** (`rm-wrap`) with 20px gutters, 56px of space above and 72px below. The front page lists places as rows (picture left, words right); below 720px they stack. Room stills sit in a grid that's two columns on phones.

**The viewer:** the canvas fills the screen (`rm-stage is-full`). A **top bar** holds the place's name, the room you're in (centred) and round buttons; a **bottom bar** holds the Rooms pill and the three-way view switch, or the walkthrough bar. Bars keep clear of the notch and home bar with the `edge`, `top` and `bottom` layout tokens. Everything else is a sheet.

Spacing follows **4px steps**: 4, 8, 12, 16, 20, 24, 28, 40, 48, 56, 72.

## Elevation & Depth

Flat. Depth comes from the 3D model, not the interface. Glass controls have no shadow; they read against the model because they're nearly opaque. The only shadows are the sheet's (a soft lift from the bottom) and the switch knob's.

## Shapes

**Pills for everything you tap:** buttons, pills, the view switch, time-of-day choices, the switch. **Circles** (44px) for icon buttons. **10px corners** on pictures, **22px** on sheets (only the top corners on phones).

## Components

Copy the markup exactly. Each component's rules come first, then its HTML. Live previews of all of them are at https://design.rr2.dev/rooms/.

<!-- pb:components -->

## Do's and Don'ts

- Do keep the accent a line: an underline or the progress bar. One orange thing on screen at a time.
- Do make every control at least 44px and keep bars clear of the notch and home bar.
- Do name places and rooms in the serif, and say everything else plainly in the sans.
- Do use one dark button (or dark pill) per screen, for the main way in or on.
- Do show the model in stills: eye level in daylight on the front page, from above on the place page.
- Don't fill anything with orange, or use it for words people need to read.
- Don't add shadows to controls or cards, or put cards around pictures.
- Don't add a second row of controls to the viewer. If it doesn't fit, it goes in a sheet.
- Don't use more than these two fonts, or text smaller than 14px.

## Motion

One easing for everything, `--rm-motion-ease` (a soft ease-out). `--rm-motion-fast` (.2s) for presses and switches, `--rm-motion-base` (.32s) for a sheet sliding up, `--rm-motion-slow` (.4s) for a picture growing 1% on hover.

The 3D view moves the camera in short, smooth flights (about a second): circling in from above, gliding between rooms. Nothing jumps or cuts. The loading lines rotate in CSS (`--rm-motion-quips`, 11.2s for seven lines), so they keep moving while the page is busy. With `prefers-reduced-motion: reduce`, animation is cut and the first loading line simply shows.

## Iconography

Line icons on a 24px grid, `stroke-width` 2, round caps and joins, `fill="none"` and `stroke="currentColor"` (dots and pause bars are filled). Shown at 20px in round buttons. Icon-only buttons always have an `aria-label`; the icons themselves are `aria-hidden="true"`.

## Agent Prompt Guide

When building UI with this system:

1. For a page, start from the Page skeleton. For the 3D viewer, start from `rm-stage is-full` with a canvas, then add the top bar, bottom bar and sheets with `is-fixed`.
2. Pick components from the list above and copy their markup. Change text, links and images only.
3. If something you need isn't here, compose it from existing classes and tokens and leave an HTML comment `<!-- rm: new pattern -->` so it can be reviewed and added to the system.
4. Write any extra CSS with `var(--rm-*)` tokens only, with selectors that don't start with `rm-`.
5. Check the result with `python3 check.py site <folder> --system rooms` (download from https://design.rr2.dev/check.py). Fix every error before handing it over.
