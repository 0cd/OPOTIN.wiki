# Architecture

## Overview

OPOTIN is a monorepo system with three independent applications connected through a central Node.js proxy server.

The architecture ensures that sensitive credentials remain server-side.

---

## Components

### Client
- React + Vite
- Port: 5173
- Provides chat UI

### Server
- Node.js + Express
- Port: 3000
- Handles API + token management

### Copilot Studio
- AI chatbot via Azure Direct Line API

### Admin Dashboard
- React + Vite
- Port: 5174
- Displays analytics

### Database
- SQLite (`data/database.db`)
- Stores conversations and feedback

---

## Data Flow

1. Student opens chat  
2. Client → POST /conversation  
3. Server fetches token  
4. WebSocket connection established  
5. Copilot responds  
6. UI renders response (Markdown)
