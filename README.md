# Kasi-Cart & Unity Logistics — Full-Stack Website

A dual-business full-stack web application built on Replit featuring:

- **Kasi-Cart**: An e-commerce platform for browsing, purchasing, and managing products
- **Unity Logistics & Delivery Services**: A delivery booking and tracking platform

---

## Features

### Kasi-Cart (E-Commerce)
- Product listing with search and category filtering
- Product detail pages
- Shopping cart with quantity management
- Checkout with shipping address
- Order history for registered users
- Admin dashboard: manage products (CRUD) and order statuses

### Unity Logistics (Delivery)
- Service booking form (standard / express / overnight / freight)
- Real-time delivery tracking by tracking code (public, no login needed)
- My Bookings page for registered users
- Contact page
- Admin dashboard: manage delivery statuses and view all users

### Shared Features
- User authentication (signup, login) with JWT
- Role-based access (user vs. admin)
- Responsive design for desktop and mobile
- Portal landing page linking to both businesses

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, Vite, TailwindCSS, Shadcn/ui, React Query, Framer Motion |
| Backend | Node.js, Express 5, TypeScript |
| Database | PostgreSQL (Replit built-in) with Drizzle ORM |
| Auth | JWT (jsonwebtoken), bcryptjs |
| API Design | OpenAPI 3.1, Orval codegen |

---

## Project Structure

```
artifacts/
  api-server/          # Express API server
    src/
      routes/          # auth, products, orders, deliveries, admin
      middlewares/     # JWT auth middleware
  main-site/           # React + Vite frontend
    src/
      pages/
        kasi/          # Kasi-Cart pages
        unity/         # Unity Logistics pages
        auth/          # Shared login/signup pages
      hooks/           # use-auth, use-cart context hooks
      components/      # Shared layout components

lib/
  api-spec/            # OpenAPI spec (openapi.yaml) + Orval config
  api-client-react/    # Generated React Query hooks
  api-zod/             # Generated Zod validation schemas
  db/                  # Drizzle ORM schema + database connection
```

---

## Running on Replit

The project is pre-configured for Replit. Just open the Repl and press **Run**.

Two workflows start automatically:
1. **API Server** — Express backend on `/api`
2. **Main Site** — React frontend at `/`

### Environment Variables (auto-provided by Replit)
- `DATABASE_URL` — PostgreSQL connection string
- `PORT` — Assigned automatically per service

### Optional: Set JWT Secret
By default a built-in secret is used. For production, set:
```
JWT_SECRET=your-very-long-random-secret
```

---

## Default Admin Account

| Field | Value |
|-------|-------|
| Email | `admin@kasicart.com` |
| Password | `admin123` |

Log in with these credentials to access both admin dashboards.

---

## Database Tables

| Table | Description |
|-------|-------------|
| `users` | All registered users with role (user/admin) |
| `products` | Kasi-Cart product catalogue |
| `orders` | Kasi-Cart orders with JSONB line items |
| `deliveries` | Unity Logistics bookings with tracking codes |

---

## API Endpoints

### Auth
| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/auth/signup` | Register new user |
| POST | `/api/auth/login` | Login |
| GET | `/api/auth/me` | Get current user (auth required) |

### Products (Kasi-Cart)
| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/products` | List products (search, category, pagination) |
| GET | `/api/products/:id` | Get product detail |
| POST | `/api/products` | Create product (admin only) |
| PUT | `/api/products/:id` | Update product (admin only) |
| DELETE | `/api/products/:id` | Delete product (admin only) |

### Orders (Kasi-Cart)
| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/orders` | Place order / checkout (auth required) |
| GET | `/api/orders` | My orders (auth required) |
| GET | `/api/orders/:id` | Order detail (auth required) |

### Deliveries (Unity Logistics)
| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/deliveries` | Book delivery (auth required) |
| GET | `/api/deliveries` | My bookings (auth required) |
| GET | `/api/deliveries/:id` | Booking detail (auth required) |
| GET | `/api/deliveries/track/:code` | Track delivery (public) |

### Admin
| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/admin/orders` | All orders (admin only) |
| PUT | `/api/admin/orders/:id/status` | Update order status |
| GET | `/api/admin/deliveries` | All deliveries (admin only) |
| PUT | `/api/admin/deliveries/:id/status` | Update delivery status |
| GET | `/api/admin/users` | All users (admin only) |

---

## Development

```bash
# Install all dependencies
pnpm install

# Push database schema
pnpm --filter @workspace/db run push

# Run API server in dev mode
pnpm --filter @workspace/api-server run dev

# Run frontend in dev mode
pnpm --filter @workspace/main-site run dev

# Regenerate API client after OpenAPI changes
pnpm --filter @workspace/api-spec run codegen
```
