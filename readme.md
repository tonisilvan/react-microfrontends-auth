# React Microfrontends Auth 🚀

A microfrontends architecture built with **React + Vite + Module Federation**, featuring a central **Authentication Shell** and two independent micro-apps — **Products** and **Orders** — consuming a shared **Apollo Client** connected to a GraphQL API.

This project demonstrates **modern frontend modularization**: independent builds, shared runtime, and a unified authentication layer.

---

## ⚙️ Architecture Overview

```
microfrontends/
├─ apps/
│  ├─ shell/          # Authentication container (Auth + Router + Apollo Client)
│  ├─ products/       # Microfrontend: Products CRUD via GraphQL
│  └─ orders/         # Microfrontend: Orders management (mutations, optimistic UI)
├─ packages/
│  ├─ ui/             # Shared UI components (optional)
│  └─ types/          # Shared TypeScript types
└─ docker/
   ├─ docker-compose.yml   # Local orchestration (Shell + Products + Orders + API + Proxy)
   └─ nginx.conf           # Reverse proxy config
```

---

## 🧩 Tech Stack

| Layer | Technology |
|-------|-------------|
| Frontend Framework | React 18 + Vite |
| Microfrontends | Module Federation via `@originjs/vite-plugin-federation` |
| Routing | React Router v6 |
| State / Auth | React Context + Hooks (custom) |
| GraphQL Client | Apollo Client |
| Backend | Node (Apollo Server) + Prisma + PostgreSQL *(reused from your existing GraphQL API)* |
| Containerization | Docker / Docker Compose |
| Package Management | pnpm workspaces |
| Testing | Vitest + React Testing Library |
| Deployment (future) | Kubernetes (Ingress per micro-app) |

---

## 🧱 Modules Description

### 🟩 Shell (Auth Container)
- Handles user authentication (`/login`, `/register`, `/logout`)
- Maintains session and refresh token logic
- Exposes:
    - `AuthProvider` / `useAuth()` hook
    - `ApolloProvider` with preconfigured client
- Hosts routes for remote MFEs via Module Federation
- Manages shared dependencies (`react`, `react-dom`, `@apollo/client`)

### 🟦 Products MFE
- Standalone React app exposing routes under `/products/*`
- Consumes the shell’s Apollo Client (singleton shared module)
- Displays list, details, and CRUD actions using GraphQL queries/mutations

### 🟨 Orders MFE
- Exposes `/orders/*`
- Performs GraphQL mutations with **optimistic UI updates**
- Shares authentication and Apollo client context from the shell

---

## 🔗 Shared Modules

- `react`, `react-dom`
- `@apollo/client`
- `react-router-dom`
- Optional: `zustand`, `react-hook-form`, `date-fns`

Configured as singletons in all MFEs to ensure one instance at runtime.

---

## 🚀 Local Development

### 1️⃣ Clone and install
```bash
git clone https://github.com/tonisilvan/react-microfrontends-auth.git
cd react-microfrontends-auth
pnpm install
```

### 2️⃣ Start each app
```bash
# In separate terminals
pnpm --filter shell dev
pnpm --filter products dev
pnpm --filter orders dev
```

### 3️⃣ Run backend (GraphQL API)
Reuse your existing `graphql-fullstack` project:
```bash
cd ../graphql-fullstack
pnpm dev
# API → http://localhost:4000/graphql
```

### 4️⃣ Open the shell
Visit:
```
http://localhost:5173
```
- `/login` → authentication
- `/products` → remote app
- `/orders` → remote app

---

## 🧰 Docker Setup (Optional)

```bash
cd docker
docker compose up --build
```

- Shell → http://localhost:8080
- Products → http://localhost:8081
- Orders → http://localhost:8082
- API → http://localhost:4000/graphql

---

## 🧪 Testing

Each app includes a minimal testing setup:
```bash
pnpm --filter shell test
pnpm --filter products test
pnpm --filter orders test
```

- Unit & component tests with **Vitest + React Testing Library**
- End-to-end (optional) → Playwright or Cypress

---

## 🧠 Learning Focus

This project is designed not only to run, but to **teach**:
- How to isolate micro-apps with independent lifecycles.
- How to share auth and network layers safely.
- How to integrate GraphQL in a multi-repo context.
- How to deploy microfrontends modularly.

---

## 📜 Roadmap

- [ ] Add centralized design system (`@tonisilvan/ui`)
- [ ] Add CI/CD pipeline (GitHub Actions → Docker Hub)
- [ ] Implement role-based routing (AuthZ)
- [ ] Kubernetes manifests for shell + MFEs + API
- [ ] Add performance monitoring (Sentry + Web Vitals)

---

## 🧭 Repository Description

> **React microfrontends architecture with an authentication shell and two remote apps (Products & Orders) using Module Federation and Apollo GraphQL.**

---

## 📝 License

MIT © Toni Silván
