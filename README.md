# TownHall Marketplace

Premium templates & plugins marketplace for the TownHall app, built with Tailwind CSS v4
and the promotional TownHall website header/footer (navy `#0d1b2e`, blue `#2e7cc0`, amber `#f59e0b`, Poppins).

## Pages
- `index.html` — hero with narrated Marketplace explainer video (`assets/marketplace-explainer.mp4`, captions + transcript), search, Browse by Vertical dropdown, Premium Templates / Premium Plugins tabs, top-rated, and a section for each business vertical
- `shop.html` — full catalog with search / vertical / type filters and sorting
- `products/<slug>.html` — 54 product detail pages (3 templates + 3 plugins per vertical)
- `cart.html` — shopping cart (browser-local, `localStorage`)
- `seller.html` — template & plugin seller sign-up (70% revenue share, how selling works, application form; demo/static — saves in browser only)
- `checkout.html` — **demo checkout**: customer details, billing address (street, apartment/suite, city, state/province, ZIP/postal code, country, optional phone), and payment; validates the form and shows an order confirmation with the billing address.
  No real payment is processed and card details never leave the browser.

## Verticals
Cooperatives · Non-Profits · Credit Unions · Home Owner Associations · Local Governments ·
Healthcare · Education · Technology · Trade Associations

Product names, prices, ratings, reviews and sales counts are sample catalog data to replace
with real listings. Discount code `TOWNHALL10` takes 10% off in the cart.

## Deploy
Upload the whole folder to the web root (e.g. marketplace.townhall.software). Static HTML/CSS/JS —
no server code required. Promo links in the header/footer point to https://townhall.software.

## Rebuild CSS
`assets/tailwind.css` is precompiled. To rebuild after editing classes:
`npx @tailwindcss/cli -i css-input.css -o assets/tailwind.css --minify`

Images are compressed (progressive JPEG, metadata-stripped SVG logos) and preloaded on every page (`<link rel="preload" as="image">`, critical images `fetchpriority="high"`, the rest low priority).

Header: Marketplace (store icon) is in the navy top bar on one line; primary nav uses the promotional site's light-blue gradient. Hero uses the promotional blue grid background. Product-page breadcrumbs are white. Footer links to Become a Seller.
