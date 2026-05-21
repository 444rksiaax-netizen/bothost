# BotHost — Self-Hosting Setup

## Requirements
- Node.js 24+
- pnpm (`npm install -g pnpm`)
- PostgreSQL database

## Environment Variables
Create a `.env` file in the root or export these in your shell:

```
DATABASE_URL=postgresql://user:password@host:5432/dbname

# Clerk auth keys (get from https://clerk.com — create a free app)
CLERK_SECRET_KEY=sk_...
CLERK_PUBLISHABLE_KEY=pk_...
VITE_CLERK_PUBLISHABLE_KEY=pk_...
```

## Setup Steps

```bash
# 1. Install dependencies
pnpm install

# 2. Push database schema
pnpm --filter @workspace/db run push

# 3. Start the API server (port 5000 by default)
PORT=5000 BASE_PATH=/api pnpm --filter @workspace/api-server run dev

# 4. In a second terminal, start the frontend
PORT=3000 BASE_PATH=/ pnpm --filter @workspace/bothost run dev
```

The frontend will be at http://localhost:3000
The API will be at http://localhost:5000/api

## Production Build

```bash
pnpm run build
```
