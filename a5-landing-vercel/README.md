# A5 Roofing — Landing Page

Static landing page for Google Ads campaigns. Single goal: drive phone calls to David (the owner) at (210) 517-1777.

## Files

- `index.html` — the landing page
- `a5-logo.png` — A5 brand mark (transparent)
- `david-photo.jpg` — David Taggart, owner (hero card)
- `hero-shingle-home.jpg`, `metal-roof.jpg`, `craftsman-home.jpg` — work gallery photos
- `vercel.json` — caching + security headers

## Deploy to Vercel — fastest path (CLI, ~2 min)

```bash
# One-time install
npm i -g vercel

# From inside this folder
vercel

# Follow prompts: log in, set project name (e.g. "a5-landing"),
# accept defaults. First run gives you a *.vercel.app preview URL.

# When the preview looks right, push to production:
vercel --prod
```

## Deploy via GitHub (better for ongoing iteration / A-B tests)

```bash
git init
git add .
git commit -m "Initial landing page"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/a5-landing.git
git push -u origin main
```

Then on vercel.com → **Add New → Project → Import** your GitHub repo. Every push to `main` auto-deploys.

## Custom domain

In Vercel: **Project → Settings → Domains → Add**.
Recommended: a subdomain like `roof.a5roof.com` or `inspect.a5roof.com` so Quality Score doesn't get tangled with the main site.

DNS: add a CNAME at your registrar pointing the subdomain to `cname.vercel-dns.com`.

## Before pointing Google Ads traffic at it

1. **Set up call tracking.** Use Google Ads' free call forwarding number, or CallRail/CallTrackingMetrics for session-level attribution. Replace the four `tel:2105171777` references in `index.html` with your tracking number — search-and-replace once.
2. **Add the Google Ads conversion tag.** Drop the gtag snippet into `<head>` of `index.html`, then create a "Phone calls from website" conversion action in Google Ads.
3. **Set the conversion threshold to 60+ seconds** so misdials and instant hangups don't pollute your bidding data.

## Iterating

To update copy or swap a photo:
- Edit `index.html` (or replace any image file with the same filename)
- `vercel --prod` (CLI) or `git push` (GitHub) — live in ~30 seconds

## Live status hours

The "David is answering calls now" indicator runs on JavaScript that checks San Antonio time. Currently set to **Mon–Sat, 7AM–9PM Central**. To change, edit this line near the bottom of `index.html`:

```js
return (day >= 1 && day <= 6) && (hour >= 7 && hour < 21);
```

## Adding a video later

There's a comment in the hero marking where to drop a 20-second video of David. Wrap the `<div class="hero-david-photo">` in an `<a href="VIDEO_URL">` tag and add a play-button overlay. A video here will outperform every other CSS tweak combined.
