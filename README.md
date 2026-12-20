# VYBE — Modern Menswear Storefront

A responsive React + TypeScript storefront based on the supplied ZIP. This project is configured with Vite, React Router, Tailwind CSS and a browser-local store context.

## Requirements
- Node.js 20.19+ (or a current supported LTS release)
- npm 10+

## Install and run
```bash
npm install
npm run dev
```
Open the local URL printed by Vite (normally http://localhost:5173).

## Production build
```bash
npm run typecheck
npm run build
npm run preview
```

## Included pages
- `/` — home, category discovery and featured products
- `/shop` — catalogue, category query, sorting, fit/colour/size/price and stock filters
- `/product/:slug` — gallery, size/colour selection, quantity, wishlist and add-to-bag
- `/wishlist` — saved products and add-to-bag
- `/cart` — quantity management, remove item and totals
- `/checkout` — address capture and local demo order creation
- `/login` — local demo sign-in/register
- `/account` — editable local profile and demo order history
- `/shipping`, `/returns`, `/about` — informational pages

## Current functionality and important limitations
- Cart, wishlist, profile, recently viewed products, addresses and demo orders are persisted in `localStorage`.
- Product catalogue is the supplied static TypeScript data in `src/data/products.ts`.
- Authentication is a browser-only demonstration. It does not validate credentials or create secure accounts.
- Checkout creates a local demo order only. UPI/card options are labels for demonstration; no payment is collected.
- There is no backend, database, live stock validation, email service, admin panel, shipment integration or production payment gateway in the supplied ZIP. Do not use this prototype to accept real customer orders or payments.
- Product and editorial images use remote Unsplash URLs and therefore require internet access.

## Project structure
```text
src/
  components/
    layout/SiteLayout.tsx
    ProductCard.tsx                 # supplied reusable product card
    ...                             # supplied UI components retained
  context/StoreContext.tsx          # local persistent cart/wishlist/account/order state
  data/products.ts                  # supplied catalogue
  lib/
    cart.ts                         # totals, coupon helpers and order IDs
    utils.ts                        # className utility
  pages/
    HomePage.tsx
    ShopPage.tsx
    ProductPage.tsx
    WishlistPage.tsx
    CartPage.tsx
    CheckoutPage.tsx
    AuthPage.tsx
    AccountPage.tsx
    InfoPage.tsx
  types/product.ts
  App.tsx
  main.tsx
  index.css
```

## Next production phase
Implement the supplied `docs/PHASE4-BACKEND-BLUEPRINT.md` against a real backend: database-backed catalogue/inventory, secure server sessions, email verification, RBAC, server-authoritative pricing, Razorpay signature verification and webhook idempotency, integration/E2E tests, monitoring and deployment. The blueprint is a plan, not an implemented backend.
