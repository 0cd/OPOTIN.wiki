# 🌍 Deployment

> OPOTIN runs on a CSC Pouta VM with Nginx as a reverse proxy, PM2 for process management, and GitHub Actions for continuous deployment on every push to `main`.

---

**→ Navigation:** [Home](Home) · [Setup](Setup-and-Configuration) · [Troubleshooting](Troubleshooting)

---

## 🌐 Live URLs

| Service | URL | Status |
|---------|-----|--------|
| 💬 Chatbot | [opotin.ddnsking.com](https://opotin.ddnsking.com) | Production |
| 📊 Admin Dashboard | [opotin-admin.duckdns.org](https://opotin-admin.duckdns.org) | Production |

---

## Infrastructure

| Component | Details |
|-----------|---------|
| **VM** | CSC Pouta · Ubuntu 22.04 · `standard.small` |
| **Web Server** | Nginx — reverse proxy routing traffic to the correct service |
| **Process Manager** | PM2 — keeps the Node.js API alive, auto-restarts on crash |
| **Runtime** | Node.js 20 LTS |
| **SSL** | Let's Encrypt — certificates auto-renew every 90 days |

### How Nginx routes requests

```
Internet
   │
   ▼
Nginx :443 (SSL)
   ├── opotin.ddnsking.com ──────────▶ client/dist/ (static files)
   │                                         │
   │                       /api/* ──────────▶ Express :3000
   │
   └── opotin-admin.duckdns.org ────▶ admin/dist/ (static files)
                                             │
                               /feedback, /conversations ──▶ Express :3000
```

---

## Environment Variables

> ⚠️ **Never commit `server/.env` to the repository.** The file is in `.gitignore`. Manage secrets through the VM directly or via GitHub Secrets in CI/CD.

Located at `server/.env` on the VM:

| Variable | Description |
|----------|-------------|
| `DIRECT_LINE_SECRET` | Azure Direct Line secret key from Copilot Studio |
| `PORT` | Express server port — defaults to `3000` |
| `ADMIN_TOKEN` | Token that protects all admin-only API endpoints |

To update environment variables on the VM:

```bash
nano ~/professional_software_development/OPOTIN/server/.env
pm2 restart opotin-api   # apply changes
```

---

## CI/CD — GitHub Actions

Deployments trigger **automatically on every push to `main`**. The workflow SSHs into the VM, pulls the latest code, installs dependencies, builds the client, and restarts PM2.

### Required GitHub Secrets

Go to **Repository → Settings → Secrets and variables → Actions** and add:

| Secret | Description |
|--------|-------------|
| `VM_HOST` | VM floating IP address |
| `VM_USER` | SSH username — `ubuntu` |
| `VM_PORT` | SSH port — `22` |
| `VM_SSH_DEPLOY_KEY` | Private SSH deploy key (PEM format, no passphrase) |

### What the workflow does

```
push to main
     │
     ▼
GitHub Actions runner
     │
     ├── SSH into VM
     ├── git fetch origin
     ├── git reset --hard origin/main
     ├── npm run install-all
     ├── npm --prefix client run build
     └── pm2 restart opotin-api
```

---

## Useful Commands

### Backend — PM2

```bash
pm2 status                  # Check if the API process is running
pm2 logs opotin-api         # Stream live logs
pm2 restart opotin-api      # Restart the server
pm2 stop opotin-api         # Stop the server
pm2 startup                 # Configure PM2 to survive VM reboots
```

### Nginx

```bash
sudo nginx -t               # Test configuration for syntax errors
sudo systemctl restart nginx # Restart Nginx
sudo systemctl status nginx  # Check Nginx status
sudo certbot renew           # Manually trigger SSL certificate renewal
```

### Manual Deployment (emergency)

Use this if CI/CD is unavailable or a hotfix needs to be applied immediately:

```bash
cd ~/professional_software_development/OPOTIN
git fetch origin
git reset --hard origin/main
npm run install-all
npm --prefix client run build
pm2 restart opotin-api
```

---

## SSL Certificate

Certificates are managed by **Let's Encrypt via Certbot** and auto-renew every 90 days. Nginx is configured to redirect all HTTP traffic to HTTPS automatically.

To check certificate expiry:
```bash
sudo certbot certificates
```


---

## 🔧 Nginx Configuration

Below is the production Nginx configuration used to serve the OPOTIN frontend and proxy API requests to the backend server.

> ⚠️ Replace `<YOUR_DOMAIN>` and `<PATH_TO_OPOTIN>` with your actual domain and project path.

```nginx
server {
    server_name <YOUR_DOMAIN>;
    root <PATH_TO_OPOTIN>/client/dist;
    index index.html;
 
    location / {
        try_files $uri $uri/ /index.html;
    }
 
    location /conversation {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
 
    location /feedback {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
 
    # SSL managed by Certbot
    listen 443 ssl;
    ssl_certificate /etc/letsencrypt/live/<YOUR_DOMAIN>/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/<YOUR_DOMAIN>/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;
}
 
server {
    if ($host = <YOUR_DOMAIN>) {
        return 301 https://$host$request_uri;
    }
    listen 80;
    server_name <YOUR_DOMAIN>;
    return 404;
}
---

---

**→ Next:** [🩺 Troubleshooting](Troubleshooting) · [🔌 API Reference](API-Reference)

