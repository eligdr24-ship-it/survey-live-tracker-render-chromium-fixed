# Survey Live Tracker - Final Render Fixed v6

This version is ready for a fresh GitHub repo and Render Web Service.

## Fixed in this version
- Uses `puppeteer-core` + `@sparticuz/chromium`, so Render does not need `npx puppeteer browsers install chrome`.
- Fixes the error: `Could not find Chrome (ver. 131...)`.
- Google Maps `HTTP 302` is NOT treated as Live.
- Google Maps links are checked with a browser-style checker and page text is scanned after redirects/rendering.
- Detects phrases like:
  - This review is no longer available
  - Review is no longer available
  - No longer available
  - Review not found
  - Content unavailable
  - Page not found
- Adds an **Open Link** button.
- After clicking **Add to Tracker**, the row is marked **Added to Tracker** and the button changes to **Added**.

## Deploy on Render
1. Create a new GitHub repository.
2. Upload all files from this ZIP.
3. Create a new Render Web Service from that repo.
4. Use these commands:
   - Build Command: `npm install`
   - Start Command: `npm start`
5. Node version should be `20`.
6. Add Persistent Disk mounted to `/var/data`.

If you already deployed an older version, use **Manual Deploy → Clear build cache & deploy**.
