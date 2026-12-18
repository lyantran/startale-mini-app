# ⭐ STAR GM Buddy

A mobile-first utility Mini App for Startale users. Static site, no backend,
no wallet connection, no transactions — all state lives in `localStorage`
(with an in-memory fallback when storage is unavailable).

## Features

- **Daily GM streak tracker** — log today's GM, see cycle progress toward
  **10 GM = 10 STAR Points**, current streak, total payouts, recent history,
  undo, and an optional daily reminder (banner + browser notification while
  the app is open).
- **STAR Points calculator** — monthly/yearly estimate from GM days,
  referral earnings (10% of friends' points, capped at 200/month) and
  liquidity-vault points per day.
- **December missions checklist** — IP Vault tiers (100→300 … 2,000→6,000 pts,
  ends 27 Dec 2026) and Startale Shield tiers (100→50 … 500→350 pts,
  ends 7 Jan 2027) with live countdowns and persistent checkboxes.
- **Referral link builder** — enter your code, get
  `https://app.startale.com/sign-up?code=YOURCODE`, copy or share it.
- **Privacy & support** section built into the page.

Rules are taken from the Startale App (December 2026) and can change at
Startale's discretion. Unofficial community tool, not affiliated with Startale.

## Files

```
index.html                  the whole app (HTML/CSS/JS, no dependencies)
.well-known/farcaster.json  Farcaster Mini App manifest
assets/icon.png             1024×1024 app icon
assets/splash.png           200×200 splash image
assets/hero.png             1200×630 hero / embed image
assets/screenshot.png       1284×2778 portrait screenshot
```

The `fc:miniapp` embed meta tag is in `index.html`, so sharing the home URL
in a Farcaster client renders a launch button.

## Before submitting

1. **Account association** — `.well-known/farcaster.json` contains
   `TODO_GENERATE_WITH_FARCASTER_ACCOUNT` placeholders. Generate the real
   `accountAssociation` (header/payload/signature) for the domain with the
   Farcaster developer tools / Mini App manifest tool using your Farcaster
   account, and paste the values in. Without this the Mini App is not
   verified as yours.
2. If you deploy under a different URL, update every
   `https://lyantran.github.io/startale-mini-app/` reference in
   `.well-known/farcaster.json` and in the `fc:miniapp` / `og:image` meta
   tags in `index.html`.

## Deploy on GitHub Pages

```bash
cd startale-mini-app
git init -b main
git add .
git commit -m "STAR GM Buddy Mini App"
gh repo create lyantran/startale-mini-app --public --source=. --push
# or create the repo on github.com and push manually
```

Then in the repo: **Settings → Pages → Build and deployment →
Source: Deploy from a branch → Branch: `main` / `(root)` → Save.**

The site goes live at `https://lyantran.github.io/startale-mini-app/` and the
manifest at `https://lyantran.github.io/startale-mini-app/.well-known/farcaster.json`
(GitHub Pages serves dot-directories like `.well-known` fine).

Verify after deploy:

```bash
curl -s https://lyantran.github.io/startale-mini-app/.well-known/farcaster.json | python3 -m json.tool
```

Then submit the home URL through the Startale Mini Apps Typeform
(https://startale.typeform.com/to/LQh8X2zY) — review takes ~1–2 business days.

## Run locally

```bash
cd startale-mini-app
python3 -m http.server 8000
# open http://localhost:8000
```
