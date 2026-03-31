# Local Bakery Web App

## Overview

A full-stack bakery ordering web application built as an MVP for local bakery businesses. Designed to be easily duplicated and customized for multiple clients.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **Frontend**: React + Vite + Tailwind CSS + shadcn/ui
- **Routing**: Wouter
- **Backend API**: Express 5 (artifacts/api-server)
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (zod/v4), drizzle-zod
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild

## Structure

```text
artifacts-monorepo/
├── artifacts/
│   ├── bakery/              # React + Vite frontend (bakery web app)
│   └── api-server/          # Express API server
├── lib/
│   ├── api-spec/            # OpenAPI spec + Orval codegen config
│   ├── api-client-react/    # Generated React Query hooks
│   ├── api-zod/             # Generated Zod schemas from OpenAPI
│   └── db/                  # Drizzle ORM schema + DB connection
└── scripts/                 # Utility scripts
```

## Bakery App Pages

- `/` — Home: Hero section, bakery description, CTA
- `/menu` — Menu: Browse products by category, add to cart
- `/cart` — Cart: Review items, checkout with Cash on Delivery
- `/contact` — Contact: Phone, address, opening hours, Google Maps
- `/admin` — Admin login + dashboard (password protected via store.adminPassword)
- `/admin/products` — Product CRUD (add/edit/delete)
- `/admin/orders` — View and update order status
- `/admin/store` — Edit bakery info (name, contact, hours, map)

## Database Schema

### categories
- id, name, slug, created_at

### products
- id, name, description, price (numeric), image_url, category_id (FK), available, created_at

### orders
- id, customer_name, customer_phone, customer_address, notes, status, total (numeric), items (JSONB array), created_at

### store
- id, name, description, logo_url, phone, email, address, map_embed_url, opening_hours, admin_password

## API Endpoints

- GET/POST `/api/categories`
- PUT/DELETE `/api/categories/:id`
- GET/POST `/api/products` (supports ?categoryId=&available= filters)
- GET/PUT/DELETE `/api/products/:id`
- GET/POST `/api/orders` (supports ?status= filter)
- GET/PATCH `/api/orders/:id`
- GET/PUT `/api/store`
- GET `/api/dashboard/summary`

## Default Login

Admin password: `admin123` (changeable in Admin > Store Settings)

## Customizing for a New Client

1. Edit store seeding defaults in `artifacts/api-server/src/routes/store.ts` (getOrCreateStore function)
2. Seed new product/category data in the database
3. Update bakery name, description, address, phone in Admin > Store Settings
4. Update map embed URL in Admin > Store Settings
5. Deploy to Vercel/Netlify (static frontend) + any Node.js host for the API

## Deploying

### Frontend (Vercel/Netlify)
- Build: `pnpm --filter @workspace/bakery run build`
- Output: `artifacts/bakery/dist/public`

### API Server
- Build: `pnpm --filter @workspace/api-server run build`
- Start: `pnpm --filter @workspace/api-server run start`
- Requires: `DATABASE_URL`, `PORT` environment variables

## TypeScript

- Run `pnpm run typecheck` from root for full type check
- Run `pnpm --filter @workspace/api-spec run codegen` after OpenAPI spec changes
