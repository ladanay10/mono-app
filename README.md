# mono-app

The web app for a profit tracker I built for a small flower studio. The owner adds flowers with a purchase price and a sale price, puts bouquets together and watches the profit change as each flower goes in. The dashboard shows income, costs and profit by month.

The API lives in [mono-app-api](https://github.com/ladanay10/mono-app-api).

![Dashboard with six months of demo data](docs/screenshots/dashboard.webp)

*All screenshots show made-up data from the API's `npm run seed:demo`. The interface is in Ukrainian, like the studio that uses it.*

## What it does

- **Dashboard.** Profit, revenue, cash received and unpaid amounts for any period. Revenue and profit by month, where the money went, the average bouquet and the flowers that earn the most.
- **Bouquet builder.** Add flowers from the catalog or a one-off flower bought at the market, change quantities, and see cost, revenue and margin for every line and for the whole bouquet. Then confirm it, sell it with a date and the amount received, clone it or save it as a template.
- **Catalog.** Flowers, greenery, packaging and materials, each with both prices and the margin per piece.
- **Expenses.** Rent, utilities, ads and other overhead, which the dashboard takes off the profit.
- **Phone.** Its own layout with a bottom navigation bar, and it installs to the home screen as a PWA.

| Bouquet builder | Bouquets |
| --- | --- |
| ![Bouquet builder with five flowers and the profit split](docs/screenshots/bouquet.webp) | ![Bouquet list with statuses, margins and sale dates](docs/screenshots/bouquets.webp) |

| Catalog | On a phone |
| --- | --- |
| ![Catalog with purchase price, sale price and margin](docs/screenshots/catalog.webp) | <img src="docs/screenshots/mobile-bouquet.webp" alt="Bouquet builder on a phone" width="49%"> <img src="docs/screenshots/mobile-bouquets.webp" alt="Bouquet list on a phone" width="49%"> |

## Stack

Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4 and ECharts. The app signs in against the API and keeps the JWT in `localStorage`. Any 401 sends you back to the sign-in page.

## Run it locally

Start [the API](https://github.com/ladanay10/mono-app-api#run-it-locally) first. Its demo seed gives you data to look at.

```bash
pnpm install
cp .env.example .env.local   # NEXT_PUBLIC_API_URL, http://localhost:3000/api by default
pnpm dev                     # http://localhost:3001
```

The API's `CORS_ORIGIN` must include `http://localhost:3001`, which is the default in its `.env.example`.

```bash
pnpm lint
pnpm typecheck
pnpm build
```

GitHub Actions runs all three on every push and pull request.

## Project layout

```
app/
  login/               sign-in
  (app)/               signed-in pages, with the sidebar and the bottom bar
    dashboard/
    catalog/
    bouquets/          list and templates
    bouquets/[id]/     the builder and its dialogs
    expenses/
components/            charts, date picker, select, modal, toasts, ui/ kit
lib/                   API client, auth, hooks, money and date formatting, labels
public/sw.js           service worker: network first, cache when offline
```

## Deploy

The app runs on Vercel, which builds `main` on every push. Set `NEXT_PUBLIC_API_URL` to the deployed API, and add the app's URL to the API's `CORS_ORIGIN`.
