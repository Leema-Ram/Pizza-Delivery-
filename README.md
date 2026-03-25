# Pizza Delivery App

A full-stack pizza ordering application built with React, TanStack Router, TanStack Query, and a Fastify API backed by SQLite. Based on the [Complete Intro to React v9](https://github.com/btholt/citr-v9-project) course by Brian Holt.

## Project Structure

```
├── pizza-client-app/   # React frontend (Vite + TanStack Router + TanStack Query)
├── pizza-server-app/   # Fastify API server with SQLite database
└── .devcontainer/      # GitHub Codespaces / Dev Container configuration
```

## Running in GitHub Codespaces

1. Click **Code** → **Codespaces** → **Create codespace on main**
2. Wait for the container to build and dependencies to install automatically
3. In the terminal, start the API server:
   ```bash
   cd pizza-server-app && npm run dev
   ```
4. In a new terminal, start the client app:
   ```bash
   cd pizza-client-app && npm run dev
   ```
5. The browser will automatically open to the client app (port 5173)

## Running Locally

### Prerequisites
- Node.js 18+

### Setup

Install dependencies for both apps:
```bash
npm run install:all
```

### Start the API server
```bash
npm run dev:server
# Server runs on http://localhost:3000
```

### Start the client app
```bash
npm run dev:client
# Client runs on http://localhost:5173
```

## Available Scripts

From the root directory:
- `npm run install:all` — Install dependencies for both apps
- `npm run dev:server` — Start the API server in watch mode
- `npm run dev:client` — Start the Vite dev server
- `npm run start:server` — Start the API server (production)
- `npm run build:client` — Build the client app for production

## Features

- Browse pizza menu
- Order pizzas (select type and size)
- View cart and checkout
- View past orders
- Contact form
- Pizza of the Day