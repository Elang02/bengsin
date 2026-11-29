# Bengsin, design system

World: **forecourt instrument**. A price board you read from a car window, crossed with
a receipt. Paper, ink, hairlines, tabular numbers, and two inks that mean something:
oxblood for side A, deep petrol for side B. No cards, no shadows, no rounded panels, no
icons that are really emoji.

Everything lives in `public/`: `index.html`, `styles.css`, `app.js`, `fonts/`,
`favicon.svg`. No build step, no Tailwind CDN, no framework.

## Tokens

```css
--paper:    #e3e7dd   /* page ground: chalk with a green cast, not cream */
--surface:  #f4f7ee   /* inputs, quiet fills */
--ink:      #161a12   /* body text, figures */
--ink-2:    #3a4034   /* secondary text */
--muted:    #5c6457   /* labels, meta, units (4.9:1 on paper) */
--line:     #c8cfbd   /* hairlines inside blocks */
--line-2:   #aeb7a1   /* section rules, group borders */
--brand:    #8b1538   /* oxblood: side A, active tab, primary action, picked fuel */
--brand-2:  #6f0f2c   /* pressed */
--brand-tint:#f4e3e7  /* oxblood wash, never as text */
--petrol:   #0e4f46   /* deep petrol: side B, selection, focus, the road */
--petrol-2: #093a34   /* pressed petrol */
--petrol-tint:#d9e8e2 /* petrol wash behind checked segments */
--amber:    #8a5c14   /* a mark, a cap, or the Rp unit; never small text */
--amber-tint:#f1e6cd
--ok:       #1e6a45   /* savings, positive delta */
--err:      #9d1d1d   /* errors */
--panel:    #0f1e19   /* readout ground, petrol-black */
--panel-2:  #17332b   /* top of the readout gradient */
--panel-ink:#eef3e7   /* text and figures on the panel */
--hair:     rgba(238,243,231,.16)  /* hairlines on the panel */
--dim:      rgba(238,243,231,.68)  /* labels on the panel */
--r:        3px
--max:      1160px
--pad-x:    24px
```

The ground is chalk with a faint green cast, not warm cream: cream-and-terracotta is the
most worn-out "tasteful" AI surface, and a forecourt is concrete anyway. Placeholder text
is `#6a6f5f` (4.8:1 on `--surface`).

Two inks carry meaning and nothing else competes with them. Oxblood is side A, the active
tab, the one filled button per view, the picked fuel and the wordmark dot. Petrol is side
B, every selection (checked segment, pressed chip), every focus ring, the road fill, the
ticker prices and a cheaper hover delta. Amber never sets small text: it is the three-pixel
cap on the readout, the `Rp` unit there, and the Shell brand mark. Brand names in the
price table take their own ink (Pertamina oxblood, BP petrol, Shell amber) so the column
is a legend instead of a grey list. The 3D pair uses the same two inks: oxblood for A,
petrol for B, and the bars in the right column match, so identity is colour, not verdict.

## Type

One family: **Saira** variable (wght 100–900, wdth 50–125), self-hosted
(`public/fonts/saira-latin.woff2`, `saira-latin-ext.woff2`). No system display face, no
serif, no second family.

| Role | Setting |
| --- | --- |
| h1 | 2.875rem / 640 / wdth 84 / -0.035em |
| h2 (section) | 1.0625rem / 620 / -0.012em |
| body / lede | 0.9375–1rem / 380–420 / 1.55 |
| field label | 0.8125rem / 560 / ink |
| field meta, units | 0.75rem / 400 / muted |
| readout label | 0.6875rem / 560 / letterspacing .01em / dim |
| readout figure | 3.5rem / 580 / wdth 78 / tabular-nums / -0.025em |
| table figures | 0.875rem / tabular-nums |

Numbers are always tabular. Money is `Rp 303.448`; litres `30,3`; km/L `14,5`.

## Layout

- Page: `max-width: 1160px`, `--pad-x: 24px` (18 px under 420 px), sticky 60 px header
  with a 1 px rule.
- Hitung reads as one instrument, top to bottom:
  1. **Hero**: a petrol eyebrow ("Instrumen bensin harian"), the h1 at full size, the
     lede, then the price ticker. No card, no border, no buttons.
  2. **Meter**: a full-bleed dark band (`--panel`, gradient to `--panel-2`) holding the
     monthly figure with its amber "Rp", the per-day line, a gauge, the fuel bars for
     every compatible product, the three-row chain and the copy button. On a phone the
     chain folds behind "Rincian" so the figure never scrolls away.
  3. **Workspace**: `minmax(0,428px) minmax(0,1fr)`, gap 56 px. The left rail holds the
     numbered fields (01 Kota, 02 Kendaraan, 03 Jarak), the numbers coming from a CSS
     counter set in petrol. On the right sits the output pane.
- The output pane is a framed panel (`1px --line-2`, `--surface`), its tab bar a hairline
  under a small gradient, with a unit label on the right ("Rp per bulan", "Rp per liter").
  Two panes, one at a time: **Bandingkan** (the 3D stage plus the comparison rows) and
  **Harga BBM** (the price table). Switching is a tab; arrow keys move between tabs. On
  desktop the pane sticks at 76 px so the screen stays put while the rail scrolls.
- The stage lives inside the pane, so it uses one column: the canvas on top, the
  comparison rows under a hairline. It appears as soon as one vehicle is chosen (one
  vehicle: the stage plus a prompt for a second) because the stage is the reason to come
  back to the page.
- Fields are separated by hairlines, never boxed. A field is: label + right-aligned meta
  on one baseline, control underneath, optional hint under that.
- Price board: a real `<table>`, brand cells span their group with `rowspan`, prices
  right-aligned, monthly cost under each litre price. It sits in its own pane; its `<h2>`
  is visually hidden inside the pane because the tab already names it.
- Garage: `380px minmax(0,1fr)`, vehicles left, ledger right. Sections are framed panels
  with the same head treatment as the output pane: a title, a small gradient strip, a
  hairline under it.

## Components

- **Buttons**: `.btn` 40 px, radius 3, ink fill for primary, hairline `--line-2` for
  secondary (`btn--line`), bare text for `btn--quiet`. One filled button per view.
- **Segmented control**: radio labels, 1 px border, checked segment fills ink with
  `--panel-ink` text. Used for vehicle type, days per week, and auth mode.
- **Road**: the distance control. A transparent `<input type="range">` (1–60 km) sits over
  a dashed lane; the travelled part is solid ink, three ticks mark 25/50/75 %, and a
  48×20 car silhouette rides the lane. The car is the thumb, so dragging it changes the
  number; a 72 px number input underneath is the exact-value path (and the only path on
  reduced motion).
- **Slots**: vehicle A/B as a bordered chip with a letter key in a 18 px square and an
  × to clear.
- **Readout panel**: `--panel` ground, radius 3, 22 px padding. Contains label, vehicle
  name, figure, per-workday line, a `<dl>` chain (Jarak tempuh / Bensin / BBM),
  comparison block, and one hairline button.
- **Price table**: header in 0.75rem muted, rows separated by `--line`, groups by
  `--line-2`. The picked row keeps the plain background; its product line gets an oxblood
  "dipakai …" note. Incompatible fuels drop to 45 % opacity with a "tidak cocok" note.
  Every compatible row also prints what that fuel would cost this vehicle per month,
  under the price, so the table doubles as the "what if I switch" answer.
- **Duel stage**: a `<canvas>` rendered by three.js, loaded lazily the first time a
  vehicle is chosen. Two vehicles stand side by side on a shadow floor, lit by a studio
  rig built in code (dark shell, one wide ceiling softbox, two strip lights) and
  prefiltered with `PMREMGenerator`, under ACES tone mapping. The strip lights are what
  give paint its long highlights; an even white room made every surface look plastic.
  The floor is a `ShadowMaterial` plane, so the only thing drawn on the paper is the
  shadow, from a real shadow map (1024 px, tight frustum around the pair).
  Drag turns the pair (yaw ±, pitch small) and a flick keeps it turning under its own
  momentum until friction stops it, it drifts on its own after 2.6 s idle, and the camera
  leans a few centimetres toward the pointer. A tap is a quarter turn, a second tap inside
  360 ms returns to the resting pose, and arrow keys turn the focused canvas by 0.16 rad
  (Shift doubles it, Home resets). The hint chip says so once: it fades on the first touch.
  Hovering a row in the right column pulls that car 0.34 m forward, so the list and the
  stage read as one object.
  The camera starts from the pair's box and then steps back until every corner of each
  vehicle's box lands inside a safe frame at three yaws: the resting one and both ends of
  the idle swing. Framing the pose the user sees is the whole job; a box measured head-on
  does not contain a turned car, and a nose used to slip past the edge once the drift
  settled. A phone canvas (aspect under 2.2) allows more width than height before it steps
  back, because two cars side by side run out of width long before they run out of height:
  the pair fills the frame instead of floating in a letterbox.
  On a phone the canvas is square-ish (`3 / 2` under 420 px, `16 / 10` up to 999 px) and the
  gap between the cars tightens to 0.55 m, since a wide, short strip wasted the vertical
  space the page does have.
  One body carries every car row: a 458-class spider whose meshes are split by
  material (paint, glass, chrome, rubber, leather), 358 788 triangles, no textures at
  all. That split is the thing low-poly sets never have, so the paint keeps its long
  highlight and the interior stays visible behind tinted glass. The earlier set of three
  silhouettes was dropped because their panels were flat palette swatches: they looked
  punched out next to a properly modelled body, and a catalogue of silhouettes was never
  the point of the band. A car row and a motorcycle row still differ, because the bike
  is its own asset.
  The body is Draco-compressed, so `DRACOLoader` and the decoder ship in
  `public/vendor/draco/` and nothing is fetched from a CDN at runtime. Paint is tinted
  through its own material, glass is dark, slightly rough and only faintly reflective
  (a mirror finish turned the windows into pale panels), and the authored chrome, carbon
  and leather are left alone. Tyres are swapped by mesh name for matte rubber so they
  never take the body colour. Cars come in oxblood (A) and petrol (B), the same two inks the page uses
  for its marks.
  The tyres are seated on y=0 after a final box pass, and the idle bob is added on top of
  that offset, never instead of it. Authored wheels stay parked: they carry baked
  orientation and tumble if spun about a guessed axis. If WebGL, the module or a GLB
  fails, `data-failed="true"` hides the canvas and the comparison still reads.
- **Docket**: the signed-out garage explains itself as three hairline rows (Kendaraan /
  Riwayat / Ringkasan) beside the notice, never as a feature grid.
- **Toast**: fixed bottom center, ink ground, 2 s, `role="status"`.

## States

Every async surface has four: loading (four skeleton rows in the vehicle list, quiet
text in field meta), empty (a sentence and the next action), error (one sentence + a
retry link), filled. No spinners. Disabled primary buttons
keep their colour at 50 % opacity. `[hidden]` is global `display: none !important` so no
class can resurrect a hidden element.

## Responsive

Breakpoints: 1000 px (layout collapse), 900 px (garage), 760 px (meter columns), 560 px
(form grid), 420 px (header, table). Under 1000 px the workspace becomes one column: the
rail first, then the pane, and the pane is no longer sticky. The meter keeps the figure
in view: "Rincian" sits beside it and folds the chain and the copy button away, the gauge
and the bars stay under it. Nothing is pinned to the bottom of the screen. The header
drops to 10 px gaps and 13 px type under 420 px so the mark, both tabs and the account
button fit at 360 px. The brand column of the price table hides under 420 px and each
group gets a small brand line instead.

## Motion

One easing: `cubic-bezier(.22,.8,.2,1)`, and only transform/opacity move.

- 150 ms: the car slides along the lane when the distance changes, dash fill follows.
- 180 ms: page switch fades and lifts 4 px; a board row settles when the pick moves.
- 200 ms: auth sheet rises 8 px and scales 0.99, backdrop veils in.
- 180–420 ms: the figure counts to its new value (a cubic ease-out over a span scaled
  by the size of the change); the same change also fires the 240 ms tick.
- 160 ms: a board row's hover delta fades and lifts 2 px.
- 120–140 ms: press feedback (`scale(.988)` on buttons, `scale(.98)` on chips).

The duel stage runs its own loop: a 150 ms damped yaw follow on drag, a 0.004 m idle bob,
a damped camera parallax toward the pointer, and a 900 ms entrance dolly the first time
the pair appears. The loop pauses on `document.hidden` and when the canvas leaves the
viewport (a rect test, not an observer: the band is hidden at load, and an observer can
stay stale), and the canvas is re-measured before every framing because it once measured
0×0 while hidden and left the camera with a stale aspect. On reduced motion the camera
snaps instead of travelling.

Nothing animates on load and nothing animates on scroll. `prefers-reduced-motion: reduce`
collapses every duration to 0.01 ms, which also disables the car's slide; the number
input remains the way to move it.

## Known detector exceptions

`impeccable detect` reports 12 `cramped-padding` warnings: ten on `.field` (measured gap
from the section rule to the label is 25 px, so the finding does not match the rendered
page) and two on `.seg` (a segmented control's segments are the border box; its text
carries 14 px horizontal padding). No other findings as of the last run.

## Do not

Cards as page structure, nested cards, eyebrow kickers, numbered sections, one-sided
border bars, hard offset shadows, gradient text, glass, emoji or unicode as icons, browser
`alert`/`confirm`, spinners, decorative illustration, a second typeface, rounded corners
above 3 px (only the auth dialog, at 6 px, is allowed). In the duel band: auto-spin like a
product viewer, a spin on load, textures or photos behind the vehicles, or a model that
turns when you drag but never settles.
