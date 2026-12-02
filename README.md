# 🛸 Rick and Morty Explorer

**Browse characters, episodes and locations from the Rick and Morty GraphQL API through filterable, paginated tables. Next.js 13 App Router, React 18, TypeScript, Apollo Client and SCSS in ITCSS layers.**
Built as a technical challenge over two days, kept as a reference for how I wire Apollo into the App Router and keep list screens generic.

🔗 **Live:** https://challange-rickyandmorty.vercel.app

[![Next.js](https://img.shields.io/badge/Next.js-13.5-000000?logo=nextdotjs&logoColor=white)](https://nextjs.org)
[![Apollo Client](https://img.shields.io/badge/Apollo_Client-3.8-311C87?logo=apollographql&logoColor=white)](https://www.apollographql.com/docs/react/)
[![License](https://img.shields.io/github/license/hebertpaziam/rick-and-morty-explorer)](LICENSE)

---

## ✨ What it does

1. **`/`** → redirects to `/characters`.
2. **`/characters`, `/episodes`, `/locations`** → a table per entity with a text filter under each searchable column (name, species, gender and status for characters; name, air date and episode code for episodes; name, type and dimension for locations). Typing is debounced for one second and filtering happens server-side through GraphQL variables. Pagination sits above and below the table with first, previous, a window of numbered pages, next and last. Clicking a row opens the entity.
3. **`/characters/[id]`** → a flip card. The front shows the picture, status, species, type, gender, and the current location and origin with their dimension and type, both linked. "See Episodes" flips the card to a table of every episode the character appears in. Previous and next arrows walk through character ids without going back to the list.
4. **`/episodes/[id]`** and **`/locations/[id]`** → routed, but the pages are still empty stubs. The queries for them already exist in `src/queries`.

All data comes from the public [Rick and Morty GraphQL endpoint](https://rickandmortyapi.com/graphql).

---

## 🧠 Design decisions

**GraphQL only, one document per operation.** The challenge listed GraphQL as preferable, so the app never touches the REST API. `src/queries` holds six `gql` documents (list and by-id for each entity) behind a barrel file, each selecting only the fields its screen renders. The character query pulls `location`, `origin` and `episode` in one round trip, which is what lets the card and its episode table render from a single response.

**Filtering and pagination are query variables, not client-side state.** List queries are declared as `($page: Int!, $filter: FilterCharacter!)` (and the episode and location equivalents). Each page keeps a single `IList` object holding `info.current` and `info.filter`; the table reports changes back and the page calls `refetch` with the new variables. Changing a filter resets `current` to 1. Because the page calls `refetch` explicitly, every page or filter change goes to the network; the `InMemoryCache` normalises the responses but is not used to skip requests.

**One generic `DataTable`, three pages.** The pages differ only in the query, the entity name and a column array of `{ key, label, searchable }`. `DataTable` owns the rest: headers with one input per column (disabled for non-searchable columns such as `id` and while loading), the one-second debounce, a spinner row during loading, a "Data Not Found" row, and row click navigation to `/${entity}/${id}`. Adding a fourth entity is a new query plus a column array.

**Pagination as a sliding window.** `Pagination` derives a seven-slot window around the current page from `info.pages`, clamped at both ends, and disables first/previous and next/last from the API's own `prev` and `next` values. The same component runs in `showOnlyNav` mode on the character page, where previous and next are simply `id - 1` and `id + 1`, so the details screen is browsable on its own.

**Apollo provider as the client boundary.** `ApolloWrapper` is a `"use client"` component that wraps the root layout with `ApolloProvider`, so the layout and the redirecting home page remain server components while the data pages opt in with `"use client"` and `useQuery`. The client is named and versioned from `npm_package_name` and `npm_package_version`. The trade-off is explicit: the lists render on the client; there is no server-side data fetching.

**A typed API surface.** Interfaces for character, episode, location, pagination info and the shared list shape, with `Pick<ICharacter, ...>` for the nested residents and episode casts, and enums for character gender and status. `IList` is the contract shared by the pages, `DataTable` and `Pagination`.

**A CSS-only flip card.** The character card is a 3D flip (`perspective`, `transform-style: preserve-3d`, `rotateY(180deg)`, `backface-visibility: hidden`) driven by one `flipped` boolean, with the profile on the front and the episode table on the back. Remote images go through `next/image`, and `next.config.js` restricts `remotePatterns` to `rickandmortyapi.com`.

**Styling.** No UI library. Global SCSS is organised in ITCSS layers (`settings → tools → generic → base`): colour scales as CSS custom properties mirrored into SCSS variables, a mobile mixin, `normalize.css` plus the "Get Schwifty" title font, then element defaults including table styling. Each component imports its own `.scss` file, and the body font is Inter via `next/font/google`.

---

## 🧪 Quality

- **No automated tests.** The challenge marked unit tests as mandatory and E2E as a differential; neither was delivered in the time I spent on it. Components take plain props and queries are standalone modules, so the code is testable, but it is not tested.
- **Linting** with `next lint` (`next/core-web-vitals`). No CI, no Prettier, no git hooks.
- **Known gaps:** `/episodes/[id]` and `/locations/[id]` render nothing; `error` from `useQuery` is destructured but never shown to the user; `next`, `react`, `react-dom` and `typescript` are declared as `latest` in `package.json`, with the lockfile resolving to Next 13.5.3, React 18.2.0 and TypeScript 5.2.2.

```bash
npm run lint
```

---

## 🚀 Getting started

Requires **Node.js 16.14 or newer** (the `engines` range of the locked Next.js 13.5.3). There is no `.nvmrc`.

```bash
git clone https://github.com/hebertpaziam/rick-and-morty-explorer.git
cd rick-and-morty-explorer
npm install
npm run dev         # http://localhost:3000
```

Production build:

```bash
npm run build
npm start
```

The GraphQL endpoint is hard-coded in `src/components/apollo-wrapper`; no environment variables are needed.

---

## 🗂️ Project structure

```
src/
├── app/            # App Router: layout, redirecting home, characters|episodes|locations with [id]
├── components/     # apollo-wrapper, data-table, pagination, card, spinner (each with its own .scss)
├── queries/        # six gql documents + barrel
├── interfaces/     # character, episode, location, info, list
├── enums/          # character-gender, character-status
└── styles/         # ITCSS: 1-settings, 2-tools, 3-generic, 4-base, main
public/fonts/       # get_schwifty.ttf
```

---

## 📋 Origin

This project started as a take-home technical challenge. The original requirements are kept in [CHALLENGE.md](CHALLENGE.md). The list, filter, pagination and details flow and the GraphQL preference are covered, and episodes and locations were added beyond the brief; the mandatory unit tests were not written.

## 📄 License

[MIT](LICENSE)
