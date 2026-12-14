# Hoooplaaa Incorporated — Website

Static marketing site for Hoooplaaa Incorporated (SELL brand: presence setup, Meta lead campaigns, lead growth management).
Promise: **Attract. Connect. Convert. Grow.** WhatsApp: +880 1778-307704 (keywords PRESENCE / LEADS / GROWTH / AUDIT).

## Deploy
- Vercel project: `hoooplaaa-site` (team W9Y Engineering Squad), linked to this repo — push to `main` auto-deploys to production.
- Live: https://hoooplaaa-site.vercel.app
- Custom domain `hoooplaaa.space` is added + verified in Vercel; public DNS still needs registrar A record `@` -> `76.76.21.21` (do not touch `app` subdomain).
- No build step, no database, no env vars: plain HTML/CSS. Contact form composes a WhatsApp message.
- Images are SVG wrappers with embedded base64 (`logo.svg`, `offer-*.svg`, `favicon.svg`) so the full codebase lives in Git as text. Replace with binary originals anytime and update references.

## Separate app (do not merge)
`app.hoooplaaa.space` is a different Vercel project (`hoooplaaa`, Next.js) from repo `bhaifreakinsazzad-ops/hoooplaaa`, with Supabase + payment env vars set in Vercel (production + preview). This repo is only the public website.

## Prices (register v2, approved 2026-12-13)
Presence bundle ৳2,450 · Launch Pack ৳5,950 · Growth Management from ৳5,450/month. Ad spend separate, no lead/ROAS guarantee.
