# Deploy

## Railway (Recommended)

Best option for Playwright apps: 8GB RAM, $5/month.

### Setup

1. Login at [railway.app](https://railway.app) with GitHub
2. **New Project** > **Deploy from GitHub repo** > select `Website-Downloader`
3. Railway detects the Dockerfile automatically
4. Wait for build (~3-5 min)
5. **Settings** > **Networking** > **Generate Domain**

### Custom Domain (optional)

1. **Settings** > **Networking** > **Custom Domain**
2. Add CNAME record at your DNS provider pointing to the Railway URL
3. Wait for DNS propagation (5-30 min)

---

## Render

Simpler UI, $7/month (Starter plan).

### Setup

1. Login at [render.com](https://render.com) with GitHub
2. **New +** > **Web Service** > connect your repo
3. Environment: **Docker**
4. Plan: **Starter** ($7/month) - free tier doesn't have enough RAM
5. Click **Create Web Service**

### Custom Domain (optional)

1. **Settings** > **Custom Domain**
2. Add the CNAME record shown by Render at your DNS provider
3. SSL is provisioned automatically

---

## Other Options

| Platform | Cost/month | RAM | Notes |
|----------|-----------|-----|-------|
| **Railway** | ~$5 | 8GB | Recommended |
| **Render** | $7 | 512MB | Simpler UI |
| **Fly.io** | ~$5-10 | Configurable | Requires flyctl CLI |
| **DigitalOcean** | ~$5-12 | 512MB+ | App Platform |

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Out of memory | Use Railway (8GB) or upgrade Render plan |
| Chromium not found | Ensure Dockerfile has `playwright install --with-deps chromium` |
| Auto-deploy not working | Check GitHub integration in platform settings |
| Custom domain not resolving | Verify CNAME record, wait up to 48h for propagation |
