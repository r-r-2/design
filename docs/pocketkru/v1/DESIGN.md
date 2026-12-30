---
version: alpha
name: "PocketKru"
description: "A navy frame around flat poster cards, one colour per workout phase, huge numbers and a stick-figure kru. Used by pocketkru.rr2.dev."
colors:
  primary: "#f07030"
  secondary: "#4a93d0"
  tertiary: "#f6a623"
  neutral: "#f3efe8"
  on-surface: "#13233a"
  error: "#a3261e"
  ink: "#13233a"
  on-ink: "#fff8ec"
  soft: "#a9b8cc"
  paper: "#f3efe8"
  panel: "#fffdf9"
  muted: "#6b665e"
  line: "rgba(19, 35, 58, 0.18)"
  rule: "#ece6da"
  warm: "#f6a623"
  work: "#f07030"
  rest: "#4a93d0"
  cool: "#bbaae0"
  pause: "#c9cfd6"
  done: "#8bd16a"
  danger: "#a3261e"
  spot: "#ffffff"
  spark: "#ffd23f"
typography:
  display-timer:
    fontFamily: "Jost"
    fontSize: 156px
    fontWeight: 500
    lineHeight: 0.92
    letterSpacing: -0.03em
  display-number:
    fontFamily: "Jost"
    fontSize: 96px
    fontWeight: 500
    lineHeight: 0.92
    letterSpacing: -0.03em
  headline-display:
    fontFamily: "Jost"
    fontSize: 52px
    fontWeight: 600
    lineHeight: 0.98
    letterSpacing: -0.02em
  headline-md:
    fontFamily: "Jost"
    fontSize: 34px
    fontWeight: 600
    lineHeight: 1.05
  title:
    fontFamily: "Jost"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 1.2
  label-phase:
    fontFamily: "Jost"
    fontSize: 22px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0.12em
  body-lg:
    fontFamily: "Jost"
    fontSize: 20px
    fontWeight: 400
    lineHeight: 1.35
  body-md:
    fontFamily: "Jost"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.4
  body-sm:
    fontFamily: "Jost"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.4
  label-sm:
    fontFamily: "Jost"
    fontSize: 14px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0.12em
  button:
    fontFamily: "Jost"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 1.2
rounded:
  sm: 3px
  md: 6px
  lg: 18px
  full: 9999px
spacing:
  xs: 4px
  xs-plus: 6px
  sm: 8px
  sm-plus: 10px
  md-minus: 12px
  md: 16px
  md-plus: 18px
  lg: 22px
  lg-plus: 28px
  xl: 36px
  xxl: 44px
  column: 480px
  wide: 1280px
  gutter: 10px
  tap: 44px
  button: 68px
components:
  page:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-ink}"
    typography: "{typography.body-md}"
  card-reading:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    padding: "22px"
  card-warm-up:
    backgroundColor: "{colors.warm}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
  card-work:
    backgroundColor: "{colors.work}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
  card-rest:
    backgroundColor: "{colors.rest}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
  card-cool-down:
    backgroundColor: "{colors.cool}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
  card-paused:
    backgroundColor: "{colors.pause}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
  card-done:
    backgroundColor: "{colors.done}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
  timer:
    textColor: "{colors.ink}"
    typography: "{typography.display-timer}"
  big-number:
    textColor: "{colors.ink}"
    typography: "{typography.display-number}"
  phase-word:
    textColor: "{colors.ink}"
    typography: "{typography.label-phase}"
  button:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.on-ink}"
    typography: "{typography.button}"
    rounded: "{rounded.md}"
    height: "68px"
  control:
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    height: "56px"
  chip-selected:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.panel}"
    rounded: "{rounded.md}"
    height: "44px"
  panel:
    backgroundColor: "{colors.panel}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
    padding: "16px"
  panel-detail:
    textColor: "{colors.muted}"
    typography: "{typography.body-sm}"
  row-divider:
    backgroundColor: "{colors.rule}"
    height: "1px"
  danger-action:
    backgroundColor: "{colors.danger}"
    textColor: "{colors.spot}"
    rounded: "{rounded.md}"
  current-round:
    backgroundColor: "{colors.spot}"
    rounded: "{rounded.full}"
    width: "14px"
  footer:
    textColor: "{colors.soft}"
    typography: "{typography.body-sm}"
  kru-sparkle:
    backgroundColor: "{colors.spark}"
  eyebrow:
    textColor: "{colors.ink}"
    typography: "{typography.label-sm}"
  headline:
    textColor: "{colors.ink}"
    typography: "{typography.headline-display}"
  section-title:
    textColor: "{colors.ink}"
    typography: "{typography.headline-md}"
  plan-name:
    textColor: "{colors.ink}"
    typography: "{typography.title}"
  lede:
    textColor: "{colors.ink}"
    typography: "{typography.body-lg}"
  history-card:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    padding: "18px"
  progress-track:
    backgroundColor: "{colors.line}"
    rounded: "{rounded.full}"
    height: "10px"
---

<!-- Generated by scripts/build.py from systems/pocketkru/design.src.md, tokens.json and components/. Edit those, not this file. Version 1.0.0. -->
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

| Token | Light | Dark |
|---|---|---|
| `ink` | `#13233a` | `#13233a` |
| `on-ink` | `#fff8ec` | `#fff8ec` |
| `soft` | `#a9b8cc` | `#a9b8cc` |
| `paper` | `#f3efe8` | `#f3efe8` |
| `panel` | `#fffdf9` | `#fffdf9` |
| `muted` | `#6b665e` | `#6b665e` |
| `line` | `rgba(19, 35, 58, 0.18)` | `rgba(19, 35, 58, 0.18)` |
| `rule` | `#ece6da` | `#ece6da` |
| `warm` | `#f6a623` | `#f6a623` |
| `work` | `#f07030` | `#f07030` |
| `rest` | `#4a93d0` | `#4a93d0` |
| `cool` | `#bbaae0` | `#bbaae0` |
| `pause` | `#c9cfd6` | `#c9cfd6` |
| `done` | `#8bd16a` | `#8bd16a` |
| `danger` | `#a3261e` | `#a3261e` |
| `spot` | `#ffffff` | `#ffffff` |
| `spark` | `#ffd23f` | `#ffd23f` |

## Typography

**Jost** (400 to 700, one variable file) for everything. Numbers use tabular figures, and the timer puts each digit in its own box so nothing shifts as it counts.

Use the type classes rather than setting sizes by hand:

| Style | Class | Font | Size / weight / line height |
|---|---|---|---|
| `display-timer` | `.pk-timer` | Jost | 156px / 500 / 0.92 |
| `display-number` | `.pk-big` | Jost | 96px / 500 / 0.92 |
| `headline-display` | `.pk-h1` | Jost | 52px / 600 / 0.98 |
| `headline-md` | `.pk-h2` | Jost | 34px / 600 / 1.05 |
| `title` | `.pk-title` | Jost | 22px / 600 / 1.2 |
| `label-phase` | `.pk-word` | Jost | 22px / 700 / 1.2 |
| `body-lg` | `.pk-lede` | Jost | 20px / 400 / 1.35 |
| `body-md` | `.pk-body` | Jost | 17px / 400 / 1.4 |
| `body-sm` | `.pk-small` | Jost | 15px / 400 / 1.4 |
| `label-sm` | `.pk-eyebrow` | Jost | 14px / 700 / 1.2 |
| `button` | `.pk-btn` | Jost | 26px / 600 / 1.2 |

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

### Text

#### Type

One font, Jost. Huge even-width numbers, an uppercase phase word, and short plain lines.

- The timer is the biggest thing on a workout screen and sits in the same place on every screen.
- The phase word is uppercase and spaced out (WARM UP, WORK, REST, COOL DOWN, PAUSED, DONE). Everything else is sentence case.
- Copy is plain, active and short: "Round done", "Skip this rest", "Save workout".
- pk-h1 is for public pages only, once per page.

```html
<div class="pk-card is-scroll">
  <p class="pk-eyebrow">Tell me what you think</p>
  <h1 class="pk-h1">A coach in your pocket.</h1>
  <h2 class="pk-h2">Would you use it?</h2>
  <p class="pk-title">Bodyweight circuit</p>
  <p class="pk-lede">A round timer for home workouts, with a stick-figure kru that counts every round with you.</p>
  <p class="pk-body">Pause time is not counted.</p>
  <p class="pk-small pk-muted">Last time: 31 minutes, felt good.</p>
</div>
```

### Layout

#### Page

The page skeleton: the navy frame, a 480px phone column, and one card that fills it.

- Put class="pk" on <html> and load the pinned brand.css. The page itself is the navy frame.
- An app screen is one pk-card inside pk-wrap. It fills the column; workout screens never scroll.
- Reading screens (start, history, a workout's detail) add is-scroll to the card, so the page scrolls as a whole.
- Public pages use pk-wrap is-wide (1280px) with the top bar, then cards, then the footer.

```html
<!doctype html>
<html lang="en" class="pk">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
  <meta name="theme-color" content="#13233a">
  <title>Timer · PocketKru</title>
  <link rel="stylesheet" href="https://design.rr2.dev/pocketkru/v1/brand.css">
</head>
<body>
  <main class="pk-wrap">
    <section class="pk-card is-work">
      <!-- the screen -->
    </section>
  </main>
</body>
</html>
```

#### Phase card

One flat card per phase. Its colour says where you are in the workout before you read anything.

- Warm up is-warm (amber), work is-work (orange), rest is-rest (blue), cool down is-cool (lilac), paused is-pause (grey), done is-done (green). Reading screens use the plain paper card.
- Text and lines on every card are navy. Never put text in the phase colour, and never mix two phase colours on one card.
- No gradients, borders or decoration that carries no meaning. Success is green; paused is grey.
- Add is-pulse for a moment as a round ends.

```html
<div class="pk-phases">
  <div class="pk-tile is-warm"><span class="pk-word">Warm up</span><span class="pk-tile-num">5:00</span><span class="pk-small">Loosen up</span><span class="pk-tile-fig"><svg class="pk-fig" width="60" height="70" viewBox="0 0 60 70" aria-hidden="true"><circle cx="30" cy="13" r="6"/><path d="M30 19 L30 46 L23 68 M30 46 L37 68 M30 28 L21 36 L27 41"/><g class="pk-m-sway"><path d="M31 28 L50 9"/></g></svg></span></div>
  <div class="pk-tile is-work"><span class="pk-word">Work</span><span class="pk-tile-num">3:00</span><span class="pk-small">Round 2 of 5</span><span class="pk-tile-fig"><svg class="pk-fig" width="60" height="70" viewBox="0 0 60 70" aria-hidden="true"><circle cx="24" cy="13" r="6"/><path d="M24 19 L24 42 L14 68 M24 42 L34 55 L36 68 M24 26 L16 33 L18 25"/><g class="pk-m-jab-on"><path d="M25 27 L55 22"/><circle class="is-solid" cx="55" cy="22" r="3"/><path d="M60 15 l5 -2 M61 22 h7 M60 29 l5 2"/></g><g class="pk-m-jab-off"><path d="M25 27 L37 32 L43 25"/></g></svg></span></div>
  <div class="pk-tile is-rest"><span class="pk-word">Rest</span><span class="pk-tile-num">1:00</span><span class="pk-small">Breathe</span><span class="pk-tile-fig"><svg class="pk-fig" width="60" height="70" viewBox="0 0 60 70" aria-hidden="true"><g class="pk-m-lift"><circle cx="30" cy="13" r="6"/><path d="M30 19 L30 45"/><g class="pk-m-arm-l"><path d="M30 25 L18 37"/></g><g class="pk-m-arm-r"><path d="M30 25 L42 37"/></g></g><path d="M30 45 L24 68 M30 45 L36 68"/><g class="pk-m-breath"><path d="M40 9 q4 -2 8 0 M42 3 q4 -2 8 0"/></g></svg></span></div>
  <div class="pk-tile is-cool"><span class="pk-word">Cool down</span><span class="pk-tile-num">4:00</span><span class="pk-small">Walk it off</span><span class="pk-tile-fig"><svg class="pk-fig" width="60" height="70" viewBox="0 0 60 70" aria-hidden="true"><circle cx="30" cy="12" r="6"/><g class="pk-m-walk-on"><path d="M30 18 L29 44 L21 68 M29 44 L38 66 M30 24 L22 36 M30 24 L39 34"/></g><g class="pk-m-walk-off"><path d="M30 18 L29 44 L37 68 M29 44 L22 66 M30 24 L38 36 M30 24 L21 34"/></g></svg></span></div>
  <div class="pk-tile is-pause"><span class="pk-word">Paused</span><span class="pk-tile-num">1:42</span><span class="pk-small">Tap resume</span><span class="pk-tile-fig"><svg class="pk-fig" width="60" height="70" viewBox="0 0 60 70" aria-hidden="true"><circle cx="30" cy="12" r="6"/><path d="M30 18 L30 44 L25 67 M30 44 L35 66 M30 25 L21 33 L27 40 M30 25 L39 33 L33 40"/><g class="pk-m-tap"><path d="M35 66 L41 66"/></g><circle class="pk-m-dot is-solid" cx="22" cy="0" r="1.8"/><circle class="pk-m-dot is-2 is-solid" cx="28" cy="-2" r="1.8"/><circle class="pk-m-dot is-3 is-solid" cx="34" cy="-4" r="1.8"/></svg></span></div>
  <div class="pk-tile is-done"><span class="pk-word">Done</span><span class="pk-tile-num">29</span><span class="pk-small">minutes</span><span class="pk-tile-fig"><svg class="pk-fig" width="60" height="70" viewBox="0 0 60 70" aria-hidden="true"><g class="pk-m-hop"><circle cx="30" cy="16" r="6"/><path d="M30 22 L30 46 L20 68 M30 46 L40 68 M28 29 L10 12 M32 29 L50 12"/></g><path class="pk-m-spark" style="transform-origin:6px 22px" d="M6 17 Q6 22 11 22 Q6 22 6 27 Q6 22 1 22 Q6 22 6 17 Z"/><path class="pk-m-spark is-2" style="transform-origin:54px 6px" d="M54 0 Q54 6 60 6 Q54 6 54 12 Q54 6 48 6 Q54 6 54 0 Z"/><path class="pk-m-spark is-3" style="transform-origin:52px 38px" d="M52 34 Q52 38 56 38 Q52 38 52 42 Q52 38 48 38 Q52 38 52 34 Z"/></svg></span></div>
</div>
```

#### Workout screen

Every workout screen, top to bottom: session bar, phase word and round count, round dots, timer, phase progress, what to do, "Next", the main button with the kru on it, and the controls.

- Keep this order on every phase, so the timer never moves. Only the card colour, the content and the kru's pose change.
- The main button's label is the next thing to do: "Round done" in work, "I am ready" in rest, "Pause" in warm up and cool down.
- The kru stands on the main button (pk-on-btn), on the right, and is aria-hidden.
- On tablets the card fills the whole screen and the numbers grow with it.

```html
<main class="pk-wrap" style="min-height:720px">
  <section class="pk-card is-work">
    <div class="pk-session"><div class="pk-session-segs"><div class="pk-session-seg" style="flex:5"><i style="width:100%"></i></div><div class="pk-session-seg" style="flex:15"><i style="width:40%"></i></div><div class="pk-session-seg" style="flex:2"><i style="width:0%"></i></div><div class="pk-session-seg" style="flex:5"><i style="width:0%"></i></div></div><span class="pk-session-label">8:22 of 29:30</span></div>
    <div class="pk-head"><span class="pk-word">Work</span><span class="pk-head-right">2 of 5</span></div>
    <div class="pk-dots" role="img" aria-label="Round 2 of 5"><i class="is-done"></i><i class="is-current"></i><i></i><i></i><i></i></div>
    <div class="pk-timer" role="timer" aria-label="Time left"><span>2</span><span class="is-colon">:</span><span>1</span><span>4</span></div>
    <div class="pk-progress"><i style="width:25%"></i></div>
    <div class="pk-exercises">
      <div class="pk-exercise"><svg class="pk-icon" width="36" height="36" viewBox="0 0 40 40" aria-hidden="true"><circle cx="33" cy="17" r="3.4"/><path d="M29 20 L4 30 M27 21 L27 32 M2 32 L38 32"/></svg><span class="pk-exercise-n">10</span><span class="pk-exercise-t">push-ups</span></div>
      <div class="pk-exercise"><svg class="pk-icon" width="36" height="36" viewBox="0 0 40 40" aria-hidden="true"><circle cx="18" cy="6" r="3.4"/><path d="M18 10 L16 22 L27 24 L25 36 M18 13 L32 14"/></svg><span class="pk-exercise-n">15</span><span class="pk-exercise-t">squats</span></div>
    </div>
    <div class="pk-foot">
      <div class="pk-meta">Next: rest, 1:00</div>
      <div class="pk-btn-wrap"><span class="pk-on-btn"><svg class="pk-fig" width="86" height="100" viewBox="0 0 60 70" aria-hidden="true"><g class="pk-m-push-on"><circle cx="51" cy="45" r="6"/><path d="M6 67 L42 50 L46 48 M41 51 L41 67"/></g><g class="pk-m-push-off"><circle cx="51" cy="52" r="6"/><path d="M6 67 L42 57 L46 55 M41 58 L35 52 L41 67"/></g></svg></span><button class="pk-btn" type="button">Round done</button></div>
      <div class="pk-controls">
    <button class="pk-ctl" type="button" aria-label="Back to previous round"><svg width="20" height="20" viewBox="0 0 20 20" aria-hidden="true"><path d="M12 4 6 10l6 6" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round"/></svg>Back</button>
    <button class="pk-ctl is-pause" type="button"><svg width="20" height="20" viewBox="0 0 22 22" aria-hidden="true"><rect x="4" y="3" width="5" height="16" rx="1.5" fill="currentColor"/><rect x="13" y="3" width="5" height="16" rx="1.5" fill="currentColor"/></svg>Pause</button>
    <button class="pk-ctl" type="button" aria-label="Skip this round">Skip<svg width="20" height="20" viewBox="0 0 20 20" aria-hidden="true"><path d="M8 4l6 6-6 6" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round"/></svg></button>
  </div>
    </div>
  </section>
</main>
```

### Actions

#### Buttons

One solid navy button per card for the next thing to do; links on public pages look the same at a smaller size.

- One pk-btn per card, full width, at the bottom. Its label is a short verb: "Start workout", "Round done", "Save workout".
- On public pages use pk-cta for links: solid for the main one, is-ghost for the second. is-light goes on the navy frame (Log in).
- Use <a> to go somewhere and <button type="button"> to do something.
- 6px corners, never pills. Every tap target is at least 44px tall.

```html
<div class="pk-card is-done" style="min-height:320px">
  <div class="pk-foot">
    <button class="pk-btn" type="button">Save workout</button>
  </div>
</div>
<div class="pk-poster" style="min-height:0;margin-top:10px">
  <div class="pk-ctas"><a class="pk-cta" href="#">Try the demo</a><button class="pk-cta is-ghost" type="button">I'd use this</button></div>
</div>
```

#### Controls

Back, Pause and Skip: three equal outline buttons under the main button. Pause sits in the middle, lightly filled.

- Always these three, in this order, on work and rest cards. Warm up and cool down get one wide skip (is-one).
- Icon and word together; the arrows point the way they move. Give Back and Skip an aria-label that says what they skip.
- is-danger is only for the final yes in a confirm ("Delete").

```html
<div class="pk-card is-rest" style="min-height:0">
  <div class="pk-controls">
    <button class="pk-ctl" type="button" aria-label="Back to previous round"><svg width="20" height="20" viewBox="0 0 20 20" aria-hidden="true"><path d="M12 4 6 10l6 6" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round"/></svg>Back</button>
    <button class="pk-ctl is-pause" type="button"><svg width="20" height="20" viewBox="0 0 22 22" aria-hidden="true"><rect x="4" y="3" width="5" height="16" rx="1.5" fill="currentColor"/><rect x="13" y="3" width="5" height="16" rx="1.5" fill="currentColor"/></svg>Pause</button>
    <button class="pk-ctl" type="button" aria-label="Skip this round">Skip<svg width="20" height="20" viewBox="0 0 20 20" aria-hidden="true"><path d="M8 4l6 6-6 6" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round"/></svg></button>
  </div>
  <div class="pk-controls is-one"><button class="pk-ctl" type="button">Skip to cool down<svg width="20" height="20" viewBox="0 0 20 20" aria-hidden="true"><path d="M8 4l6 6-6 6" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round"/></svg></button></div>
</div>
```

#### Pause options

On the paused card: a short question, then ways out as a plain list of rows. Ending the workout is last and red.

- Offer only what makes sense now: restart this round, skip this round or rest, skip to a later section, end and log it.
- The end option is is-danger and always last. It logs the workout; nothing is ever lost.
- Rows are at least 50px tall, with a line above each.

```html
<div class="pk-card is-pause" style="min-height:0">
  <div class="pk-head"><span class="pk-word"><svg width="14" height="18" viewBox="0 0 14 18" aria-hidden="true"><rect width="5" height="18" fill="currentColor"/><rect x="9" width="5" height="18" fill="currentColor"/></svg>Paused</span><span class="pk-head-right">2 of 5</span></div>
  <div class="pk-options">
    <div class="pk-options-label">Too tired? Skip ahead.</div>
    <button class="pk-option" type="button">Restart this round</button>
    <button class="pk-option" type="button">Skip this round</button>
    <button class="pk-option" type="button">Skip to cool down</button>
    <button class="pk-option is-danger" type="button">End workout and log it</button>
  </div>
</div>
```

### Content

#### Exercises

What to do this round: an icon, the count and the move, big enough to read from the floor.

- One row per move: icon, number, name in lower case. Leave the number empty for timed moves.
- For a section with a cue instead of reps, use pk-cue: icon, the section in bold, the cue under it.
- Icons are line drawings in the kru's style: row, push, squat, box, walk.

```html
<div class="pk-card is-work" style="min-height:0">
  <div class="pk-exercises">
    <div class="pk-exercise"><svg class="pk-icon" width="36" height="36" viewBox="0 0 40 40" aria-hidden="true"><circle cx="33" cy="17" r="3.4"/><path d="M29 20 L4 30 M27 21 L27 32 M2 32 L38 32"/></svg><span class="pk-exercise-n">10</span><span class="pk-exercise-t">push-ups</span></div>
    <div class="pk-exercise"><svg class="pk-icon" width="36" height="36" viewBox="0 0 40 40" aria-hidden="true"><circle cx="18" cy="6" r="3.4"/><path d="M18 10 L16 22 L27 24 L25 36 M18 13 L32 14"/></svg><span class="pk-exercise-n">15</span><span class="pk-exercise-t">squats</span></div>
    <div class="pk-exercise"><svg class="pk-icon" width="36" height="36" viewBox="0 0 40 40" aria-hidden="true"><circle cx="11" cy="10" r="3.4"/><path d="M14 13 L29 19 L27 36 M29 19 L33 36 M19 15 L19 25"/><rect x="15" y="25" width="8" height="7" rx="1.5"/></svg><span class="pk-exercise-n">10</span><span class="pk-exercise-t">rows</span></div>
  </div>
  <div class="pk-cue"><svg class="pk-icon" width="40" height="40" viewBox="0 0 40 40" aria-hidden="true"><circle cx="15" cy="8" r="3.4"/><path d="M16 12 L18 26 L11 37 M18 26 L26 37 M17 16 L32 14 M17 16 L23 22"/><circle class="is-solid" cx="34" cy="14" r="2.6"/></svg><span><b>Shadow work</b><span class="pk-cue-sub">Light on your feet</span></span></div>
</div>
```

#### Start screen panels

The paper card before a workout: the date, the plan as coloured rows, the month's days, and the last session.

- Each plan row has a bar in its phase colour (pk-plan-bar is-warm, is-work, is-rest, is-cool), an icon, the name and one detail line.
- The month: one dot per day, filled navy on days trained, past days grey. Give it role="img" and an aria-label.
- Panels sit on the paper card with 18px corners. A panel that opens something is a <button class="pk-panel">.

```html
<div class="pk-card is-scroll">
  <p class="pk-h2">Wed <span class="pk-muted">30 Dec</span></p>
  <div class="pk-panel">
    <div class="pk-plan-row"><i class="pk-plan-bar is-warm"></i><svg class="pk-icon" width="32" height="32" viewBox="0 0 40 40" aria-hidden="true"><circle cx="20" cy="6" r="3.4"/><path d="M20 10 L19 24 L13 37 M19 24 L26 36 M20 14 L13 21 M20 14 L27 20"/></svg><span><span class="pk-plan-name">Warm up</span><span class="pk-plan-detail">5 min</span></span></div>
    <div class="pk-plan-row"><i class="pk-plan-bar is-work"></i><svg class="pk-icon" width="32" height="32" viewBox="0 0 40 40" aria-hidden="true"><circle cx="33" cy="17" r="3.4"/><path d="M29 20 L4 30 M27 21 L27 32 M2 32 L38 32"/></svg><span><span class="pk-plan-name">Circuit</span><span class="pk-plan-detail">5 rounds of 3 min, 1 min rest</span></span></div>
    <div class="pk-plan-row"><i class="pk-plan-bar is-cool"></i><svg class="pk-icon" width="32" height="32" viewBox="0 0 40 40" aria-hidden="true"><circle cx="20" cy="6" r="3.4"/><path d="M20 10 L19 24 L13 37 M19 24 L26 36 M20 14 L13 21 M20 14 L27 20"/></svg><span><span class="pk-plan-name">Cool down</span><span class="pk-plan-detail">4 min</span></span></div>
  </div>
  <button class="pk-panel" type="button" aria-label="December: 6 workouts. Open history">
    <span class="pk-title">December</span>
    <span class="pk-month" role="img" aria-label="Days trained this month"><i class="is-past"></i><i class="is-trained"></i><i class="is-past"></i><i class="is-past"></i><i class="is-trained"></i><i class="is-past"></i><i class="is-past"></i><i class="is-past"></i><i class="is-trained"></i><i class="is-past"></i><i class="is-past"></i><i class="is-past"></i><i class="is-trained"></i><i class="is-past"></i><i class="is-past"></i><i class="is-past"></i><i class="is-past"></i><i class="is-past"></i><i class="is-past"></i><i class="is-trained"></i><i class="is-past"></i><i class="is-past"></i><i class="is-past"></i><i class="is-past"></i><i class="is-past"></i><i class="is-past"></i><i class="is-trained"></i><i class="is-past"></i><i class="is-past"></i><i></i><i></i></span>
  </button>
  <div class="pk-foot"><button class="pk-btn" type="button">Start workout</button></div>
</div>
```

#### History

A month of workouts: totals on top, then one row per workout with its rounds as dots and how it felt.

- Totals are three numbers with a short label under each. Rows are newest first; tapping one opens its detail.
- Round dots show the result: is-full, is-most, is-half, or an empty ring for skipped. Explain them once in pk-legend.
- The feel tag is outlined, never filled. Times are local; the date is the row's title.

```html
<div class="pk-card is-scroll">
  <button class="pk-back" type="button"><svg viewBox="0 0 20 20" aria-hidden="true"><path d="M12 4 6 10l6 6" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="round" stroke-linejoin="round"/></svg>History</button>
  <div class="pk-panel pk-stats"><div><b>6</b><span>workouts</span></div><div><b>3 h 4 m</b><span>active</span></div><div><b>27</b><span>rounds</span></div></div>
  <div class="pk-panel pk-hist">
    <button class="pk-hist-row" type="button"><span class="pk-hist-top"><b>Sun 27 Dec</b><span>7:02 to 7:33 am</span></span>
      <span class="pk-hist-bot"><span class="pk-rdots"><i class="is-full"></i><i class="is-full"></i><i class="is-most"></i><i class="is-half"></i><i></i></span><span class="pk-feel">Good</span></span></button>
    <button class="pk-hist-row" type="button"><span class="pk-hist-top"><b>Sun 20 Dec</b><span>6:48 to 7:20 am</span></span>
      <span class="pk-hist-bot"><span class="pk-rdots"><i class="is-full"></i><i class="is-full"></i><i class="is-full"></i><i class="is-full"></i><i class="is-full"></i></span><span class="pk-feel">Hard</span></span></button>
  </div>
  <p class="pk-legend"><span><span class="pk-rdots"><i class="is-full"></i></span>Full</span><span><span class="pk-rdots"><i class="is-most"></i></span>Most</span><span><span class="pk-rdots"><i class="is-half"></i></span>Half</span><span><span class="pk-rdots"><i></i></span>Skipped</span></p>
</div>
```

#### Done screen

The green card at the end: the minutes trained, big, then each section's rounds and how it felt, then Save.

- Minutes are active time only; pause time is never counted.
- Round results can be changed here by tapping a dot. The kru cheers on the Save button.
- Saving goes to the phone first and syncs after; the button never waits on the network.

```html
<div class="pk-card is-done" style="min-height:560px">
  <div class="pk-head"><span class="pk-word">Done</span><span class="pk-head-right">7:02 to 7:33</span></div>
  <div class="pk-minutes"><b class="pk-big">29</b><span>minutes</span></div>
  <span class="pk-rdots is-big" role="img" aria-label="Circuit: 3 full, 1 most, 1 half"><i class="is-full"></i><i class="is-full"></i><i class="is-full"></i><i class="is-most"></i><i class="is-half"></i></span>
  <div class="pk-chips"><button class="pk-chip" type="button" aria-pressed="false">Easy</button><button class="pk-chip" type="button" aria-pressed="true">Good</button><button class="pk-chip" type="button" aria-pressed="false">Hard</button></div>
  <div class="pk-foot"><div class="pk-btn-wrap"><span class="pk-on-btn"><svg class="pk-fig" width="86" height="100" viewBox="0 0 60 70" aria-hidden="true"><g class="pk-m-hop"><circle cx="30" cy="16" r="6"/><path d="M30 22 L30 46 L20 68 M30 46 L40 68 M28 29 L10 12 M32 29 L50 12"/></g><path class="pk-m-spark" style="transform-origin:6px 22px" d="M6 17 Q6 22 11 22 Q6 22 6 27 Q6 22 1 22 Q6 22 6 17 Z"/><path class="pk-m-spark is-2" style="transform-origin:54px 6px" d="M54 0 Q54 6 60 6 Q54 6 54 12 Q54 6 48 6 Q54 6 54 0 Z"/><path class="pk-m-spark is-3" style="transform-origin:52px 38px" d="M52 34 Q52 38 56 38 Q52 38 52 42 Q52 38 48 38 Q52 38 52 34 Z"/></svg></span><button class="pk-btn" type="button">Save workout</button></div></div>
</div>
```

#### Landing poster

The landing page opens on one big orange poster: a kicker, the headline, a short pitch, two links and the kru.

- One poster per page, in work orange. The headline is pk-h1; the pitch is pk-lede, under 40 characters a line.
- Say it runs in the browser and what the kru does. Keep public copy about working out at home or on the go.
- The kru sits bottom right, in a pose that matches the pitch.

```html
<section class="pk-poster" aria-labelledby="pk-ex-title">
  <p class="pk-eyebrow">Kru means coach in Thai</p>
  <h1 class="pk-h1" id="pk-ex-title">A coach in your pocket.</h1>
  <p class="pk-lede">A round timer for home workouts. Big numbers you can read from the floor, one colour per phase, and a stick-figure kru that counts every round with you.</p>
  <div class="pk-poster-foot">
    <div class="pk-ctas"><a class="pk-cta" href="#">Try the demo</a><button class="pk-cta is-ghost" type="button">I'd use this</button></div>
    <span class="pk-tile-fig"><svg class="pk-fig" width="111" height="130" viewBox="0 0 60 70" aria-hidden="true"><g class="pk-m-push-on"><circle cx="51" cy="45" r="6"/><path d="M6 67 L42 50 L46 48 M41 51 L41 67"/></g><g class="pk-m-push-off"><circle cx="51" cy="52" r="6"/><path d="M6 67 L42 57 L46 55 M41 58 L35 52 L41 67"/></g></svg></span>
  </div>
</section>
```

### Forms

#### Chips

Pick one of a few short answers. The picked chip fills navy.

- Buttons with aria-pressed, one group per question. Labels are one or two words: "Easy", "Good", "Hard".
- On a read-only screen use <span class="pk-chip is-on"> for the answer and hide the group from screen readers, with the answer in the group's aria-label.

```html
<div class="pk-card is-done" style="min-height:0">
  <p class="pk-title">How did it feel?</p>
  <div class="pk-chips">
    <button class="pk-chip" type="button" aria-pressed="false">Easy</button>
    <button class="pk-chip" type="button" aria-pressed="true">Good</button>
    <button class="pk-chip" type="button" aria-pressed="false">Hard</button>
  </div>
</div>
```

#### Question form

The landing page's short form on a grey card: chip questions, one text field, and a big send button.

- Each question is a <fieldset> with its <legend class="pk-label">. Required marks are a red star, with "(required)" for screen readers.
- Fields are light panels with a soft navy edge that turns solid on focus. Placeholders are examples, never instructions.
- Errors are one short red line above the button, saying what to fix.
- Say plainly what happens with the answers, and keep a hidden honeypot field for spam.

```html
<div class="pk-card is-pause is-scroll">
  <form class="pk-form" onsubmit="return false">
    <div class="pk-form-top"><span class="pk-eyebrow">Tell me what you think</span><button class="pk-close" type="button" aria-label="Close">×</button></div>
    <h2 class="pk-h2">Would you pay for it?</h2>
    <fieldset class="pk-field">
      <legend class="pk-label"><span>Would you use it? <span class="pk-req" aria-hidden="true">*</span><span class="pk-sr"> (required)</span></span></legend>
      <div class="pk-chips"><button class="pk-chip" type="button" aria-pressed="true">Yes</button><button class="pk-chip" type="button" aria-pressed="false">Maybe</button><button class="pk-chip" type="button" aria-pressed="false">Just looking</button></div>
    </fieldset>
    <div class="pk-field">
      <label class="pk-label" for="pk-ex-note">Anything else? <span class="pk-hint">Optional</span></label>
      <textarea class="pk-input" id="pk-ex-note" placeholder="A feature you'd want"></textarea>
    </div>
    <p class="pk-error">Pick an answer for "Would you use it?"</p>
    <button class="pk-btn" type="submit">Send</button>
  </form>
</div>
```

### Navigation

#### Top bar and footer

On public pages: the icon and name on the left, Log in on the right, straight on the navy frame; a quiet footer at the end.

- The brand is the app icon (36px) and "PocketKru" in bold. Log in is a pk-cta is-light.
- The footer is one line of soft text with cream links: the licence, the code, the privacy note.

```html
<div class="pk-wrap is-wide" style="min-height:0">
  <header class="pk-top"><a class="pk-brand" href="#"><img src="https://design.rr2.dev/pocketkru/v1/assets/icon.svg" width="36" height="36" alt="">PocketKru</a><a class="pk-cta is-light" href="#">Log in</a></header>
  <footer class="pk-footer"><p>Open source, MIT.</p><p><a href="#">Code</a> · <a href="#">Privacy</a></p></footer>
</div>
```

### Data

#### Session bar and round dots

Where you are in the whole workout, and in this section. Navy fills on soft navy tracks.

- The session bar has one segment per section, sized by its length (flex), filled as time passes, with "8:22 of 29:30" under it.
- Round dots: done rounds filled navy, the current one white with a navy ring, the rest empty rings. Give the row role="img" and an aria-label like "Round 2 of 5".
- One round only: leave the dots row empty (aria-hidden) so the timer doesn't move.

```html
<div class="pk-card is-warm" style="min-height:0">
  <div class="pk-session"><div class="pk-session-segs"><div class="pk-session-seg" style="flex:5"><i style="width:100%"></i></div><div class="pk-session-seg" style="flex:15"><i style="width:40%"></i></div><div class="pk-session-seg" style="flex:2"><i style="width:0%"></i></div><div class="pk-session-seg" style="flex:5"><i style="width:0%"></i></div></div><span class="pk-session-label">8:22 of 29:30</span></div>
  <div class="pk-dots" role="img" aria-label="Round 2 of 5"><i class="is-done"></i><i class="is-current"></i><i></i><i></i><i></i></div>
</div>
```

#### Timer

The big clock, one span per digit so the numbers never shift, with the phase's progress under it.

- Count down, as minutes:seconds. Each digit in its own <span> and the colon in span.is-colon.
- role="timer" with an aria-label. The progress bar's width is the share of the phase done.
- is-small for long phases that show hours. The countdown before a section is pk-count, a single number.

```html
<div class="pk-card is-rest" style="min-height:0">
  <div class="pk-head"><span class="pk-word">Rest</span><span class="pk-head-right">2 of 5</span></div>
  <div class="pk-timer" role="timer" aria-label="Time left"><span>0</span><span class="is-colon">:</span><span>4</span><span>5</span></div>
  <div class="pk-progress"><i style="width:25%"></i></div>
  <div class="pk-cue"><svg class="pk-icon" width="40" height="40" viewBox="0 0 40 40" aria-hidden="true"><circle cx="20" cy="6" r="3.4"/><path d="M20 10 L19 24 L13 37 M19 24 L26 36 M20 14 L13 21 M20 14 L27 20"/></svg><span><b>Circuit, round 3 is next</b><span class="pk-cue-sub">Shake out your arms</span></span></div>
</div>
```

### Feedback

#### Notice and confirm

A short line about what just happened, and a plain question before anything that can't be undone.

- Notices are one sentence, on the card, with role="status": "Saved on this phone. It will sync when you're back online."
- Confirm in place, never in a pop-up: the question, then Keep it (outline) and the danger action (is-danger) side by side.
- Deleting hides a workout everywhere; say what goes, not how.

```html
<div class="pk-card is-scroll">
  <p class="pk-notice" role="status">Saved on this phone. It will sync when you're back online.</p>
  <div class="pk-confirm">
    <p>Delete this workout? It goes from your history and totals.</p>
    <div class="pk-controls is-two" style="margin-top:0"><button class="pk-ctl" type="button">Keep it</button><button class="pk-ctl is-danger" type="button">Delete</button></div>
  </div>
  <button class="pk-del" type="button">Delete workout</button>
</div>
```

### Signature

#### The kru

The stick-figure coach, one pose per phase, each on a short loop. Inline SVG, navy lines with round ends.

- Seven poses: warm (reaching stretch), pushup, box (a jab), rest (breathing arms), pause (waiting, foot tap), cool (walking), done (cheering with sparkles). Use the pose that matches the card.
- Copy the SVG exactly; the motion comes from the pk-m- classes. Always aria-hidden: the kru is company, not information.
- Default height 100px; scale with width and height (60 by 70 grid). Add is-light on the navy frame.
- One kru per screen. With reduced motion, each pose holds still on its first frame.
- Sparkles are the only yellow, and only on done.

```html
<div class="pk-phases">
  <div class="pk-tile is-warm"><span class="pk-eyebrow">warm</span><span class="pk-tile-fig"><svg class="pk-fig" width="86" height="100" viewBox="0 0 60 70" aria-hidden="true"><circle cx="30" cy="13" r="6"/><path d="M30 19 L30 46 L23 68 M30 46 L37 68 M30 28 L21 36 L27 41"/><g class="pk-m-sway"><path d="M31 28 L50 9"/></g></svg></span></div>
  <div class="pk-tile is-work"><span class="pk-eyebrow">pushup</span><span class="pk-tile-fig"><svg class="pk-fig" width="86" height="100" viewBox="0 0 60 70" aria-hidden="true"><g class="pk-m-push-on"><circle cx="51" cy="45" r="6"/><path d="M6 67 L42 50 L46 48 M41 51 L41 67"/></g><g class="pk-m-push-off"><circle cx="51" cy="52" r="6"/><path d="M6 67 L42 57 L46 55 M41 58 L35 52 L41 67"/></g></svg></span></div>
  <div class="pk-tile is-work"><span class="pk-eyebrow">box</span><span class="pk-tile-fig"><svg class="pk-fig" width="86" height="100" viewBox="0 0 60 70" aria-hidden="true"><circle cx="24" cy="13" r="6"/><path d="M24 19 L24 42 L14 68 M24 42 L34 55 L36 68 M24 26 L16 33 L18 25"/><g class="pk-m-jab-on"><path d="M25 27 L55 22"/><circle class="is-solid" cx="55" cy="22" r="3"/><path d="M60 15 l5 -2 M61 22 h7 M60 29 l5 2"/></g><g class="pk-m-jab-off"><path d="M25 27 L37 32 L43 25"/></g></svg></span></div>
  <div class="pk-tile is-rest"><span class="pk-eyebrow">rest</span><span class="pk-tile-fig"><svg class="pk-fig" width="86" height="100" viewBox="0 0 60 70" aria-hidden="true"><g class="pk-m-lift"><circle cx="30" cy="13" r="6"/><path d="M30 19 L30 45"/><g class="pk-m-arm-l"><path d="M30 25 L18 37"/></g><g class="pk-m-arm-r"><path d="M30 25 L42 37"/></g></g><path d="M30 45 L24 68 M30 45 L36 68"/><g class="pk-m-breath"><path d="M40 9 q4 -2 8 0 M42 3 q4 -2 8 0"/></g></svg></span></div>
  <div class="pk-tile is-pause"><span class="pk-eyebrow">pause</span><span class="pk-tile-fig"><svg class="pk-fig" width="86" height="100" viewBox="0 0 60 70" aria-hidden="true"><circle cx="30" cy="12" r="6"/><path d="M30 18 L30 44 L25 67 M30 44 L35 66 M30 25 L21 33 L27 40 M30 25 L39 33 L33 40"/><g class="pk-m-tap"><path d="M35 66 L41 66"/></g><circle class="pk-m-dot is-solid" cx="22" cy="0" r="1.8"/><circle class="pk-m-dot is-2 is-solid" cx="28" cy="-2" r="1.8"/><circle class="pk-m-dot is-3 is-solid" cx="34" cy="-4" r="1.8"/></svg></span></div>
  <div class="pk-tile is-cool"><span class="pk-eyebrow">cool</span><span class="pk-tile-fig"><svg class="pk-fig" width="86" height="100" viewBox="0 0 60 70" aria-hidden="true"><circle cx="30" cy="12" r="6"/><g class="pk-m-walk-on"><path d="M30 18 L29 44 L21 68 M29 44 L38 66 M30 24 L22 36 M30 24 L39 34"/></g><g class="pk-m-walk-off"><path d="M30 18 L29 44 L37 68 M29 44 L22 66 M30 24 L38 36 M30 24 L21 34"/></g></svg></span></div>
  <div class="pk-tile is-done"><span class="pk-eyebrow">done</span><span class="pk-tile-fig"><svg class="pk-fig" width="86" height="100" viewBox="0 0 60 70" aria-hidden="true"><g class="pk-m-hop"><circle cx="30" cy="16" r="6"/><path d="M30 22 L30 46 L20 68 M30 46 L40 68 M28 29 L10 12 M32 29 L50 12"/></g><path class="pk-m-spark" style="transform-origin:6px 22px" d="M6 17 Q6 22 11 22 Q6 22 6 27 Q6 22 1 22 Q6 22 6 17 Z"/><path class="pk-m-spark is-2" style="transform-origin:54px 6px" d="M54 0 Q54 6 60 6 Q54 6 54 12 Q54 6 48 6 Q54 6 54 0 Z"/><path class="pk-m-spark is-3" style="transform-origin:52px 38px" d="M52 34 Q52 38 56 38 Q52 38 52 42 Q52 38 48 38 Q52 38 52 34 Z"/></svg></span></div>
</div>
```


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
