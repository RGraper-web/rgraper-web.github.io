# Fieldwork Directory — Local Services

A searchable directory of twelve service-provider profiles with composed filters, numeric sorting, detailed rate cards, and a validated inquiry preview.

**[Open the live demo](https://rgraper-web.github.io/service-directory-demo/)** · **[Request a similar build](https://www.fiverr.com/rgaper)**

## What to try

- Search by name, specialty, service, or location.
- Combine a category with **Verified Only**.
- Sort by highest rating, lowest starting price, or highest starting price.
- Open any profile to review its services, starting rates, and availability.
- Fill in the inquiry form, inspect the prepared message, and copy it.
- Try a query with no matches and use **Show All Specialists** to reset the view.

Categories cover Home & Interiors, Creative, Digital, and Technical services. Search terms are combined, filters compose predictably, and sorting leaves the original dataset untouched.

## Stack

React · TypeScript · Vite · Tailwind CSS. All search and filtering runs locally. Fonts are served locally. No backend or API key is required.

## Run from this source folder

```sh
npm ci
npm run dev
npm test
npm run build
```

The default base path is `/service-directory-demo/`. Deploy the contents of `dist/` at the matching GitHub Pages path. Use `VITE_BASE_PATH=/ npm run build` for hosting at a domain root.

```text
src/
  App.tsx       — search, filters, profile drawers, and inquiry preview
  model.ts      — twelve profiles, composed filtering, and numeric sorting
  ui.tsx        — navigation and accessible dialog
  styles.css    — responsive directory layout
  main.tsx      — app entry
public/         — RG mark, local fonts, and font licenses
test/           — search, filter composition, sorting, and inquiry tests
```

Edit `src/model.ts` to change the providers, services, availability labels, and starting rates. Amounts are in USD. Profile drawers support Escape, keyboard focus containment, and focus restoration.

## Demo scope

All provider identities, review counts, ratings, verification markers, and availability are fictional demonstration data. The inquiry form prepares a local preview; it does not contact a provider or transmit the entered details to a server. Form values are discarded when the profile closes.

Local fonts use the SIL Open Font License; notices are included in `public/fonts/`.

## Languages

English and Russian are available through the header control. [Open the Russian version](https://rgraper-web.github.io/service-directory-demo/ru/). The choice is kept in the page URL. Switching inside the app preserves the current form state. Translations are maintained in `src/ru.json`, and the standalone build includes both language routes.

[Документация на русском](README.ru.md)
