[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new)

# Mortgage Ropo Advisor — MVP Starter

A Next.js (App Router) + Tailwind starter implementing:
- Landing page with **calculator widget**
- **Eligibility chat** flow (8 steps) with Islamic/Conventional/Any
- Simple **rules engine** and seed **lender configs**
- Offers placeholder

## Quickstart
```bash
npm install
npm run dev
# open http://localhost:3000
```

## Customize
- Colors: `tailwind.config.ts`
- Text (EN/AR): `lib/i18n.ts`
- Rules & banks: `lib/rules/lenders.json` and logic in `lib/rules/engine.ts`

> Note: Rates, caps, and fees are placeholders. Replace with verified lender data before production use.


---

## Deploy to Vercel (no CLI)
1. Create a new project at vercel.com → **New Project**.
2. Click **Import** and choose **"Import Third-Party Git Repository"** or **"Upload"**.
3. If uploading, drag-and-drop the entire project folder (unzipped).
4. Use defaults (Build Command: `next build`, Output: `.next`).
5. Click **Deploy**. Your site will be live in ~1–2 minutes.

## Deploy with Docker
```bash
docker compose up --build
# open http://localhost:3000
```

## Notes
- This repo has `vercel.json` and a `Dockerfile` ready.
- No secrets are required for this MVP.
