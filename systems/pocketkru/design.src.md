# PocketKru design system

## Overview

For a round timer you glance at from the floor, mid-workout, on a phone propped against the wall. The look is **flat poster cards in a navy frame**: the screen is navy, and on it sits one big card in a single flat colour that says which phase you're in. Numbers are huge, words are few, and a stick-figure **kru** (coach) stands on the main button, moving with you.

Two kinds of screen share it:

- **The app:** one 480px phone column with one card that fills it. Workout screens (warm up, work, rest, cool down, paused, done) keep everything in the same place so only the colour, the content and the kru's pose change. Reading screens (start, history, a workout's detail) use the paper card and scroll.
- **Public pages:** the landing page and demo, up to 1280px wide: a cream top bar on the frame, an orange poster, phase tiles, a grey question form, and a quiet footer.

Built for plain HTML with no framework. Every class is prefixed `pk-`, every variable `--pk-`. Add `class="pk"` to `<html>` to switch on the base styles.

**Load it** (pinned to major version 1):

```html
<html lang="en" class="pk">
<link rel="stylesheet" href="https://design.rr2.dev/pocketkru/v1/brand.css">
```

For a single self-contained file, paste `https://design.rr2.dev/pocketkru/v1/brand.inline.min.css` into a `<style>` tag instead. Its font URLs are absolute, so it works anywhere.

pocketkru.rr2.dev still uses its own CSS; this system writes its look down so new screens match it.

## Colors

A navy frame, navy ink, and one flat colour per phase.

- **Ink (`ink`, #13233a):** navy. The frame around every card, all text and lines on cards, the main button, filled dots and bars.
- **On ink (`on-ink`, #fff8ec) and Soft (`soft`, #a9b8cc):** cream for text on navy (the main button, the top bar, footer links), and a quieter blue-grey for footer text.
- **Paper (`paper`, #f3efe8) and Panel (`panel`, #fffdf9):** the reading card, and the rounded panels and form fields on it.
- **Muted (`muted`, #6b665e):** dates, details and legends on paper and panels.
- **Line (`line`) and Rule (`rule`):** soft navy for empty tracks, outlines and dividers on phase cards; warm hairlines between rows in a panel. Never text.
- **The phases:** `warm` amber for warm up, `work` orange for work rounds, `rest` blue, `cool` lilac for cool down, `pause` grey, `done` green. Orange is also the brand colour: the icon and the landing poster.
- **Danger (`danger`, #a3261e):** ending or deleting a workout, form errors, required marks.
- **Spot (`spot`) and Spark (`spark`):** white for the current round's dot; yellow only for the kru's sparkles on done.

Navy passes WCAG AA (4.5:1) on every phase colour, paper and panel; rest blue is the closest at 4.8:1. Muted is darker than the app's grey (#9a958d, 2.6:1) so it passes too.

### One look

PocketKru has no dark mode: the navy frame is the dark part, and the cards stay bright so they read from across a room. Light and dark carry the same values:

<!-- pb:dark-table -->

## Typography

**Jost** (400 to 700, one variable file) for everything. Numbers use tabular figures, and the timer puts each digit in its own box so nothing shifts as it counts.

Use the type classes rather than setting sizes by hand:

<!-- pb:type-table -->

The timer is 156px on phones (128px on short ones) and grows with the screen on tablets; the countdown before a section is 220px. The phase word is uppercase with wide spacing. Everything else is sentence case. Nothing below 14px.

## Layout

**The app:** one centred **480px column** (`pk-wrap`) with a 10px frame, clear of the notch and home bar (`top` and `bottom` layout tokens). One `pk-card` fills it.

**Every workout screen, top to bottom:** session bar ("8:22 of 29:30"), phase word and round count, round dots, the timer, the phase's progress, what to do now, "Next: …", the main button with the kru standing on it, then Back, Pause and Skip. Keep this order on every phase so the timer never moves.

**Tablets and desktops:** the whole screen is the card, with bigger padding and a timer sized to the screen.

**Public pages:** `pk-wrap is-wide`, up to 1280px: top bar, poster, phase tiles (two across on phones, four on wide screens), footer.

Spacing steps: 4, 6, 8, 10, 12, 16, 18, 22, 28, 36, 44.

## Elevation & Depth

Flat. No shadows, no gradients, no borders on cards. Depth comes from the navy frame showing between cards. The one effect is the **pulse**: a cream ring inside the card's edge for a moment as a round ends.

## Shapes

**6px corners** on cards, buttons, chips and fields; **18px** on panels; circles for dots. Never pills for buttons. Every tap target is at least **44px** tall; the main button is 68px.

## Motion

Presses are instant: a button moves down 1px while held. Only the kru moves, on short loops timed by the `motion` tokens: a 2.4s sway while warming up, a 1s jab or 1.4s push-up while working, 5s breathing arms at rest, a 0.8s foot tap while paused, a 1.2s walk to cool down, and a hop with twinkling sparkles when done. Two-frame poses switch frames with `step-end`, like a flip book.

With `prefers-reduced-motion: reduce`, every animation stops and each pose holds still on its first frame.

## Components

Copy the markup exactly. Each component's rules come first, then its HTML. Live previews of all of them are at https://design.rr2.dev/pocketkru/.

<!-- pb:components -->

## Do's and Don'ts

- Do give each phase its own card colour, and keep text and lines navy on every card.
- Do keep the timer in the same place on every workout screen, and make it the biggest thing there.
- Do use one main button per card, labelled with the next thing to do, and put the kru on it.
- Do write short, plain, active copy in sentence case: "Round done", "Skip to cool down".
- Do show pause time as not counted, and never lose a workout: save to the phone first.
- Don't add arrows, icons or decoration that carries no meaning. Success is green; paused is grey.
- Don't put text in a phase colour, mix two phase colours on one card, or add shadows and gradients.
- Don't use pills, or more than one font, or text smaller than 14px.
- Don't mention any one sport or martial art in public copy: PocketKru is for working out at home or on the go.

## Iconography

The kru and the exercise icons share one line style: `stroke="currentColor"` through CSS, round caps and joins, 3.6 wide for the kru on a 60 by 70 grid, 2.6 wide for icons on a 40 by 40 grid. Icons are row, push, squat, box and walk, shown at 32 to 40px beside a move. Control arrows and the pause glyph are 20px. Every icon and figure is `aria-hidden="true"`; buttons say what they do in words.

## Agent Prompt Guide

When building UI with this system:

1. Start from the Page skeleton: `pk-wrap` with one `pk-card`. For a workout screen, copy the Workout screen and change only the card's phase class, the content, the button label and the kru's pose.
2. Pick components from the list above and copy their markup. Change text and numbers only.
3. If something you need isn't here, compose it from existing classes and tokens and leave an HTML comment `<!-- pk: new pattern -->` so it can be reviewed and added to the system.
4. Write any extra CSS with `var(--pk-*)` tokens only, with selectors that don't start with `pk-`.
5. Check the result with `python3 check.py site <folder> --system pocketkru` (download from https://design.rr2.dev/check.py). Fix every error before handing it over.
