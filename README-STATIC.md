# 2 Cents Builds — static website

This project builds a client-only storefront from the verified `client/public/products.json` catalog.

## Build and preview

```sh
pnpm install
pnpm check
pnpm build
```

The deployable static site is written to `dist/public/`, including `404.html` (a copy of the built entry page) for static hosts such as GitHub Pages. Upload that directory to the host. Navigation uses hash-based routes (`/#/catalog`, `/#/product/mon-01`) so links and refreshes work without a server-side route rewrite. Relative asset paths allow hosting under a repository subpath such as `/2cb-website/`.

## Product data and admin

The initial 76-product catalog is bundled as `client/public/products.json`. The `/admin` page initializes a browser-local password on first visit and saves edits in that browser's `localStorage`; edits are not sent to a server and are not shared between browsers. Use the admin JSON export to back up or move updated data. If local data is cleared, the app loads the bundled catalog again.

Product prices are not published; enquiry labels use `ဈေးမေးရန်`. The Facebook Page URL is set in `client/src/pages/Home.tsx` to the shop's verified Page (https://www.facebook.com/2centsbuilds).
