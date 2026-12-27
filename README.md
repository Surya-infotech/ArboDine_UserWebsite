# ArboDine User Website (`arbodine-userwebsite`)

Multi-tenant customer storefront web application for **ArboDine** restaurants (menu browsing, QR/online ordering, table reservations, loyalty rewards, gift cards, and cashback wallet), built with React 19, Vite, Material UI, and Firebase Cloud Messaging.

## Overview
- **Package:** `arbodine-userwebsite` (`v1.0.0`)
- **Production Domains:** `*.arbodine.com` (tenant storefronts)
- **Local Dev Host / Port:** Configured via `.env` (`arbodine.website`, port `3200`)

## Installation
```bash
npm install
```

## Environment Variables (`.env`)
- `VITE_BACKEND_URL` — Backend API base URL (`http://localhost:8081` or `https://backend.arbodine.com`)
- `VITE_HOST` / `VITE_PORT` — Storefront base host (`arbodine.website` or `arbodine.com`) and dev port (`3200`)
- `VITE_DEFAULT_LANGUAGE` — Default language (`English`)
- `VITE_CUSTOMERID_NAME` / `VITE_CUSTOMERTOKEN_NAME` — Customer session storage keys (`CUSTOMER_ID`, `arbodinecustomer_token`)
- `VITE_FIREBASE_VAPID_KEY` — Firebase Web Push VAPID public key (`arbordy-business-solutions`)

## Scripts
- `npm run dev` — Start Vite development server (proxies `/__api` to `VITE_BACKEND_URL`)
- `npm run build` — Build production bundle into `dist/`
- `npm run lint` — Run ESLint
- `npm test` — Run Vitest unit tests (`vitest run`)
- `npm run preview` — Preview production build locally
