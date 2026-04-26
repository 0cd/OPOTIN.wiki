# ⬡ OPOTIN - Student's Guide Chatbot

> **TAMK Student Guide Assistant** - A student-facing AI chatbot powered by Microsoft Copilot Studio, with a secure Node.js proxy and a feedback analytics dashboard.

---

## 🌐 Live

| Service | URL |
|---------|-----|
| 💬 Chatbot | [opotin.ddnsking.com](https://opotin.ddnsking.com) |
| 📊 Admin Dashboard | [opotin-admin.duckdns.org](https://opotin-admin.duckdns.org) |

---

## 🗺️ Wiki Navigation

| Page | What's inside |
|------|---------------|
| 🏗️ [Architecture](Architecture) | System design, data flow, monorepo structure |
| ✨ [Features](Features) | All key highlights across client, server, and admin |
| 🔌 [API Reference](API) | Endpoints, methods, authentication, request/response formats |
| 🤖 [Copilot Agent Configuration](Copilot-Agent-Configuration) | AI agent setup, knowledge base mapping, response rules |
| 🚀 [Setup & Configuration](Setup) | Install, configure, and run locally in simple steps |
| 🛠️ [Tech Stack](Tech-Stack) | Technologies used and their roles |
| 🌍 [Deployment](Deployment) | Production infrastructure, CI/CD, and commands |
| 👥 [Team](Team) | Team members and responsibilities |
| 🩺 [Troubleshooting](Troubleshooting) | Common issues and fixes |


---

## 📁 Project Structure

```
opotin/
├── client/       # React + Vite chat UI          → :5173
├── server/       # Node.js Express proxy + API   → :3000
├── admin/        # React + Vite dashboard        → :5174
└── package.json  # Root scripts (concurrently)
```

Each subproject is independently deployable with its own `package.json`, dev server, and scripts.

---

## ⚡ Quick Start

```bash
# 1. Install everything
npm install && npm run install-all

# 2. Configure the server
cp server/env.TEMPLATE server/.env
# → edit server/.env with your DIRECT_LINE_SECRET and ADMIN_TOKEN

# 3. Run all three services
npm run dev
# Client  → http://localhost:5173
# Server  → http://localhost:3000
# Admin   → http://localhost:5174
```

---

## 🏷️ Tech at a Glance

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

---

*Built for quick operational visibility into OPOTIN chatbot quality - TAMK, Finland.*
