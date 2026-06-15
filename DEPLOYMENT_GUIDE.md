# AustVerse Deployment Guide

## 🚀 Quick Start URLs

### Development
- **Frontend (Local):** `http://localhost:3000`
- **Backend (Local):** `http://localhost:5000`
- **MongoDB (Local):** `mongodb://localhost:27017/austverse`

### Production
- **Frontend:** `https://austverse.vercel.app` (Vercel)
- **Backend:** `https://austverse-server.onrender.com` (Render)
- **Database:** MongoDB Atlas (Cloud)

---

## 📋 Prerequisites

1. GitHub account
2. Vercel account (free tier)
3. Render account (free tier)
4. MongoDB Atlas account (free tier)
5. Node.js v18+ installed locally

---

## Step 1: Deploy MongoDB (Backend Database)

### Create MongoDB Atlas Cluster

1. Go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Sign up / Log in
3. Create a free cluster:
   - **Cloud Provider:** AWS
   - **Region:** US-East (closest to you)
   - **Tier:** M0 (Free)
4. Click **"Create Cluster"** and wait 2-3 minutes

### Configure Network Access

1. Go to **Security** → **Network Access**
2. Click **"Add IP Address"**
3. Select **"Allow Access from Anywhere"** (for development)
   - For production: Add specific IPs
4. Click **"Confirm"**

### Create Database User

1. Go to **Security** → **Database Access**
2. Click **"Add New Database User"**
3. Set:
   - **Username:** `austverse_user`
   - **Password:** Generate secure password (copy it!)
   - **Built-in Role:** `Read and write to any database`
4. Click **"Add User"**

### Get Connection String

1. Go to **Clusters** → Click **"Connect"**
2. Select **"Connect Your Application"**
3. Copy the connection string:
   ```
   mongodb+srv://austverse_user:<PASSWORD>@cluster0.xxxxx.mongodb.net/austverse?retryWrites=true&w=majority
   ```
4. Replace `<PASSWORD>` with your actual password

**Save this URL** - you'll need it soon! ✅

---

## Step 2: Deploy Backend on Render

### Push Code to GitHub

```bash
# Initialize git (if not already done)
git init
git add .
git commit -m "Initial commit: AustVerse server"
git branch -M main
git remote add origin https://github.com/Aussie677/Aussieverse.git
git push -u origin main
```

### Create Render Web Service

1. Go to [Render.com](https://render.com)
2. Sign up / Log in with GitHub
3. Click **"New"** → **"Web Service"**
4. Select your **Aussieverse** repository
5. Configure:
   - **Name:** `austverse-server`
   - **Environment:** `Node`
   - **Build Command:** `npm install`
   - **Start Command:** `node server/server.js`
   - **Region:** US (Ohio) or closest to you

### Add Environment Variables

Click **"Advanced"** and add:

| Key | Value |
|-----|-------|
| `MONGO_URL` | `mongodb+srv://austverse_user:PASSWORD@cluster0.xxxxx.mongodb.net/austverse?retryWrites=true&w=majority` |
| `JWT_SECRET` | `your-secret-key-min-32-characters-long-randomly-generated` |
| `CLIENT_URL` | `https://austverse.vercel.app` |
| `NODE_ENV` | `production` |
| `PORT` | `3000` |

**Generate JWT_SECRET:**
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

### Deploy

Click **"Create Web Service"**

**Your backend URL will be:** `https://austverse-server.onrender.com` ✅

---

## Step 3: Deploy Frontend on Vercel

### Update Socket.IO Connection

Edit `client/game.js`:

```javascript
// BEFORE (development):
// const socket = io("http://localhost:5000");

// AFTER (production):
const socket = io("https://austverse-server.onrender.com", {
  reconnection: true,
  reconnectionDelay: 1000,
  reconnectionDelayMax: 5000,
  reconnectionAttempts: 5
});
```

### Push to GitHub

```bash
git add client/game.js
git commit -m "Update backend URL for production"
git push
```

### Deploy to Vercel

1. Go to [Vercel.com](https://vercel.com)
2. Sign up / Log in with GitHub
3. Click **"Add New"** → **"Project"**
4. Import your **Aussieverse** repository
5. Configure:
   - **Framework Preset:** `Other` (vanilla JS)
   - **Root Directory:** `./client`
   - **Build Command:** (leave blank)
   - **Output Directory:** (leave blank)

### Environment Variables

Add to Vercel:

| Key | Value |
|-----|-------|
| `VITE_API_URL` | `https://austverse-server.onrender.com` |

### Deploy

Click **"Deploy"**

**Your frontend URL will be:** `https://austverse.vercel.app` ✅

---

## Step 4: Verify Deployment

### Test Backend

```bash
curl https://austverse-server.onrender.com
# Should return: "AustVerse Server Running"
```

### Test Frontend

1. Open `https://austverse.vercel.app` in your browser
2. Click **"Play"** button
3. You should see the game canvas and be able to move/shoot

### Check Logs

**Render Backend Logs:**
```
https://dashboard.render.com/services/austverse-server/logs
```

**Vercel Frontend Logs:**
```
https://vercel.com/dashboard/projects/austverse/deployments
```

---

## 📊 Monitoring & Status

### Health Check URLs

- **Backend Health:** `https://austverse-server.onrender.com/health`
- **Frontend Status:** `https://austverse.vercel.app`
- **Database Status:** MongoDB Atlas Dashboard

### Create Health Endpoint

Add to `server/server.js`:

```javascript
app.get("/health", (req, res) => {
  res.json({
    status: "running",
    timestamp: new Date().toISOString(),
    players: Object.keys(players).length,
    bullets: Object.keys(bullets).length,
    uptime: process.uptime(),
    environment: process.env.NODE_ENV
  });
});
```

---

## 🔄 Continuous Deployment

Both Render and Vercel auto-deploy when you push to `main` branch:

```bash
# Make changes
git add .
git commit -m "Fix gameplay bug"
git push origin main

# Render and Vercel will auto-deploy within 1-2 minutes
```

Check deployment status:
- **Render:** `https://dashboard.render.com`
- **Vercel:** `https://vercel.com/dashboard`

---

## 🛡️ Security Checklist

- [ ] MongoDB IP whitelist configured
- [ ] Strong JWT_SECRET set (32+ random chars)
- [ ] CLIENT_URL set to your Vercel domain
- [ ] NODE_ENV set to `production`
- [ ] HTTPS enabled on both services (automatic)
- [ ] Rate limiting implemented (see SECURITY_AUDIT.md)
- [ ] Input validation enabled
- [ ] CORS properly configured

---

## 💰 Cost Breakdown

| Service | Free Tier | Cost/Month |
|---------|-----------|-----------|
| **Render** | 750 hours/month | $0-7 |
| **Vercel** | Unlimited | $0-20 |
| **MongoDB Atlas** | 512 MB storage | $0-57 |
| **Total** | All free! | $0 |

**Note:** Free tiers are production-ready for indie games with <1000 CCU

---

## 🚨 Troubleshooting

### Backend not connecting
```
Error: connect ECONNREFUSED 127.0.0.1:3000
```
**Fix:** Check Render logs for errors
```
https://dashboard.render.com/services/austverse-server/logs
```

### Socket.IO connection failing
```
WebSocket connection failed to https://austverse-server.onrender.com
```
**Fix:** 
1. Check `CLIENT_URL` in Render environment variables
2. Verify CORS is enabled in server.js
3. Check browser console for errors

### MongoDB connection timeout
```
MongoNetworkError: connect ENOTFOUND
```
**Fix:**
1. Verify IP whitelist in MongoDB Atlas
2. Check connection string format
3. Ensure `@` symbol isn't encoded as `%40`

### Vercel shows blank page
```
Nothing displaying on https://austverse.vercel.app
```
**Fix:**
1. Check that `client/index.html` exists
2. Verify Socket.IO URL is correct in `game.js`
3. Check browser console for JavaScript errors

---

## 📱 Play the Game!

Once deployed:

1. **Open:** `https://austverse.vercel.app`
2. **Click:** "Play" button
3. **Move:** Arrow keys
4. **Shoot:** Spacebar
5. **Invite Friends:** Share the URL

---

## Next Steps

- [ ] Apply security fixes from `SECURITY_AUDIT.md`
- [ ] Add authentication system
- [ ] Implement leaderboard
- [ ] Add sound effects
- [ ] Set up error monitoring (Sentry)
- [ ] Create admin dashboard

---

## Useful Links

- **Render Dashboard:** https://dashboard.render.com
- **Vercel Dashboard:** https://vercel.com/dashboard
- **MongoDB Atlas:** https://cloud.mongodb.com
- **GitHub:** https://github.com/Aussie677/Aussieverse
- **Security Audit:** https://github.com/Aussie677/Aussieverse/blob/main/SECURITY_AUDIT.md

---

**Deployment Complete! 🎉**

Your game is now live at: **https://austverse.vercel.app**

Backend: **https://austverse-server.onrender.com**
