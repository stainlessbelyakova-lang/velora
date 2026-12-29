# Velora — Modern Essentials

A responsive fashion e-commerce website with a curated collection of contemporary wardrobe essentials.

**Live website:** https://velora-wardrobe.netlify.app/

## Features

- Eight-product catalogue with category, size, price and search filters
- Price and name sorting, product detail views and size selection
- Persistent favourites and shopping bag with quantity controls
- Automatic subtotal and delivery calculations
- Accessible modal checkout and order confirmation preview
- Responsive HTML, CSS and JavaScript with local imagery and fonts

## Run locally

Open `dist/index.html` in your browser, or serve the folder:

```bash
cd dist
python3 -m http.server 8080
```

Open http://localhost:8080. No installation, build step or external runtime dependencies.

## Deployment and integration

Deploy the contents of `dist/` to any static hosting service. The shopping bag and favourites are stored in the browser. Checkout is a local interactive demonstration; no payment is processed, order transmitted or customer information stored. A production store would require inventory, fulfilment, payment and customer-management integrations.
