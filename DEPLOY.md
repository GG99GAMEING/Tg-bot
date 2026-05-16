# 🚀 ShopBot Admin Panel + Telegram Bot - Deployment Guide

Complete guide to deploying the ShopBot e-commerce admin panel and Telegram bot for free, 24/7.

---

## 📋 Architecture Overview

| Component | Hosting | Purpose |
|-----------|---------|---------|
| Admin Panel (Static) | Surge.sh | Frontend UI for managing the store |
| Backend API | Render.com | Next.js API routes + database |
| Telegram Bot | Render.com (worker) or Koyeb.com | 24/7 bot for customer interactions |

---

## 🌐 Deploy Admin Panel to Surge.sh (FREE)

The admin panel is a static site that connects to the backend API on Render.com.

### Prerequisites
- Node.js 18+
- Surge.sh CLI (`npm install -g surge`)

### Step 1: Build the Static Export

```bash
# Clone and install dependencies
git clone <your-repo-url>
cd my-project
npm install

# Generate Prisma client
npx prisma generate

# Build static export with API URL pointing to Render.com
# First, temporarily swap the Next.js config
cp next.config.ts next.config.ts.bak
cp next.config.surge.ts next.config.ts

# Move API routes out (they're not needed for static build)
mv src/app/api /tmp/api_backup

# Build with the external API URL
NEXT_PUBLIC_API_URL=https://your-app-name.onrender.com npm run build

# Restore original files
mv /tmp/api_backup src/app/api
mv next.config.ts.bak next.config.ts
```

### Step 2: Deploy to Surge.sh

```bash
# Login to Surge (first time only)
surge login

# Deploy the out directory
surge out shopbot-admin.surge.sh
```

### Step 3: Verify

Visit `https://shopbot-admin.surge.sh` and you should see the admin login page. The panel will make API calls to `https://your-app-name.onrender.com/api/...`.

### Custom Domain (Optional)

```bash
surge out yourdomain.com
```

---

## 🖥️ Deploy Backend API to Render.com (FREE)

The backend runs Next.js with API routes and uses SQLite for the database.

### Step 1: Create a Render Account

1. Go to [render.com](https://render.com) and sign up
2. Connect your GitHub account

### Step 2: Create a New Web Service

1. Click **New** → **Web Service**
2. Connect your GitHub repository
3. Configure:
   - **Name**: `shopbot-admin`
   - **Runtime**: `Node`
   - **Build Command**: `npm install && npm run db:generate && npm run build`
   - **Start Command**: `./start.sh`
   - **Plan**: Free

### Step 3: Set Environment Variables

In the Render dashboard, add these environment variables:

| Variable | Value | Required |
|----------|-------|----------|
| `NODE_ENV` | `production` | Yes |
| `DATABASE_URL` | `file:./db/custom.db` | Yes |
| `BOT_TOKEN` | `8338193080:AAGdtsa917H5J-LNI-dsyKg4eLJxod4gX8s` | Yes |
| `NEXT_PUBLIC_API_URL` | (leave empty) | No |
| `PORT` | `3000` | No |

### Step 4: Create a Background Worker (Telegram Bot)

1. Click **New** → **Background Worker**
2. Connect the same repository
3. Configure:
   - **Name**: `shopbot-telegram-bot`
   - **Runtime**: `Node`
   - **Build Command**: `npm install && npm run db:generate`
   - **Start Command**: `cd mini-services/telegram-bot && npm install && npm run start`
   - **Plan**: Free

### Step 5: Set Worker Environment Variables

| Variable | Value | Required |
|----------|-------|----------|
| `NODE_ENV` | `production` | Yes |
| `BOT_TOKEN` | `8338193080:AAGdtsa917H5J-LNI-dsyKg4eLJxod4gX8s` | Yes |
| `API_BASE_URL` | `http://localhost:3000` | Yes |
| `DATABASE_URL` | `file:./db/custom.db` | Yes |

### Using render.yaml (Alternative)

You can also use the included `render.yaml` for one-click deployment:

1. Go to [render.com/docs/blueprints](https://render.com/docs/blueprints)
2. Create a new Blueprint
3. Connect your repo
4. Render will automatically detect the `render.yaml` and create both services

### Free Tier Limits

- **750 hours/month** of runtime (enough for 1 web service + 1 worker)
- Services spin down after 15 minutes of inactivity
- Cold start takes ~30 seconds
- 512 MB RAM per service

---

## 🤖 Deploy Telegram Bot to Koyeb.com (FREE - Always On)

Koyeb offers a free tier that's always on (no cold starts!), perfect for the Telegram bot.

### Step 1: Create a Koyeb Account

1. Go to [koyeb.com](https://koyeb.com) and sign up
2. Connect your GitHub account

### Step 2: Create a New Service

1. Click **Create Service**
2. Select **GitHub** deployment
3. Choose your repository
4. Configure:
   - **Service Name**: `shopbot-bot`
   - **Instance Type**: Free (nano)
   - **Build Command**: `cd mini-services/telegram-bot && npm install`
   - **Run Command**: `cd mini-services/telegram-bot && node index.ts`

### Step 3: Set Environment Variables

| Variable | Value | Required |
|----------|-------|----------|
| `BOT_TOKEN` | `8338193080:AAGdtsa917H5J-LNI-dsyKg4eLJxod4gX8s` | Yes |
| `API_BASE_URL` | `https://your-app-name.onrender.com` | Yes |

> **Important**: Set `API_BASE_URL` to your Render.com backend URL (not localhost) since the bot runs separately.

### Step 4: Deploy

Click **Deploy** and wait for the service to start. The bot will connect to the Telegram API and start responding to users.

### Koyeb Free Tier Benefits

- **Always on** - no cold starts
- 512 MB RAM
- 0.1 vCPU
- Perfect for Telegram bots that need 24/7 availability

---

## 🐳 Docker Deployment (Local/VPS)

### Using Docker Compose

```bash
# Build and start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop all services
docker-compose down
```

### Using Dockerfile Directly

```bash
# Build the image
docker build -t shopbot-admin .

# Run the container
docker run -d \
  -p 3000:3000 \
  -e DATABASE_URL=file:./db/custom.db \
  -e BOT_TOKEN=8338193080:AAGdtsa917H5J-LNI-dsyKg4eLJxod4gX8s \
  --name shopbot \
  shopbot-admin
```

---

## 🔧 Environment Variables Reference

### Backend API (Render.com)

| Variable | Description | Default |
|----------|-------------|---------|
| `DATABASE_URL` | SQLite database path | `file:./db/custom.db` |
| `BOT_TOKEN` | Telegram bot token from @BotFather | Required |
| `NEXT_PUBLIC_API_URL` | External API URL for static builds | Empty (same-origin) |
| `NODE_ENV` | Environment mode | `production` |
| `PORT` | Server port | `3000` |

### Telegram Bot (Koyeb/Render Worker)

| Variable | Description | Default |
|----------|-------------|---------|
| `BOT_TOKEN` | Telegram bot token from @BotFather | Required |
| `API_BASE_URL` | Backend API URL | `http://localhost:3000` |

### Admin Panel (Surge.sh)

| Variable | Description | Set During Build |
|----------|-------------|------------------|
| `NEXT_PUBLIC_API_URL` | Backend API URL | `https://your-app.onrender.com` |

---

## 📝 Quick Deploy Checklist

### Initial Setup
- [ ] Clone repository
- [ ] Run `npm install`
- [ ] Run `npx prisma db push` to set up database
- [ ] Run `npm run dev` to test locally
- [ ] Visit http://localhost:3000 and seed demo data

### Deploy Backend to Render
- [ ] Push code to GitHub
- [ ] Create Render account
- [ ] Create Web Service with render.yaml or manual config
- [ ] Set environment variables
- [ ] Wait for build to complete
- [ ] Verify API at `https://your-app.onrender.com/api/admin/stats`

### Deploy Bot to Koyeb
- [ ] Create Koyeb account
- [ ] Create Service from GitHub repo
- [ ] Set `BOT_TOKEN` and `API_BASE_URL` (Render URL)
- [ ] Verify bot responds on Telegram

### Deploy Admin to Surge.sh
- [ ] Build static export with `NEXT_PUBLIC_API_URL=https://your-app.onrender.com`
- [ ] Deploy `out/` directory to Surge.sh
- [ ] Verify admin panel at `https://shopbot-admin.surge.sh`
- [ ] Login with admin/admin123

---

## 🔄 Updating Deployments

### Update Render.com

```bash
git push origin main
# Render auto-deploys on push
```

### Update Koyeb

```bash
git push origin main
# Koyeb auto-deploys on push (if configured)
```

### Update Surge.sh

```bash
# Rebuild and redeploy
cp next.config.surge.ts next.config.ts
mv src/app/api /tmp/api_backup
NEXT_PUBLIC_API_URL=https://your-app.onrender.com npm run build
mv /tmp/api_backup src/app/api
cp next.config.ts.bak next.config.ts
surge out shopbot-admin.surge.sh
```

---

## 🐛 Troubleshooting

### Render service won't start
- Check build logs in Render dashboard
- Ensure `start.sh` is executable: `chmod +x start.sh`
- Verify all environment variables are set

### Bot not responding
- Check `BOT_TOKEN` is correct
- Verify `API_BASE_URL` is accessible from the bot
- Check Render/Koyeb logs for errors

### Admin panel can't connect to API
- Verify `NEXT_PUBLIC_API_URL` was set correctly during build
- Check CORS headers (Render should allow all origins by default)
- Ensure backend is running on Render

### Database issues
- Run `npx prisma db push` to recreate the schema
- Run `curl -X POST https://your-app.onrender.com/api/seed` to seed demo data

---

## 💰 Cost Summary

| Service | Cost | Notes |
|---------|------|-------|
| Surge.sh | FREE | Static hosting, unlimited |
| Render.com | FREE | 750 hrs/month, spins down when idle |
| Koyeb.com | FREE | Always on, 1 nano instance |
| **Total** | **$0/month** | 🎉 |

---

## 📞 Support

For issues or questions:
1. Check the troubleshooting section above
2. Review Render/Koyeb logs
3. Open a GitHub issue
