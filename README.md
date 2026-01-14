# Damn Good Details — Netlify Deploy

This project deploys the **exact** single-page Damn Good Details website (same styling, colors, animations, and quote form).

## What works out of the box
- React + Vite
- Tailwind CSS (all styling is in the component classes)
- Framer Motion animations
- Lucide icons
- **Netlify Forms** for quote submissions (no 3rd-party form service required)

## Deploy to Netlify (recommended)

### A) Deploy from GitHub (best)
1. Create a new GitHub repository (public or private).
2. Upload this entire folder to the repo.
3. In Netlify: **Add new site** → **Import an existing project** → pick GitHub → select the repo.
4. Build settings (Netlify usually detects these automatically):
   - Build command: `npm run build`
   - Publish directory: `dist`
5. Click **Deploy**.

### B) Local dev (optional)
1. Install Node 18+.
2. Run:
   - `npm install`
   - `npm run dev`

## Quote form submissions
- Submissions appear in Netlify: **Site** → **Forms**.
- Add notifications: **Site** → **Forms** → **Form notifications**.

