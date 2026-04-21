# 🩺 Troubleshooting

> Common problems across all three subprojects and how to fix them.

---

**→ Navigation:** [Home](Home) · [Setup](Setup-and-Configuration) · [Deployment](Deployment) · [API Reference](API-Reference)

---

## Quick Diagnostic Checklist

Before diving into specific issues, run through this in order:

- [ ] Is `server/.env` present and does it contain `DIRECT_LINE_SECRET`?
- [ ] Is the server running on port `3000`? (`pm2 status` or check the terminal)
- [ ] Are the client and admin running through their Vite dev servers (not served as static files during local development)?
- [ ] Does the `ADMIN_TOKEN` in `.env` exactly match what you type in the login form?

---

## Server Issues

### ❌ Server exits immediately on start

**Symptom:** Running `npm start` in `server/` prints an error and exits within seconds.

**Cause:** `DIRECT_LINE_SECRET` is missing or empty in `server/.env`.

**Fix:**
```bash
# Check if .env exists
ls server/.env

# If missing, copy the template
cp server/env.TEMPLATE server/.env

# Open and fill in DIRECT_LINE_SECRET
nano server/.env
```

The secret comes from **Azure Portal → your Bot resource → Channels → Direct Line → Secret key**.

---

### ❌ `500` errors from the API

**Symptom:** API calls return HTTP `500` responses.

**Cause:** Usually a misconfigured or expired `DIRECT_LINE_SECRET`.

**Fix:** Verify the secret in `server/.env` matches the current key in the Azure Portal. Direct Line secrets can be regenerated in Azure — if they were rotated, update `.env` and restart the server.

---

## Client Issues

### ❌ Chat doesn't connect — no messages appear

**Symptom:** The chat UI loads but the bot never sends a greeting, or sends an error message.

**Cause:** The server isn't reachable on port `3000`, or the `SERVER_URL` in the client points to the wrong address.

**Fix:**
1. Confirm the server is running: open a new terminal and check `http://localhost:3000`
2. If the server port was changed, update `SERVER_URL` in `client/src/components/Chatbot.tsx`:
   ```typescript
   const SERVER_URL = 'http://localhost:3000'; // update this
   ```

---

### ❌ Stale or duplicate messages after page refresh

**Symptom:** Refreshing the page causes old messages to appear again, or the same message appears twice.

**Cause:** The `opotin_watermark` key in `sessionStorage` is out of sync.

**Fix:** Use the app's built-in **Clear conversation** control, or clear manually:
```javascript
// Run in browser DevTools → Console
sessionStorage.removeItem('opotin_chat_messages');
sessionStorage.removeItem('opotin_conversation');
sessionStorage.removeItem('opotin_watermark');
```

---

## Admin Dashboard Issues

### ❌ Admin login always fails

**Symptom:** Entering the password in the admin login form always returns an error.

**Cause:** The token entered doesn't match `ADMIN_TOKEN` in `server/.env`. The comparison is **case-sensitive**.

**Fix:**
1. Open `server/.env` and copy the exact value of `ADMIN_TOKEN`
2. Paste it (don't type) into the admin login form
3. Ensure there are no leading/trailing spaces in either the `.env` value or the form input

---

### ❌ Dashboard is empty after login

**Symptom:** Login succeeds but the Overview and Conversations tabs show no data.

**Cause:** No conversations have been started or rated yet, or the server isn't running.

**Fix:**
1. Verify the server is running: `pm2 status` or check `http://localhost:3000`
2. Open the chat UI and have at least one conversation
3. Submit a star rating at the end of the conversation
4. Click the **refresh** button in the admin dashboard navbar

---

### ❌ "Failed to load feedback" error

**Symptom:** The admin dashboard shows a network error after login.

**Cause:** The Vite proxy can't reach the backend. The admin Vite dev server proxies `/feedback` and `/conversations` to `http://localhost:3000`.

**Fix:**
1. Ensure the Express server is running separately
2. Run the admin through its Vite dev server (`cd admin && npm run dev`) — not as a static build
3. Confirm nothing else is occupying port `3000`

---

## Local Development Issues

### ❌ CORS errors in the browser console

**Symptom:** Browser console shows `CORS policy` errors when the client or admin tries to reach the API.

**Cause:** You're opening the frontend HTML files directly (`file://...`) instead of running them through Vite's dev server.

**Fix:** Always start via `npm run dev`. The Vite dev server has a proxy configuration that forwards `/api`, `/feedback`, and `/conversations` to the backend — bypassing browser CORS restrictions.

---

### ❌ Port already in use

**Symptom:** `Error: listen EADDRINUSE: address already in use :::3000` (or 5173/5174).

**Fix:**
```bash
# Find what's using the port (macOS/Linux)
lsof -i :3000

# Kill it
kill -9 <PID>

# Or use a different port — set PORT in server/.env
```

---

## Production Issues

See [🌍 Deployment](Deployment) for production-specific commands and PM2/Nginx diagnostics.

---

**→ Next:** [🚀 Setup & Configuration](Setup-and-Configuration) · [🌍 Deployment](Deployment)
