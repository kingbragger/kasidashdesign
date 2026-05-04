# Workspace

## Overview

Full-stack dual-business platform featuring:
- **KasiDash**: All-in-one local commerce platform — food delivery, clothing store (coming soon), gadget store (coming soon), driver job applications, vendor registration, and vendor applications
- **Unity Logistics & Delivery Services**: Parcel delivery booking and tracking platform

Both businesses share a single React frontend and Express backend with a PostgreSQL database.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **Frontend**: React 18, Vite, TailwindCSS, Shadcn/ui, React Query, Framer Motion, react-hook-form
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Auth**: JWT (jsonwebtoken) + bcryptjs
- **File storage**: Replit Object Storage (GCS-backed), `@workspace/object-storage-web` for client uploads
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Structure

```text
artifacts-monorepo/
├── artifacts/
│   ├── api-server/         # Express API server
│   │   └── src/
│   │       ├── routes/     # auth, restaurants, orders, driver_applications, deliveries, admin
│   │       └── middlewares/# JWT auth middleware
│   └── main-site/          # React + Vite frontend
│       └── src/
│           ├── pages/
│           │   ├── kasi/   # Kasi-Cart pages:
│           │   │           #   Home (restaurant listings + search + cuisine filters)
│           │   │           #   RestaurantMenu (menu items, cart sidebar)
│           │   │           #   Cart, Checkout, Orders
│           │   │           #   RestaurantRegister (login-gated)
│           │   │           #   DriverApply (public job application form)
│           │   │           #   Admin (restaurants, orders, driver apps, users)
│           │   ├── unity/  # Unity Logistics pages (Home, Book, Track, Bookings, Admin, Contact)
│           │   └── auth/   # Shared Login/Signup
│           ├── hooks/      # use-auth.tsx, use-cart.tsx (food-delivery cart with restaurantId)
│           └── components/ # Navbar, Footer
├── lib/
│   ├── api-spec/           # OpenAPI spec + Orval codegen config
│   ├── api-client-react/   # Generated React Query hooks (dist/ must be rebuilt after codegen)
│   ├── api-zod/            # Generated Zod schemas from OpenAPI
│   └── db/                 # Drizzle ORM schema + DB connection
│       └── src/schema/
│           ├── users.ts          # Users table
│           ├── restaurants.ts    # Restaurants table (userId FK, isApproved)
│           ├── menu_items.ts     # Menu items table (restaurantId FK, price, category)
│           ├── orders.ts         # Food orders table (userId+restaurantId FK, JSONB items, status)
│           ├── driver_applications.ts # Driver job applications table
│           └── deliveries.ts     # Unity Logistics deliveries (tracking code, status)
└── README.md
```

## Default Admin Account

- **Email**: admin@kasicart.com
- **Password**: admin123

## Seeded Sample Data

- 6 approved restaurants: Mama's Kitchen, Spice Route, The Burger Joint, Sushi Yoshi, Pizza Palazzo, Nando's Style Peri-Peri
- 24 menu items across all 6 restaurants

## API Routes

### Auth
- `POST /api/auth/signup` — Register
- `POST /api/auth/login` — Login
- `GET /api/auth/me` — Current user (auth required)

### Kasi-Cart (Food Delivery)
- `GET /api/restaurants` — List approved restaurants (supports ?search, ?cuisineType, ?page, ?limit)
- `POST /api/restaurants` — Register a new restaurant (auth required, sets isApproved=false)
- `GET /api/restaurants/:id` — Restaurant detail with menu items
- `GET /api/restaurants/:id/menu` — Menu items (supports ?category filter)
- `POST /api/restaurants/:id/menu` — Add menu item (restaurant owner or admin)
- `PUT /api/restaurants/:id/menu/:itemId` — Update menu item
- `DELETE /api/restaurants/:id/menu/:itemId` — Delete menu item
- `GET /api/orders` — List user's food orders (auth required)
- `POST /api/orders` — Place food order (requires restaurantId, items[], deliveryAddress)
- `GET /api/orders/:id` — Order detail
- `POST /api/driver-applications` — Submit driver job application (public, no auth)

### Unity Logistics
- `GET /api/deliveries` — List user deliveries (auth required)
- `POST /api/deliveries` — Book a parcel delivery (auth required)
- `GET /api/deliveries/:id` — Delivery detail
- `GET /api/deliveries/track/:code` — Public parcel tracking

### Admin (admin role required)
- `GET /api/admin/restaurants` — All restaurants (including unapproved)
- `PUT /api/admin/restaurants/:id/approve` — Approve/reject restaurant (`{isApproved: bool}`)
- `GET /api/admin/orders` — All food orders
- `PUT /api/admin/orders/:id/status` — Update order status (pending/confirmed/preparing/out_for_delivery/delivered/cancelled)
- `GET /api/admin/deliveries` — All Unity deliveries
- `PUT /api/admin/deliveries/:id/status` — Update delivery status
- `GET /api/admin/driver-applications` — All driver applications
- `PUT /api/admin/driver-applications/:id/status` — Approve/reject driver application
- `GET /api/admin/users` — All users

## Cart Context

`use-cart.tsx` stores food cart items tied to a single restaurant:
- `restaurantId`, `restaurantName` — current restaurant in cart
- `items` — CartItem[] (menuItemId, name, price, quantity, imageUrl)
- `addItem(item, restaurantId, restaurantName, quantity?)` — prompts to clear if switching restaurants

## TypeScript & Composite Projects

Every package extends `tsconfig.base.json`. After running codegen:
1. Run `cd lib/api-client-react && ../../node_modules/.bin/tsc -p tsconfig.json` to rebuild declarations
2. Or run `pnpm run typecheck` from root

## Development Commands

```bash
pnpm --filter @workspace/db run push          # Push DB schema
pnpm --filter @workspace/api-server run dev   # Run API server
pnpm --filter @workspace/main-site run dev    # Run frontend
pnpm --filter @workspace/api-spec run codegen # Regenerate API client (then rebuild api-client-react)
```
