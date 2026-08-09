# PaisaTools — Launch & Monetization Playbook (Target: ₹7.5 LPA)

A complete, ready-to-deploy financial calculator website for India. 7 calculators, 2 SEO guides, all legal pages required for AdSense, FAQ schema on every tool page, zero dependencies, zero hosting cost.

## What's in the box

| File | Purpose |
|---|---|
| index.html | Homepage / calculator hub |
| sip-calculator.html | SIP with annual step-up (top keyword: ~1M+ searches/mo in India) |
| emi-calculator.html | Loan EMI + year-wise amortization table |
| income-tax-calculator.html | New vs old regime, FY 2026-27, rebate + marginal relief + surcharge |
| gst-calculator.html | Add/remove GST, CGST/SGST split |
| fd-calculator.html | Quarterly compounding like banks |
| ppf-calculator.html | 7.1% rate, year-wise schedule |
| lumpsum-calculator.html | With inflation-adjusted real value |
| guide-*.html (2) | SEO articles targeting comparison keywords |
| about / contact / privacy-policy / disclaimer | Required for AdSense approval |
| robots.txt, sitemap.xml | SEO plumbing |

All tax/rate data verified against Budget 2026 (slabs unchanged) and the Jul–Sep 2026 small savings notification (PPF 7.1%).

## Step 1 — Deploy (30 minutes, ₹0)

1. Create a free account at **Cloudflare Pages** (pages.cloudflare.com) — or Netlify/Vercel/GitHub Pages.
2. Drag-and-drop this `paisatools` folder. Site is live on a `*.pages.dev` URL instantly.
3. Buy a domain (₹600–900/yr): `.in` or `.com` from Cloudflare Registrar / GoDaddy / Hostinger. Short + brandable. If `paisatools.in` is taken, rebrand: the name appears only in the logo text, footer and canonical tags.
4. Connect the domain in Cloudflare Pages → done, HTTPS automatic.
5. **Replace the placeholder domain** in canonical/sitemap/robots files with your real domain:
   ```bash
   cd paisatools
   # macOS: sed -i '' | Linux: sed -i
   sed -i '' 's/www.paisatools.in/yourdomain.in/g' *.html sitemap.xml robots.txt
   ```
6. Set up the email alias (hello@yourdomain) — Cloudflare Email Routing is free.

## Step 2 — Get indexed (Day 1)

1. Google Search Console → add property → submit `sitemap.xml`.
2. Bing Webmaster Tools → same (imports from GSC in one click).
3. Request indexing manually for the 7 calculator pages.

## Step 3 — Monetize

**A. Google AdSense (main engine).** Apply after ~2-4 weeks of the site being live with some traffic. You already have everything AdSense checks: privacy policy, about, contact, original content, fast site. On approval, paste ad units into the `<div class="ad-slot">` placeholders (one per page, add a second mid-content unit later). Finance is India's highest-RPM niche: **₹150–400 per 1,000 pageviews** is typical once traffic matures.

**B. Affiliate income (faster money, higher per-user value).** Add "Open a free demat account" / "Compare loans" buttons near results:
- Broker referrals (Upstox, Angel One, 5paisa via their partner programs, or aggregators like EarnKaro/Cuelinks/INRDeals): **₹300–800 per funded account**
- Credit card referrals via BankBazaar/Paisabazaar partner programs: **₹500–1,500 per approval**
- Best placements: EMI page → loan offers; SIP/lumpsum pages → demat accounts; tax page → tax-filing services (Cleartax/Tax2Win affiliate).

**C. Later (10K+ monthly visitors):** replace AdSense with a premium ad network (Ezoic, Mediavine Journey, Raptive) for 1.5–3× RPM.

## Step 4 — Traffic plan (the actual work)

SEO is the whole game. Calculators earn links and rank because they're useful.

**Weeks 1–4:** Publish 2 articles/week targeting long-tail keywords (write them with Claude, verify numbers with your calculators):
- "₹50,000 salary in-hand after tax FY 2026-27"
- "SIP of ₹5,000 for 20 years — how much will I get?"
- "₹30 lakh home loan EMI for 10/15/20 years"
- "PPF vs ELSS vs FD comparison 2026"
- "GST rate list 2026 by category"
Each article links to the relevant calculator; each calculator already links back. This internal mesh is how calculator sites rank.

**Ongoing (30 min/day):** Answer money questions on Quora, Reddit (r/IndiaInvestments, r/personalfinanceindia), and Twitter/X — genuinely helpful answers with your calculator linked. This is where the first 1,000 visitors come from, and those visits kick-start rankings.

**Month 2+:** Make 30-60s Instagram Reels / YouTube Shorts ("Your ₹15L salary = this much tax — link in bio"). Finance shorts in Hindi/Hinglish get outsized reach and cost nothing.

## The math to ₹7.5 lakh/year (₹62,500/mo)

| Stream | Assumption | Monthly |
|---|---|---|
| AdSense/Ezoic | 200K pageviews × ₹250 RPM | ₹50,000 |
| Broker affiliate | 25 accounts × ₹500 | ₹12,500 |
| Card/loan/tax affiliate | 10 conversions × avg ₹800 | ₹8,000 |
| **Total** | | **₹70,500** |

**Realistic timeline:** months 1–3: near ₹0 (indexing period) → month 6: ₹5–15K/mo → month 12: ₹25–50K/mo → months 15–24: ₹60K+/mo. The variables that decide speed: publishing consistency (2+ articles/week) and distribution (Quora/Reddit/Shorts). The site itself is no longer the bottleneck — it's finished.

**Total cash cost to run:** domain ₹800/yr. That's it. Hosting, SSL, email — all free tiers.

## Growth levers when you're ready

1. More calculators = more keywords: SWP, NPS, gratuity, HRA exemption, salary in-hand, RD, sukanya samriddhi, car loan vs lease. Copy any existing page as a template — sliders, donut and FAQ blocks are reusable.
2. Hindi versions of top pages (`/hi/`) — half the search volume, a tenth of the competition.
3. A free "Tax Regime Cheat Sheet" PDF for email capture → newsletter → sponsorships.

## Keeping it accurate (important)

- **Every Budget (Feb 1):** update tax slabs in `income-tax-calculator.html` (the `NEW_SLABS`/`OLD_SLABS` arrays) and the slab tables/guide.
- **Every quarter:** check PPF rate (currently 7.1%) — one number in `ppf-calculator.html`.
- Accuracy is your moat. Wrong numbers = lost trust = lost rankings.
