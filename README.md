# CART3R SHOP API

Node.js + Express + SQLite backend for WhatDon Shop.

## Local run
1. Install Node.js 20+.
2. Copy `.env.example` to `.env`.
3. Set a long random `ADMIN_API_KEY`.
4. Run `npm install` then `npm start`.
5. Open `http://localhost:3000/health`.

## Deploy
Push this repository to GitHub, then create a Web Service on Render and connect the repository.
Use `npm install` as build command and `npm start` as start command.
For persistent SQLite storage, use a paid Render disk (the included `render.yaml` requests a Starter service and disk).
Set `ADMIN_API_KEY` as a secret environment variable. Never put it in browser code.
Set `CORS_ORIGIN` to the exact shop website origin.

## API
- `GET /health`
- `GET /api/products?q=search`
- `GET /api/products/:id`
- `POST /api/cart/quote` body: `{"items":[{"productId":1,"quantity":1}]}`
- `POST /api/orders` body: `{"customerName":"Name","contact":"Contact","items":[{"productId":1,"quantity":1}]}`
- `GET /api/orders/:id` (demo lookup; protect with customer auth/order token before public launch)
- Admin endpoints require `x-admin-key`:
  - `GET /api/admin/orders`
  - `POST /api/admin/products`
  - `PATCH /api/admin/products/:id`
  - `DELETE /api/admin/products/:id`
  - `PATCH /api/admin/orders/:id/status`

No payment processing or customer account system is included. Do not collect game passwords or payment-card details.
