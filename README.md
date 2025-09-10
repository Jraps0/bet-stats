# Bet Stats — NFL Stats & Projections (2025)

This repo is a full-stack Vite + React frontend with an Express backend that proxies MySportsFeeds.

## Quick Deploy (recommended)
1. Create an empty GitHub repository (name: `bet-stats`).  
2. Upload all files from this package to the repo root.  
3. Go to https://vercel.com/new and import the repo (select the `bet-stats` repo).  
4. In Vercel's Import screen, add the following Environment Variables:
   - `MSF_API_KEY` = your MySportsFeeds API key
   - `DATA_PROVIDER` = `mysportsfeeds`
   - `MSF_BASE_URL` = `https://api.mysportsfeeds.com/v2.1`
5. Deploy. After build completes open the provided URL.

## Notes
- The backend uses Basic Auth where the API key is the username and password is `MYSPORTSFEEDS` (per MySportsFeeds v2).
- If the site shows a blank page after deploy, check Vercel's Build & Runtime logs (Project → Deployments → Logs).
