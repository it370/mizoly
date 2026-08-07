# Marketly

A zero-build, mobile-friendly marketplace prototype for product ads and direct seller connections.

## Run locally

Open `index.html` directly in a browser, or serve the folder with any static server. No installation or build step is required.

## Deploy

Upload `index.html`, `styles.css`, and `app.js` to any static host (Cloudflare Pages, Netlify, Vercel, GitHub Pages, or a standard web host).

## Included prototype flows

- Search and category / listing-type filters
- “Buy online” listings with a persistent local cart
- “Contact seller” listings with a seller-contact handoff placeholder
- Saved listings persisted in the browser
- Seller listing-draft form
- Payment-first checkout with a downloadable QR placeholder and manual follow-up

The data is currently held in `app.js`; replacing that array with an API is the natural next integration step.

## Before accepting payments

Replace `payment-qr.svg` and the displayed UPI ID in `index.html` with the business’s real payment details. The checkout intentionally does not verify payments; it only collects the buyer’s acknowledgement before staff manually confirm or cancel the order.
