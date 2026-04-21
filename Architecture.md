# 🏗️ Architecture

> **How OPOTIN works** - three independent apps communicating through a central Node.js proxy that keeps all Azure secrets off the browser.

---

**→ Navigation:** [Home](Home) · [Features](Features) · [API Reference](API-Reference) · [Setup](Setup-and-Configuration)

---

## System Overview

```
┌──────────────────┐       ┌──────────────────┐       ┌──────────────────────┐
│                  │       │                  │       │                      │
│     CLIENT       │─────▶│     SERVER       │──────▶│   COPILOT STUDIO     │
│  React + Vite    │  HTTPs│  Node.js Express │  API  │  Azure Direct Line   │
│     :5173        │  WS   │     :3000        │  WS   │                      │
│                  │◀─────│                  │◀──────│                      │
└──────────────────┘       └────────┬─────────┘       └──────────────────────┘
                                    │
                        ┌───────────┴──────────┐
                        │                      │
               ┌────────▼────────┐   ┌─────────▼───────┐
               │     ADMIN       │   │     SQLite DB    │
               │  React + Vite   │   │  database.db     │
               │     :5174       │   │  conversations   │
               │                 │   │  + feedback      │
               └─────────────────┘   └─────────────────┘
```

---

## Data Flow — Step by Step

A student message travels through the following stages:

| Step | What happens |
|------|-------------|
| **1** | Student opens the chat UI at `:5173` |
| **2** | Client `POST /conversation` → Server creates a Direct Line session |
| **3** | Server fetches a short-lived token from Azure (secret never leaves the server) |
| **4** | `conversationId` is stored in SQLite at `data/database.db` |
| **5** | Client opens a **WebSocket** to the Direct Line `streamUrl` |
| **6** | Student types a message — client `POST /conversation/:id` |
| **7** | Server forwards the message to Copilot Studio via Direct Line |
| **8** | Copilot Studio responds; activity streams over the WebSocket |
| **9** | Client renders the response with **Markdown support** |
| **10** | Student submits a 1–5 star rating via `POST /feedback/:id` |
| **11** | Admin dashboard reads analytics from `GET /feedback` and `GET /conversations` |

---

## Monorepo Structure

```
opotin/
├── client/                 # Chat UI
│   ├── public/             # Static assets, favicon
│   └── src/
│       ├── components/     # Chatbot component and UI pieces
│       ├── utils/          # Timestamp formatting, Markdown helpers
│       ├── types.ts        # Shared TypeScript types
│       ├── App.tsx         # Root component
│       └── main.tsx        # Entry point
│
├── server/                 # Express proxy + API
│   ├── data/               # SQLite database (auto-created)
│   ├── env.TEMPLATE        # Copy → .env
│   └── index.js            # Server entry point
│
├── admin/                  # Admin dashboard
│   └── src/
│       ├── components/
│       │   ├── AdminTokenForm.tsx      # Login form
│       │   ├── StatisticsDashboard.tsx # Overview tab
│       │   ├── ConversationsList.tsx   # Conversations tab
│       │   └── ConversationCard.tsx    # Single conversation
│       ├── context/
│       │   └── AdminTokenContext.tsx   # Token via sessionStorage
│       ├── App.tsx
│       └── types.ts
│
└── package.json            # Root scripts (concurrently, install-all)
```

---

## Security Model

The most important architectural decision is the **Direct Line proxy pattern**:

- ❌ **Without proxy** — `DIRECT_LINE_SECRET` would be exposed in the browser's network tab, allowing anyone to impersonate the bot or read conversations.
- ✅ **With proxy** — the secret lives only in `server/.env`. The browser receives only a short-lived, scoped **token** that expires and cannot be used to administer the bot service.

```
Browser                     Server                      Azure
  |                            |                           |
  |── POST /conversation ──────▶                           |
  |                            |── + DIRECT_LINE_SECRET ──▶|
  |                            |◀── token + streamUrl ─────|
  |◀── token + streamUrl ─────|                            |
  |                            |                            |
  |── WebSocket (token) ───────────────────────────────────▶
```

---

## Port Reference

| Service | Default Port | Override |
|---------|-------------|---------|
| Client (Vite dev) | `5173` | `vite.config.ts` → `server.port` |
| Server (Express) | `3000` | `PORT` in `server/.env` |
| Admin (Vite dev) | `5174` | `vite.config.ts` → `server.port` |

---

**→ Next:** [✨ Features](Features) · [🔌 API Reference](API-Reference)

