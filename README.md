# Velox Market

Velox Market is a polished MVP for a digital template marketplace built with **Next.js 14**, **TypeScript**, **Tailwind CSS**, **shadcn/ui**, **Prisma** and **SQLite**.  It includes a full‑featured admin dashboard, catalogue browsing with filters, a shopping cart with a Monero payment stub and user authentication.  You can list and sell premium digital templates for web, mobile or dashboards, manage pricing and availability, and accept payments via Monero.

## Features

* **Authentication & Roles** – Users sign up and sign in using email and password via NextAuth’s credentials provider.  Roles (`USER` and `ADMIN`) determine access to admin routes.
* **Admin Dashboard** – Manage products and orders from a protected interface.  Create, edit or delete products, update order statuses and view basic analytics such as total orders, revenue and top selling items.
* **Catalogue & Product Pages** – Browse templates by category, search terms, price range and rating.  Each product page shows a gallery, badges, price, rating, description, reviews and related items.  Six seed categories, 24 seed templates and 12 seed reviews are provided via the Prisma seed.
* **Cart & Checkout** – Add items to a cart that persists in `localStorage`.  The checkout page creates an order record and displays a Monero testnet payment request.  Users mark orders as paid via an “I’ve paid” button.
* **Monero Stub Integration** – A route handler returns a static testnet address and amount for an order.  This clean separation makes it easy to plug in a real RPC/daemon later.
* **Dark/Light Themes** – Use `next-themes` to toggle between light and dark modes.  Colours are defined with CSS variables for primary, secondary and accent palettes.
* **Responsive UI** – Built with Tailwind CSS and shadcn/ui components.  Includes sticky header with transparent→blur on scroll, responsive navigation, product cards with lazy‐loaded images, ratings, badges and more.
* **RESTful API** – Next.js route handlers implement endpoints for authentication, products and orders.  Prisma manages data persistence and relations.

## Getting started

### Prerequisites

* [Node.js](https://nodejs.org/) (v18 or later)
* [pnpm](https://pnpm.io/) package manager (the project’s scripts assume `pnpm` but you can adapt to npm/yarn if needed)

### Installation

1. **Install dependencies**

   ```bash
   pnpm install
   ```

2. **Configure environment**

   Copy the provided `.env.example` to `.env` and customise values such as `NEXTAUTH_SECRET`.  The default `DATABASE_URL` uses a local SQLite file (`file:./dev.db`).

3. **Generate Prisma client and seed the database**

   ```bash
   pnpm prisma generate
   pnpm prisma db push
   pnpm prisma db seed
   ```

   This creates the SQLite database, applies the schema and inserts seed data (users, categories, products and reviews).

4. **Run the development server**

   ```bash
   pnpm dev
   ```

   Visit `http://localhost:3000` in your browser.  Sign in with the seeded admin account (`admin@example.com` / `password123`) to access the dashboard.

## Deploying to Vercel

1. Push the repository to GitHub (or your preferred Git host).
2. Sign in to [Vercel](https://vercel.com) and create a new project from your repository.
3. In the Vercel project settings, define the following environment variables:
   * `DATABASE_URL` – e.g. `file:./dev.db` for SQLite or your hosted database connection string.
   * `NEXTAUTH_SECRET` – a long random string used to encrypt session tokens.
   * `NEXTAUTH_URL` – your production URL (e.g. `https://your-domain.vercel.app`).
4. Ensure that the build command runs Prisma code generation; Vercel detects the `prisma generate` step automatically through the `dev` script.  If necessary, add a postinstall script.
5. Click **Deploy**.  Vercel will install dependencies using pnpm and build your Next.js app.
6. After the first deploy, run the seed script locally or via an admin route to populate the database.
7. Visit your deployed site and verify that authentication, admin dashboard, product browsing and checkout work as expected.
8. Use the theme toggle in the header to test dark/light modes.
9. Add items to the cart, refresh the page and confirm cart persistence.
10. Complete a checkout to test the Monero payment stub and order status updates.

## Development notes

* The project uses the **App Router** introduced in Next.js 14.  The `app` directory contains server components by default; client components are marked with `'use client'`.
* Prisma models live in `prisma/schema.prisma`.  Seeds are implemented in `prisma/seed.ts`.  The database lives in a file called `dev.db` by default.
* API routes are implemented using route handlers (`app/api/*`).  These handle filtering, searching, authentication and order management.
* The UI relies on Tailwind CSS and custom CSS variables defined in `app/globals.css`.  Feel free to adjust the colour palette to match your brand.

## License

This project is provided as a demonstration and has no specific licence.  Use it as a starting point for your own marketplace or learning purposes.