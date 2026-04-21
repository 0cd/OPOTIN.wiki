# 🚀 Setup & Configuration

> Get all three services running locally in under five minutes.

---

**→ Navigation:** [Home](Home) · [Architecture](Architecture) · [API Reference](API-Reference) · [Deployment](Deployment)

---

## Prerequisites

- **Node.js 20 LTS** or later — [nodejs.org](https://nodejs.org)
- **npm 9+** (bundled with Node.js)
- A **Microsoft Copilot Studio** bot with a configured **Direct Line** channel

---

## Step 1 — Clone & install

```bash
git clone https://github.com/your-org/opotin.git
cd opotin

# Install root devDependencies (concurrently etc.)
npm install

# Install all three subprojects in one go
npm run install-all
```

Or install subprojects individually:
```bash
cd client && npm install
cd ../server && npm install
cd ../admin  && npm install
```

---

## Step 2 — Configure the server

The server requires a `.env` file. A template is provided:

```bash
cp server/env.TEMPLATE server/.env
```

Then open `server/.env` and fill in the values:

| Variable | Required | Description |
|----------|----------|-------------|
| `DIRECT_LINE_SECRET` | ✅ Yes | Secret key from the Azure Bot / Copilot Studio Direct Line channel settings |
| `ADMIN_TOKEN` | ✅ Yes | An arbitrary secret string — used to protect admin endpoints and the dashboard login |
| `PORT` | ❌ Optional | Port for the Express server. Defaults to `3000` |

> ⚠️ **Never commit `server/.env`.** It is already listed in `.gitignore`. For production secrets management, see [Deployment → Environment Variables](Deployment#environment-variables).

### How to find your Direct Line secret

1. Open [Azure Portal](https://portal.azure.com) → your Bot resource
2. Go to **Channels** → **Direct Line**
3. Copy either **Secret key** under the channel configuration

---

## Step 3 — Start all services

```bash
# From the repository root — starts client + server + admin
npm run dev
```

Or start services individually:

```bash
cd server && npm start          # API server only
cd client && npm run dev        # Chat UI only
cd admin  && npm run dev        # Admin dashboard only
```

**Default ports:**

| Service | URL |
|---------|-----|
| Chat UI | http://localhost:5173 |
| API Server | http://localhost:3000 |
| Admin Dashboard | http://localhost:5174 |

---

## Step 4 — Verify everything works

1. **Chat UI** → open `http://localhost:5173`. The bot should send a greeting within a few seconds. If it doesn't, check the server console for errors.

2. **Admin Dashboard** → open `http://localhost:5174`. Enter your `ADMIN_TOKEN` value in the login form. After login you should see the analytics dashboard (empty until conversations have been rated).

3. **API health check** → in a terminal:
   ```bash
   curl -X POST http://localhost:3000/conversation
   # Should return { "conversationId": "...", "token": "...", ... }
   ```

---

## Available Scripts

### Root
| Script | Description |
|--------|-------------|
| `npm run dev` | Start client + server + admin concurrently |
| `npm run install-all` | Run `npm install` in all three subprojects |

### Client (`cd client`)
| Script | Description |
|--------|-------------|
| `npm run dev` | Start Vite dev server on `:5173` |
| `npm run build` | Production build → `dist/` |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

### Server (`cd server`)
| Script | Description |
|--------|-------------|
| `npm start` | Start the Express server |

### Admin (`cd admin`)
| Script | Description |
|--------|-------------|
| `npm run dev` | Start Vite dev server on `:5174` |
| `npm run build` | Type-check and build → `dist/` |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

---

## Configuration Reference

### Client — `src/components/Chatbot.tsx`
The `SERVER_URL` constant controls which backend the client talks to. Change it if your server runs on a different port or host:

```typescript
const SERVER_URL = 'http://localhost:3000'; // default
```

### Client — `src/global.css`
Global CSS variables controlling the chat UI's visual theme.

### Admin — `vite.config.ts`
The Vite dev server proxies `/feedback` and `/conversations` to `http://localhost:3000`. Update the `proxy` target if your server runs on a different port.

---

**→ Next:** [🌍 Deployment](Deployment) · [🩺 Troubleshooting](Troubleshooting)

