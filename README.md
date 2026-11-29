# AI Reels Factory — Android PWA starter

## What works in this prototype
- Mobile-friendly dark dashboard
- Add weekly topic ideas to a local content queue
- Track content status
- Draft and save scripts locally
- Copy a reusable AI script prompt into a free AI chat
- Record basic performance metrics
- Export all local data as JSON
- Installable PWA shell and offline app shell

## Important limitations
This is a front-end prototype, not a connected AI automation service. It does NOT:
- Automatically discover trends
- Call Gemini or another AI model
- Generate voice or render video
- Upload or schedule posts to YouTube or Instagram
- Run weekly jobs when the browser is closed

Those features need a secure backend, authorized platform APIs, hosting, and service quotas. Do not put API keys, passwords, or access tokens in browser code.

## Run locally for testing
Open `index.html` in a browser. PWA installation and service-worker offline caching require HTTPS hosting or localhost.

## Free hosting option: GitHub Pages
1. Create a GitHub account and a new public repository named `ai-reels-factory`.
2. Upload the contents of this folder (index.html, manifest.webmanifest, sw.js, icons folder) to the repository root.
3. Open repository Settings → Pages.
4. Select Deploy from a branch, choose `main` and `/ (root)`, then Save.
5. Wait for the Pages URL to appear. Open it in Android Chrome.
6. Chrome menu (⋮) → Add to Home screen / Install app.

GitHub Pages is static hosting only. It does not run private server-side automation.

## Next engineering phases
1. Backend and secure credential storage.
2. Trend data ingestion and weekly scheduler.
3. AI script generation using an actually available free quota.
4. Voice and video rendering pipeline.
5. YouTube Data API and Instagram Graph API publishing, subject to account eligibility and platform rules.
6. Analytics ingestion and feedback loop.
