# Crypto Position Size & Margin Calculator (Web App)

Dark-themed, animated React app for sizing crypto positions on linear (USDT/USD) contracts.  
Includes **Export to Excel**, **Framer Motion** animations, and **TailwindCSS** styling.

## Quick Start (Local)
```bash
npm install
npm run dev
# open the URL printed in your terminal (Vite default: http://localhost:5173)
```

## Deploy Free (Recommended: Vercel)
1. Push this folder to a GitHub repo.
2. Go to https://vercel.com → New Project → Import your repo.
3. Keep defaults. Build command: `npm run build`. Output directory: `dist` (Vite default).
4. Deploy → you get `https://your-app-name.vercel.app`.

### Netlify
- Build command: `npm run build`
- Publish directory: `dist`

### GitHub Pages
For static hosting you can also:
```bash
npm i -D gh-pages
# add scripts in package.json:
# "predeploy": "npm run build",
# "deploy": "gh-pages -d dist"
npm run deploy
```

## Formulas/Logic
- **Risk Amount ($)** = `Balance * (Risk % / 100)`
- **Stop Distance (fraction)** = `ABS(Entry - Stop) / Entry`
- **Position Size before fees** = `Risk Amount / Stop Distance`
- **Round-trip fees ($)** = `Position Size * (Fee%/100) * 2`
- **Position Size (adjusted)** = `max(0, beforeFees - fees)`
- **Quantity** = `Position Size / Entry`
- **Margin Required** = `Position Size / Leverage`
- **Approx Loss at Stop** = `Position Size * StopDistance + RoundTripFees`

*Note:* Leverage affects **margin**, not the **$ risk** (which is set by the stop).

## Tech
- Vite + React 18
- TailwindCSS 3
- Framer Motion 11
- SheetJS (xlsx) for Excel export
