# Booked & Ready — Service Scheduling

A complete, browser-based appointment flow with persistent bookings, occupied-slot checks, and a simple cancellation drawer.

**[Open the live demo](https://rgraper-web.github.io/booked-ready-demo/)** · **[Request a similar build](https://www.fiverr.com/rgaper)**

## What to try

1. Select Discovery Consultation (30 minutes), UI & Architecture Review (45 minutes), or MVP Scope Session (60 minutes).
2. Choose an upcoming date and one of four appointment times. The interface labels your browser’s local timezone.
3. Enter a name, valid email, and optional note, then confirm.
4. Reload the page. The appointment remains in **Upcoming Bookings**.
5. Cancel it from the drawer, then reuse the released time slot.

The app validates contact details, prevents a second booking in an occupied local slot, and synchronizes local changes between tabs. All dates are derived at runtime; the next 30 days remain available as time moves on.

## Stack

React · TypeScript · Vite · Tailwind CSS · localStorage. Fonts are served locally. No account, backend, or service credentials are required.

## Run from this source folder

```sh
npm ci
npm run dev
npm test
npm run build
```

Vite uses `/booked-ready-demo/` as its base path. Publish `dist/` at the matching GitHub Pages URL. Set `VITE_BASE_PATH=/` before building to serve the app at a domain root.

```text
src/
  App.tsx       — three-step booking flow and cancellation drawer
  model.ts      — date utilities, validation, availability, and storage parsing
  ui.tsx        — navigation and accessible dialog
  styles.css    — responsive visual system
  main.tsx      — app entry
public/         — RG mark, local fonts, and font licenses
test/           — persistence, availability, validation, and date-boundary tests
```

The local storage key is `rg.booked-ready.bookings.v1`. Invalid stored records are ignored safely. If storage is unavailable, the interface reports that changes last only for the current visit.

## Demo scope

Appointments exist only in the visitor’s browser. No email is sent, no external calendar is contacted, and availability is not shared across devices. Clearing browser storage removes the saved appointments. Use test contact details when exploring the flow.

Local fonts use the SIL Open Font License; notices are included in `public/fonts/`.

## Languages

English and Russian are available through the header control. [Open the Russian version](https://rgraper-web.github.io/booked-ready-demo/ru/). The choice is kept in the page URL. Switching inside the app preserves the current form state. Translations are maintained in `src/ru.json`, and the standalone build includes both language routes.

[Документация на русском](README.ru.md)
