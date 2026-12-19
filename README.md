# Pen Design — bilingual stationery storefront

A responsive, minimalist storefront concept for Pen Design, built with plain HTML, CSS and JavaScript. No build step or framework required.

## Languages

- English and Arabic, with a visible language switch in the header.
- Arabic automatically switches the page to right-to-left (RTL); English uses left-to-right (LTR).
- The selected language is remembered in the visitor's browser.
- Product cards, navigation, newsletter, shopping bag, checkout and confirmation messages are translated.

## Preview locally

1. Download or clone this repository.
2. Open `index.html` in a modern browser. For best results, use a local static server (for example, VS Code Live Server).

## Included

- Brand palette from the supplied identity guide: `#7D3500`, `#FFE492`, `#FFE8BA`, `#F9F1E8`.
- Yeseva One and Almarai typography, with Almarai used for Arabic text.
- CSS-drawn notebook cover illustrations; the acorn notebook photograph has been removed from the storefront.
- Responsive product collection with category filters.
- Shopping bag with quantity controls and live totals.
- Checkout details form and demo order confirmation.
- Scroll reveal, floating hero artwork, ticker animation, and animated drawer/modal transitions.
- Reduced-motion accessibility support.

## Important: checkout is a front-end demo

The checkout currently validates customer details in the browser and displays a demo confirmation. It does **not** collect payment, store customer data, calculate real shipping, send orders, or connect to inventory. Before accepting real orders, connect a secure backend and a payment provider (such as Stripe or a locally supported payment gateway), configure shipping/tax rules, and add privacy/terms pages. Never put payment secret keys in front-end code.

## Edit products

Update the `products` object in `script.js` and the product cards in `index.html`. Prices are example OMR amounts. Replace them with your confirmed prices and product details.

## Publish with GitHub Pages

1. Create a new GitHub repository, for example `pen-design-store`.
2. Upload the contents of this folder to the repository root (`index.html`, `styles.css`, `script.js`, `assets/`, `README.md`).
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
5. GitHub will provide the public website URL after deployment completes.

## Brand assets

- `assets/brandmark.webp`: supplied brandmark.
- Notebook product photography is intentionally not used; the notebook covers are illustrated with CSS.
