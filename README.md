# CeylonHosting

E-commerce platform for game servers, mods, and technical services.

## Prerequisites

- Node.js 20 or later
- npm
- Supabase project (PostgreSQL & Storage)

## Getting Started

1. Install dependencies:

```bash
npm install
```

2. Create environment file:

```bash
cp .env.example .env.local
```

Fill in the required environment variables in `.env.local` (including Supabase credentials).

3. Set up Supabase Database:

Run the SQL script located in `supabase/schema.sql` in your Supabase SQL Editor.

4. Start development server:

```bash
npm run dev
```

The app will be available at http://localhost:4000.

## Scripts

- `npm run dev` - Run development server on port 4000
- `npm run build` - Build production bundle
- `npm run start` - Run production server on port 4000
- `npm run lint` - Run ESLint
- `npm run format` - Format files with Prettier

## Nginx reverse proxy

`nginx/ceylonhosting.conf` proxies `ceylonhosting.tech` to the app on port 4000 and
`realtime.ceylonhosting.tech` to the realtime service on port 4001, including WebSocket upgrades.
This initial config uses HTTP only. After certificates are issued, Certbot can add the HTTPS
listeners and redirects.

Copy the config into Nginx's `sites-available`, enable it in `sites-enabled`, then validate and
reload Nginx with `nginx -t && systemctl reload nginx`.

## Tech Stack

- Next.js (App Router, Turbopack)
- React
- TypeScript
- Supabase (PostgreSQL & Storage)
