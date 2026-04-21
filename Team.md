# 👥 Team

> OPOTIN was built by a five-person team at TAMK in close collaboration with the client stakeholder throughout the project.

---

**→ Navigation:** [Home](Home) · [Architecture](Architecture) · [Deployment](Deployment)

---

## The Team

### 🟢 Alexander Fedchin — Project Manager & Frontend Developer

Led overall project delivery while simultaneously building the client-side application. Responsible for sprint planning, task coordination, and the React chat UI — including the component architecture, session storage logic, WebSocket connection management, and Markdown rendering pipeline.

**Key contributions:**
- Project management — timeline, coordination, delivery
- `client/src/components/Chatbot.tsx` — core chat component
- Session persistence via `sessionStorage`
- Markdown rendering utility layer

---

### 🔵 Saveli Matjuhhin — Backend Developer

Designed and built the entire Node.js server from scratch. Owns the Direct Line proxy logic, the SQLite schema, and all REST endpoints — including the feedback API and admin-protected conversation storage routes.

**Key contributions:**
- `server/` — Express application, all endpoints
- Direct Line proxy — secure token exchange with Azure
- SQLite schema and database layer (`data/database.db`)
- Feedback API (`POST /feedback`, `GET /feedback`)
- Admin endpoint protection via `X-Admin-Token`

---

### 🟡 Dmitrii Evseev — Data Scrape & Client Communication

Gathered, cleaned, and structured the knowledge base data used to train the Copilot Studio agent with TAMK-specific information. Also served as the primary point of contact with the client throughout the project, translating domain requirements into technical specifications.

**Key contributions:**
- Knowledge base data collection and structuring
- Stakeholder communication with Elina Mustasilta
- Requirements gathering and feedback relay
- Data quality and coverage for student guidance topics

---

### 🟣 Kasun Kappettiyagoda — Copilot Integration & Documentation

Configured the Microsoft Copilot Studio agent with quickly interactive topics and instructions, upload and manage knowledge base data and tuned the bot's behavior for the student guidance context. Manages all weekly documentations and presentations. Create sprint review reports. Also authored the project's wiki.

**Key contributions:**
- Copilot Studio tuning and configuration
- Manage and integrate  bot knowledge base
- Weekly documentation and Sprint review reports
- Wiki documentation

---

### 🔴 Vasu Swarup Bhatnagar — Deployment & Configuration

Handled everything from the VM provisioning to the production deployment pipeline. Set up Nginx, configured PM2, provisioned Let's Encrypt SSL certificates, and built the GitHub Actions CI/CD workflow that deploys automatically on every push to `main`.

**Key contributions:**
- CSC Pouta VM setup — Ubuntu 22.04, networking, firewall
- Nginx configuration — reverse proxy, SSL termination
- PM2 process management and startup configuration
- GitHub Actions CI/CD pipeline
- Let's Encrypt SSL — initial setup and auto-renewal
- Environment variable and secrets management

---

## Client

### ⚪ Elina Mustasilta — Student Counsellor, TAMK

The project's client and domain expert. As a Student Counsellor at TAMK, Elina defined the requirements, provided expert knowledge on the types of questions students ask, reviewed the chatbot's answers throughout development, and gave feedback that shaped the final product.

**Role:** Requirements definition · Domain expertise · Quality review · User acceptance testing

---

## Responsibility Matrix

| Area | Owner |
|------|-------|
| Project coordination | Alexander Fedchin |
| Chat UI (React) | Alexander Fedchin |
| Express server & API | Saveli Matjuhhin |
| SQLite & data layer | Saveli Matjuhhin |
| Knowledge base data | Dmitrii Evseev |
| Client communication | Dmitrii Evseev |
| Copilot Studio agent | Kasun Kappettiyagoda |
| Documentation & wiki | Kasun Kappettiyagoda |
| VM & infrastructure | Vasu Swarup Bhatnagar |
| CI/CD pipeline | Vasu Swarup Bhatnagar |
| SSL & Nginx | Vasu Swarup Bhatnagar |
| Requirements & domain | Elina Mustasilta |

---

**→ Next:** [🏗️ Architecture](Architecture) · [🌍 Deployment](Deployment)

