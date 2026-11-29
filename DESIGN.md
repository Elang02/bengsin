# Bengsin, design system

World: **nota SPBU**. A thermal receipt printed at a petrol station, lying on the dark
counter next to the pump. One sheet of paper carries the answer; everything you type
happens on the counter beside it.

The receipt is not decoration. It is the output: dotted leaders, a total, itemised lines,
a barcode, and the same paper repeated every time you change a number. Thermal printing
gives the rules: one ink on paper, one stamp red, no gradients on the paper itself, and a
heat line that reads as the head moving over the slip.

Everything lives in `public/`: `index.html`, `styles.css`, `app.js`, `scene.js`,
`fonts/`, `models/`, `vendor/`, `favicon.svg`. No build step, no framework, no CDN at
runtime.

## Tokens

```css
/* the counter */
--counter:      #1f241e   /* page ground: dark green-black laminate */
--counter-2:    #262c25   /* a raised edge on the counter */
--on-counter:   #c3cabb   /* text on the counter (7.4:1) */
--on-counter-dim:#8b9483  /* labels on the counter */

/* the paper */
--paper:        #f7f4ea   /* thermal slip, not cream: it stays neutral */
--paper-2:      #efeadd   /* the picked line, small fills */
--ink:          #1a1c17   /* printed text */
--ink-2:        #414739   /* secondary printed text */
--dim:          #63695a   /* meta on paper (5.2:1) */
--rule:         #c9c3ae   /* dotted leaders, hairlines */
--rule-2:       #b3ad96   /* field borders */

/* the ink pad */
--stamp:        #b3272d   /* the picked fuel mark, the "Rp" unit, the active tab */
--stamp-2:      #8d1c22   /* pressed */
--ok:           #2c6a4d   /* the cheaper side, nothing else */
--err:          #9d1d1d
--focus:        #2f6f5a   /* focus ring, on paper and on the counter */

--r:            2px       /* thermal paper does not have rounded corners */
--pad-x:        24px
--max:          1180px
--ease:         cubic-bezier(.22,.8,.2,1)
--mono:         "Plex Mono", ui-monospace, Menlo, Consolas, monospace
--sans:         "Saira", system-ui, sans-serif
```

Two inks and one stamp. Paper and counter are the only surfaces; there is no third fill,
no card on top of a card. Stamp red marks a decision (the picked fuel, the active tab, the
"Rp" unit before the total); `--ok` marks money saved; nothing else is coloured.

The page is `color-scheme: dark` so scrollbars and native controls belong to the counter.
`::selection` is a paper highlight on ink, not a blue OS selection.

## Type

**Saira** for the two things you read first (wordmark, page title) and **IBM Plex Mono**
for everything printed. The split is the world: a human wrote the heading, a machine
printed the receipt. No third family. Both self-hosted
(`public/fonts/saira-latin.woff2`, `public/fonts/ibm-plex-mono-{400,600}*.woff2`).

| Role | Setting |
| --- | --- |
| h1 (page title) | Saira 2.5rem / 600 / -0.04em |
| slip wordmark | Saira 1.5rem / 600 |
| slip kicker | Plex Mono 0.6875rem / 600 / .18em / uppercase / centred |
| slip rows | Plex Mono 0.8125rem / 400 |
| slip total | Plex Mono 2.9rem (2.35rem under 420 px) / 600 / -0.045em |
| the "Rp" unit | Plex Mono 0.875rem / 600 / stamp |
| field label | Plex Mono 0.6875rem / 600 / .12em / uppercase / on-counter |
| field meta | Plex Mono 0.6875rem / 400 / on-counter-dim |
| body / lede | Saira 0.9375rem / 400 / 1.55 |

Nothing functional is printed below 11 px (0.6875rem). Numbers are tabular everywhere.
Money is `Rp 303.448`, litres `30,3`, km/L `14,5`.

## Layout

- Page: `max-width: 1180px`, `--pad-x: 24px` (14 px under 420 px), a 56 px header on the
  counter with a hairline rule.
- Hitung is two columns, and only two: **the slip** (`minmax(0,452px)`) and **the desk**
  (`minmax(0,636px)`), gap 44 px, measured 123..1303 at 1440.
- The slip holds the whole answer: letterhead, kicker, city and timestamp, the three
  levers with dotted leaders (Jarak tempuh / Bensin terpakai / Harga), the vehicle line,
  the total with its per-workday line, the itemised compatible fuels, the barcode, and two
  actions (Salin ringkasan, Cetak ulang).
- The desk holds the form as a sheet of its own: the h1, one lede sentence, the price
  line for today, then four groups (Kota, Kendaraan, Jarak, Hari kerja). Below it sit the
  output panes.
- On a viewport taller than 780 px the slip becomes sticky at `top: 28px`, so the number
  stays visible while you type. It is guarded by height on purpose: a sticky slip taller
  than the viewport strands its own header.
- Panes: one at a time, **Bandingkan** and **Harga BBM**, with a mono tab bar and a unit
  label on the right ("Rp per bulan · selisih", "Rp per liter"). Inside the pane the 3D
  stage runs full width and the comparison rows sit under a hairline, because the pane is
  narrower than the old full-bleed band.
- On a phone the two columns become one: slip, then sheet, then panes, with the total
  pinned as a stub bar at the bottom (`≤860 px`) so the number is never off screen.
- Garage: `380px minmax(0,1fr)`, vehicles left, ledger right, both as paper panels with
  the same head treatment as the panes.

## Components

- **Slip**: paper, `--r` 2 px, `padding: 24px 22px 18px`, an inset white hairline on the
  top edge plus two shadows that read as thickness on a dark counter. The bottom edge is
  a cut line, not a card corner: the last thing printed is the thanks line, and the page
  ground shows through under it.
- **Dotted leader rows**: a `<dl>`; each `dt` is a flex row and its `::after` is the
  leader (a dotted border stretched between the label and the value), the number sits in
  a `dd` on the same baseline. This is the receipt's whole typographic idea and it carries
  every lever.
- **Total**: the "Rp" in stamp red, the figure at 2.9rem, then one dim line
  (`≈ Rp 13.793 per hari kerja · 22 hari`). Empty state prints a dash in `--dim`, never a
  zero.
- **Fuel lines**: one `<button class="fuel">` per compatible product, grid
  `name / leader / litres / rupiah`. The picked one gets a stamp-red `▸` in the left
  gutter and `--paper-2` behind it. Hovering prints the same numbers as the slip's own
  line; clicking picks that fuel.
- **Barcode**: 62 deterministic bars (1–3 px wide, 1 px gap), seeded from the vehicle,
  city and total, so the same inputs always print the same code. Decorative, `aria-hidden`.
- **Actions**: `Salin ringkasan` and `Cetak ulang` as printed links with a hairline
  underline; the reprint fires the heat sweep, it does not reload.
- **Form fields**: label + right meta on one baseline, control under it, hairline between
  groups, never a boxed card. On the counter the control is a dark box with a 1 px rule;
  inside the auth dialog it is paper with a hairline.
- **Road ruler**: the distance control. A transparent `<input type="range">` (1–60 km) over
  a drawn ruler with 1 km / 30 / 60 marks and a rotated-square cap that rides the track.
  The cap is the thumb; a 72 px number input under it is the exact path and the reduced
  motion path.
- **Comparison rows**: `A`/`B` in stamp mono, the monthly figure floated right, the vehicle
  and its litres under it, hairline between. Hovering a row pulls that car forward in the
  stage. The verdict is one bordered block: "Toyota Avanza 1.5 G lebih hemat Rp 93.774"
  plus "23,6% per bulan" — the amount never wraps, the sentence can.
- **Tariff sheet**: a real `<table>` in the Harga BBM pane, brand cells spanning their
  group, the price per litre with the monthly cost under it, incompatibles dimmed with a
  "tidak cocok" note. It is a printed tariff, so its header is mono and small.
- **Duel stage**: a `<canvas>` rendered by three.js, imported the first time a vehicle is
  chosen. One body carries every car row (458-class, 358 788 triangles, split by material
  — paint, glass, chrome, rubber, leather — no textures), Draco-compressed with the
  decoder in `public/vendor/draco/`. A studio rig is built in code (dark shell, wide
  ceiling softbox, two strip lights) and prefiltered with `PMREMGenerator`; the floor is a
  `ShadowMaterial` plane, so the only thing printed on the paper is a real shadow. Paint
  is tinted through its own material: oxblood for A, graphite for B. Glass is dark and
  only faintly reflective; tyres are swapped by mesh name so they never take body colour.
  Drag turns the pair and a flick keeps it turning under its own momentum; a tap is a
  quarter turn, a second tap inside 360 ms returns to rest; arrow keys turn the focused
  canvas (Shift doubles, Home resets). The hint chip says so once and fades on first
  touch. The camera starts from the pair's box and steps back until every corner of each
  box lands inside a safe frame at three yaws; on a narrow canvas the width allowance is
  looser than the height, because two cars run out of width long before height. If WebGL
  or the module fails, `data-failed="true"` hides the canvas and the rows still read.
- **Auth dialog**: a sheet of paper, 420 px, the two modes as segments with the active one
  filled ink, fields on paper with hairline borders, the submit button a solid ink block
  (its hover goes stamp red). Body copy states the one promise: the account stores the
  garage and the history, nothing else.
- **Stub** (phone only): the fixed bottom bar with "Total bulanan" and the figure, printed
  on paper with a hard top shadow so it reads as the same slip, cut off by the screen.
- **Toast**: fixed bottom centre, paper, 2 s, `role="status"`.

## States

Every async surface has four: loading (skeleton lines in the vehicle list, quiet text in
field meta), empty (a sentence and the next action, printed on paper), error (one sentence
and a retry link), filled. No spinners, no shimmer. `[hidden]` is global
`display: none !important`, because a class once resurrected a hidden pane.

The slip always prints something: with no vehicle it says so in `--dim` and the total is a
dash; with no city the rows stay but the numbers do not pretend to be real.

## Responsive

Breakpoints: 1080 px (counter columns shrink), 860 px (one column, stub appears, pane no
longer sticky), 560 px (form grid, header tightens), 420 px (smallest phone: header gaps,
slip total 2.35rem, tariff table fixed layout).

Under 860 px the order is slip → sheet → panes, the stub carries the total, and
`.page` reserves 120 px at the bottom so the stub never covers the last line. At 360 px the
header still fits (mark, Hitung, Garage, account) and `scrollWidth` equals `clientWidth`.
The tariff table switches to `table-layout: fixed` with pinned Oktan and Harga columns at
420 px so "Rp 303.448/bln" never breaks into three lines.

## Motion

One easing, `cubic-bezier(.22,.8,.2,1)`, and only transform, opacity and clip-path move.

- 620 ms: the slip feeds out of the slot on first paint (`clip-path` from the top).
- 560 ms: the heat line travels down the paper when you press Cetak ulang.
- 240 ms: a pane swaps with a 4 px lift; a tariff row settles when the pick moves.
- 180–420 ms: the total counts to its new value (cubic ease-out scaled by the size of the
  change) while the stub follows frame by frame, so the two never disagree.
- 220 ms: the auth sheet rises 6 px; the backdrop veils in.
- 120–140 ms: press feedback (`scale(.988)` on buttons, `scale(.98)` on chips).

The stage runs its own loop: damped yaw follow while dragging, a 0.004 m idle bob, damped
parallax toward the pointer, and a 900 ms entrance dolly the first time a pair appears. It
pauses on `document.hidden` and when the canvas leaves the viewport by a rect test (an
observer stayed stale while the band was hidden), and the canvas is re-measured before
every framing because it once measured 0×0 while hidden.

`prefers-reduced-motion: reduce` collapses every duration to 0.01 ms, including the slip
feed and the heat sweep; the number input remains the way to move the ruler.

## Known detector exceptions

None at the last run: `impeccable detect --json --changed` returns `[]`. Two earlier
findings were real and got fixed rather than suppressed — a translucent segment background
that made the detector read paper behind counter text (now an opaque `color-mix`), and 15
micro-labels printed at 10 px (now 11 px).

## Do not

Cards as page structure, a third ink, gradient text, glass, emoji or unicode as icons,
browser `alert`/`confirm`, spinners, decorative illustration, a second sans, rounded
corners above 2 px, drop shadows on text. On the paper: no colour except ink, stamp red
and `--ok`; no pure white; no cream-to-beige gradient pretending to be paper. In the stage:
auto-spin like a product viewer, a spin on load, textures behind the vehicles, or a model
that turns when you drag but never settles.
