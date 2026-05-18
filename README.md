# bajajaoto.com — Deployment Guide

A clean, corporate single-page website for **bajajaoto.com** — an informational portal about Bajaj Auto and the Indian auto industry.

---

## 📁 Project Structure

```
bajajaoto/
├── index.html       ← Single-page website (all HTML, CSS, JS inline)
├── vercel.json      ← Vercel deployment config
└── README.md        ← This file
```

---

## 🚀 Deploy to Vercel via GitHub

### Step 1: Push to GitHub

```bash
# Initialize a new repo
git init
git add .
git commit -m "Initial commit: bajajaoto.com single page site"

# Create a repo on GitHub (e.g. github.com/yourusername/bajajaoto)
git remote add origin https://github.com/YOUR_USERNAME/bajajaoto.git
git branch -M main
git push -u origin main
```

### Step 2: Connect to Vercel

1. Go to **[vercel.com](https://vercel.com)** → Sign in / Sign up
2. Click **"Add New Project"**
3. Click **"Import Git Repository"** → Select your GitHub repo (`bajajaoto`)
4. Vercel auto-detects it as a **Static Site** — no framework needed
5. Leave all settings as default
6. Click **"Deploy"**

Your site will be live at `https://bajajaoto.vercel.app` in ~30 seconds.

### Step 3: Add Custom Domain (bajajaoto.com)

1. In Vercel dashboard → Your project → **Settings → Domains**
2. Click **"Add Domain"** → Enter `bajajaoto.com`
3. Add both `bajajaoto.com` and `www.bajajaoto.com`
4. Vercel will give you DNS records. Go to your domain registrar and add:
   - **A Record**: `@` → `76.76.21.21`
   - **CNAME**: `www` → `cname.vercel-dns.com`
5. Wait 5–30 minutes for DNS propagation

SSL (HTTPS) is provisioned automatically by Vercel. ✅

---

## 🔁 Auto-Deploy on Push

Once connected, every `git push` to `main` will automatically trigger a new deployment on Vercel. No manual steps needed.

```bash
# Make a change, then:
git add .
git commit -m "Update content"
git push
# → Vercel redeploys automatically in ~20 seconds
```

---

## 🪟 Ad Slots

The page includes **4 pre-built ad slots** ready for Google AdSense or any display network:

| Location | Size | Class |
|---|---|---|
| Below navigation | 728×90 Leaderboard | `.ad-slot-leaderboard` |
| Mid-page (after Products) | 728×90 Leaderboard | `.ad-slot-leaderboard` |
| Industry sidebar | 300×250 Rectangle + 300×600 optional | `.ad-slot-rectangle` |
| Above FAQ | 728×90 Leaderboard | `.ad-slot-leaderboard` |

To activate Google AdSense, replace the `<div class="ad-slot ...">` placeholder divs with your AdSense `<ins>` tags.

---

## ✅ Features

- ✔ Fully responsive (mobile, tablet, desktop)
- ✔ SEO meta tags included
- ✔ 4 ad slot placements
- ✔ Scroll animations
- ✔ Interactive FAQ accordion
- ✔ Animated bar charts (industry data)
- ✔ Zero external JS dependencies (pure vanilla)
- ✔ Fast load: single HTML file, ~50KB
