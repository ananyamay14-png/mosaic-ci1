# Mosaic CI — Deployment Guide

## What this is
A live competitive intelligence dashboard pulling **real data from Meta Ad Library**.
Tracks 12 competitors across BeBodywise, Man Matters, and Little Joys.

---

## STEP 1 — Get your Meta Access Token (15 min)

1. Go to **https://developers.facebook.com/apps/** → Create App
   - App type: **Consumer**
   - Use case: "Create app without a usecase" is fine

2. Go to **https://www.facebook.com/accountquality** → **Identity Verification**
   - Upload a government ID (driver's license, passport)
   - Approval usually takes a few hours

3. Once verified, go to **https://developers.facebook.com/tools/explorer/**
   - Select your app
   - Click **Generate Access Token**
   - Add permission: `ads_read` (for Ad Library access)
   - Copy the token — it looks like `EAABs...`

> ⚠️ **Important:** User access tokens expire in ~60 days.
> For a permanent token, create a System User in Meta Business Manager
> and generate a token there (never expires).

---

## STEP 2 — Get your Anthropic API Key (2 min)

1. Go to **https://console.anthropic.com/keys**
2. Create a new API key
3. Copy it — looks like `sk-ant-...`

---

## STEP 3 — Deploy to Vercel (5 min)

### Option A: GitHub (recommended for auto-updates)

```bash
# In this folder:
git init
git add .
git commit -m "Mosaic CI initial deploy"
# Create a repo on github.com, then:
git remote add origin https://github.com/YOUR_USERNAME/mosaic-ci.git
git push -u origin main
```

Then:
1. Go to **https://vercel.com** → New Project → Import from GitHub
2. Select your `mosaic-ci` repo
3. Framework preset: **Vite**
4. **Add Environment Variables:**
   - `META_ACCESS_TOKEN` = your Meta token from Step 1
   - `ANTHROPIC_API_KEY` = your Anthropic key from Step 2
5. Click **Deploy**
6. Your dashboard is live at `https://mosaic-ci-xxx.vercel.app`

### Option B: Vercel CLI (no GitHub needed)

```bash
npm install -g vercel
vercel login
vercel --prod
# Follow prompts, set env vars when asked
```

---

## STEP 4 — Set Up Daily Refresh (Optional, 5 min)

The dashboard caches data for 6 hours. For true daily refresh, add a Vercel Cron:

In `vercel.json`, add:
```json
{
  "crons": [{
    "path": "/api/ads",
    "schedule": "0 6 * * *"
  }]
}
```

This pings the API endpoint daily at 6am UTC to keep the cache warm.

---

## Environment Variables Reference

| Variable | Where to get it | Required |
|---|---|---|
| `META_ACCESS_TOKEN` | Meta for Developers → Graph API Explorer | ✅ Yes |
| `ANTHROPIC_API_KEY` | console.anthropic.com/keys | ✅ Yes |

---

## What data you get from Meta

✅ Ad headline and body copy  
✅ Ad start/end dates (run duration)  
✅ Estimated impressions (range, e.g. "10K–50K")  
✅ Estimated spend (range, e.g. "₹100–₹499")  
✅ Publisher platforms (Facebook, Instagram, etc.)  
✅ Media type (Image, Video)  
✅ Direct link to ad snapshot on Meta  

❌ Exact spend or impressions (Meta only gives ranges)  
❌ Clicks, CTR, conversions (not in public Ad Library)  
❌ Audience targeting details  

---

## Updating Competitors

To add/remove competitors, edit `api/ads.js` → `COMPETITOR_QUERIES` object:

```js
mynewbrand: { search_terms: "Brand Name India", country: "IN" },
```

For more accurate results, find the brand's Facebook Page ID
(from fb.com/ads/library → search brand → click their page → copy ID from URL)
and use `search_page_ids` instead of `search_terms`.

---

## Local Development

```bash
npm install
# Create .env.local with:
# META_ACCESS_TOKEN=your_token_here
# ANTHROPIC_API_KEY=your_key_here
npm run dev
# Open http://localhost:5173
# Note: serverless functions need `vercel dev` to work locally
vercel dev  # instead of npm run dev, for full local testing
```
