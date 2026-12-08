# Grand Hall — Event & Venue Quote Builder

A responsive event-pricing tool with an itemized estimate that updates as guests, menus, and venue extras change.

**[Open the live demo](https://rgraper-web.github.io/grand-hall-calculator/)** · **[Request a similar build](https://www.fiverr.com/rgaper)**

## What to try

- Adjust the guest count from 20 to 500, or use the 50, 120, and 250 presets.
- Compare Standard Banquet ($40), Signature Banquet ($65), and Premium Gala ($95) menu rates per guest.
- Add audio and lighting ($350), floral and table styling ($600), or a welcome reception ($250).
- Open the quote summary and copy its complete itemized breakdown.

The desktop estimate remains visible while scrolling. On mobile, a compact bottom bar keeps the current total within reach. Dialogs support keyboard navigation, Escape, and focus restoration.

## Stack

React · TypeScript · Vite · Tailwind CSS. Fonts are served locally. No backend, account, or API key is required.

## Run from this source folder

```sh
npm ci
npm run dev
npm test
npm run build
```

Vite serves the application at `/grand-hall-calculator/`. The complete static build is written to `dist/`. Deploy that folder under the same GitHub Pages path. To host at a different path, set `VITE_BASE_PATH` when building, for example `VITE_BASE_PATH=/ npm run build` for a domain root.

```text
src/
  App.tsx       — interactive quote flow
  model.ts      — menu data, pricing, and itemized summary
  ui.tsx        — header, footer, and accessible dialog
  styles.css    — responsive visual system
  main.tsx      — app entry
public/         — RG mark, local fonts, and font licenses
test/          — pricing and summary tests
```

Menu and add-on rates are configurable in `src/model.ts`. Amounts are in USD. Duplicate add-on identifiers are counted once, and guest values are clamped to the supported range.

## Demo scope

Prices are illustrative. Generating a summary does not contact a venue, collect a payment, or reserve an event. Source packages are maintained separately from the published static files.

Local fonts use the SIL Open Font License; the notices are included in `public/fonts/`.

## Languages

English and Russian are available through the header control. [Open the Russian version](https://rgraper-web.github.io/grand-hall-calculator/ru/). The choice is kept in the page URL. Switching inside the app preserves the current form state. Translations are maintained in `src/ru.json`, and the standalone build includes both language routes.

[Документация на русском](README.ru.md)
