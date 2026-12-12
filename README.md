# BakeKit — Scale Any Recipe, Bake It Right

Recipe serves 8 but you need 20? Pan is square, recipe says round? Cups on
the page, grams on your scale? BakeKit does all three conversions in
seconds — then times the bake and remembers how it turned out. No signup,
no backend: everything lives in your browser's localStorage.

**Live:** https://abhiramunni.github.io/bakekit/

## What it does

- **Recipe scaler** — six home bakes (banana bread, choco-chip cookies,
  vanilla sponge, fudgy brownies, Kerala plum cake, soft dinner rolls).
  Drag the servings from 2 to 36 or tap 0.5×–3×; every ingredient
  rescales in grams with baker's percentages (flour = 100%), total
  batter weight, oven temperature in °C / °F / gas mark, and honest
  bake-time guidance for bigger or smaller batches. Copy the scaled
  shopping list in one tap.
- **Cups → grams converter** — twelve everyday ingredients with real
  densities (a cup of flour is 120 g, a cup of honey is 340 g), plus
  tablespoon/teaspoon equivalents, and an oven dial that converts
  120–250°C to Fahrenheit and gas mark with plain-language guidance.
- **Pan size swap** — round, square or rectangle, recipe pan vs your
  pan. BakeKit compares areas and tells you the exact scale factor to
  keep the same depth, or how to adjust time if you bake as-is.
- **Bake timer** — proofing, cake, cookie, chilling and cooling presets
  plus custom minutes, a filling progress ring, pause/resume, and a
  chime when time is up.
- **Troubleshooting guides** — six classic failures (sunken centre,
  dense crumb, dry cake, burnt edges with a raw middle, flat cookies,
  bread that did not rise), each with the cause and the one fix.
- **Bake log** — rate every bake 1–5, note the one thing you would
  change, see your average rating; seeded with two sample entries you
  can delete.
- **Mise en place checklist** — eight calm prep steps with a progress
  count, so nothing is forgotten mid-bake.
- Cinematic intro (tap to skip, quick on return visits), a three-step
  welcome tour, warm editorial design with AI-generated kitchen
  photography and slow Ken Burns drift, and a thumb-friendly bottom
  dock for navigation.

## How to use

Open the live link, pick a recipe, set your servings, and bake. Use the
bottom dock to jump between Scale, Convert, Timer, Fix it and My log.
Everything you enter stays on your device.

## Tech

One self-contained `index.html` (plus two photos and a favicon). Vanilla
JavaScript, no build step, no dependencies beyond Google Fonts.
localStorage key: `bakekit_v1`.

## Notes

Amounts are careful home-baking estimates — your oven, pan colour and
altitude shift results a little. Always check doneness with a skewer or
thermometer, and never leave a hot oven unattended.

## License

MIT — see [LICENSE](LICENSE).
