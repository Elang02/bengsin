# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Someone deciding between two cars, or checking whether a 25 km commute is affordable.
They are on a phone, in a hurry, and they distrust numbers with no source. They are not
a fleet manager; there is no dashboard, no report export, no team.

## Product Purpose

A fuel-cost calculator for Indonesian drivers. You enter a city, a daily distance, and
how many days a week you drive; it tells you what the month costs in rupiah, using the
cheapest fuel that fits your engine. Sign in and it also keeps a garage and a fill-up
ledger.

Live: https://bengsin.vercel.app

Success: the first viewport answers "how much per month" without scrolling on a 390 px
phone. The price board is trustworthy enough to screenshot. Nothing on the page is
decoration.

## Positioning

The number and its working sit in the same view: the monthly cost, the litres behind it,
the fuel price it came from, and every alternative product priced for the same vehicle.
Two vehicles are compared side by side on a stage that shows the actual body types, so
the difference is a thing you can look at rather than a row in a table. The price list
comes from a daily snapshot, and the page always says so instead of implying a live feed.

## Surfaces

1. **Hitung**: the calculator. No account needed. City, vehicle, distance, workdays,
   result, price board, and a 3D comparison stage where the chosen vehicles stand side by
   side and can be turned by dragging. The stage is decoration with a job: it makes the
   two numbers feel like two vehicles.
2. **Garage**: vehicles and fill-ups for signed-in users. Ledger, not analytics.
3. **Auth**: a modal dialog over the current page, never a separate route.

## What the numbers mean

- Monthly km = distance × 2 (there and back) × workdays per month.
- Workdays per month = ⌈30 × days-per-week ÷ 7⌉, 22 for a 5-day week. Overridable.
- Litres = km ÷ km/L. Cost = litres × price of the cheapest fuel that fits.
- A fuel fits when `fuel_type` matches `engine_type` and its octane is at least the
  vehicle's `min_octane`. Diesel never fits a petrol engine.
- Prices are per city, per litre, and come from a daily sync of a public MyPertamina
  mirror (cron `0 22 * * *` UTC, 05.00 WIB). Prices change a few times a month.

## Data the app reads

- `GET /cities`: 118 rows, one per city or province group.
- `GET /fuel-prices`: 818 rows across 3 brands (Pertamina, BP, Shell). Two source
  datasets overlap; the client de-duplicates by brand + product name, preferring the
  mixed-case rows.
- `GET /presets`: 97 vehicles, 68 cars and 29 motorbikes, official-ish consumption.
  `vehicle_type` casing is inconsistent (`Car` / `CAR` / `Motorcycle` / `MOTORBIKE`);
  legacy motorbike rows have an empty `brand`.
- `GET /garage/`, `POST /garage/`, `DELETE /garage/{id}`
- `GET /expenses/`, `POST /expenses/`, `DELETE /expenses/{id}`; the server stamps
  `log_date` as today; no date can be sent.

## Constraints we do not fight

- `engine_type` accepts only `GASOLINE` and `DIESEL`. Electric vehicles have no fuel
  price to compare, so they are not offered.
- A fill-up has no date input, because the API has none.
- Two assets carry the stage: one car body and one motorcycle. Every car row shows the
  same body, and colour separates the two slots, A oxblood and B graphite. A catalogue of
  silhouettes was tried and dropped. Flat palettes and shared atlases made those models
  read as punched out beside a properly modelled car, and a pair of them looked like two
  different products in one picture. The stage never claims to show your exact vehicle,
  and the copy never says it does. The car body comes from the three.js examples, modelled
  by vicent091036; the bike is by jeremy (poly.pizza). Both are credited in the footer.
- Prices are a mirror, not a live Pertamina feed. The UI says the price is "ditarik dari
  MyPertamina tiap hari" and never claims real-time.

## Non-goals

Trip planning, route cost, tolls, EV charging, receipts, multi-user households,
notifications. The calculation is the whole product; everything else is bookkeeping.

## Brand Commitments

The name is Bengsin, set in Saira with a single square full stop in stamp red. There is no
logo file and no imagery beyond the 3D stage; the mark is the word and the dot.

The answer is printed, not displayed. Every number the app produces appears on a thermal
receipt: paper on a dark station counter, IBM Plex Mono for anything a machine printed,
Saira only for the words a person wrote (the wordmark, the page title). Stamp red marks a
decision; green marks money saved; nothing else is coloured. The receipt is the interface,
so a change of input reprints it rather than swapping a card.

**Voice.** Indonesian, plain, second person, no exclamation marks. Numbers are formatted
`Rp 303.448` (dot thousands, no decimals for money, comma for litres and km/L). Empty
states say what to do next, not that something went wrong. Errors are one sentence and
never blame the user.

## Product Principles

- The calculation is the product. Anything that does not change the number has to earn
  its place by making the number easier to trust or to act on.
- Show the working. Distance, litres, and the price per litre stay visible next to the
  total, because the audience distrusts numbers with no source.
- No account wall. The calculator works signed out; the garage is an addition, never a
  gate.
- Say what the data is. A daily snapshot is described as a daily snapshot, in the same
  sentence the price appears in.
