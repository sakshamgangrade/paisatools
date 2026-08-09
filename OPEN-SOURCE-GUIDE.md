# Open-Sourcing PaisaTools — Step-by-Step (Zero to Live)

Everything is already prepared in this folder: `LICENSE` (MIT, your copyright), `README.md`, `CONTRIBUTING.md`, `.gitignore`, and your name in every page's footer. You only need to follow the steps below. No coding required — Path A uses only your browser.

## First, understand "open source under my ownership" (1 minute)

- **You keep the copyright.** The LICENSE file says "Copyright (c) 2026 Saksham Gangrade". Open-sourcing never transfers ownership.
- **MIT license** = anyone may use/modify/redistribute the code, but must keep your copyright notice. This is the license used by most popular projects.
- **What you keep exclusively:** the PaisaTools name and logo (noted in the LICENSE), your domain, your GitHub repo (only you can merge changes), and all ad/affiliate revenue from YOUR hosted site.
- **Trade-off to accept:** someone can legally clone the code and run their own version (with attribution, under a different name). Your moat is the domain, SEO rankings, and freshness of rates — not code secrecy.
- **If that trade-off bothers you:** switch to AGPL-3.0 (forks must also stay open source) — on GitHub you can pick it when adding a license. MIT is the friendlier, standard choice.

---

## PATH A — Browser only (recommended, ~25 minutes)

### Step 1 — Create a GitHub account (5 min)
1. Go to **github.com** → Sign up.
2. Use sakshamgangrade1234@gmail.com, pick a username (e.g. `sakshamgangrade`) — this becomes part of your site URL.
3. Verify the email. Choose the Free plan.

### Step 2 — Create the repository (2 min)
1. Click **+** (top-right) → **New repository**.
2. Repository name: `paisatools`
3. Description: `Free, open-source financial calculators for India — SIP, EMI, Income Tax, GST, FD, PPF`
4. Select **Public**. Do NOT tick "Add a README" (you already have one).
5. Click **Create repository**.

### Step 3 — Upload the site (5 min)
1. Unzip `paisatools-website.zip` on your computer.
2. On the empty repo page, click **"uploading an existing file"**.
3. Open the unzipped `paisatools` folder, select **ALL files inside it** (Ctrl/Cmd+A) and drag them into the browser window. (Drag the files, not the folder itself — the site must sit at the repo root.)
4. Commit message: `Initial release` → click **Commit changes**.
5. Check: the repo home page should now show your README with the calculator table, and a "MIT license" badge in the right sidebar (GitHub detects the LICENSE file automatically).

### Step 4 — Go live with GitHub Pages, free hosting (3 min)
1. In the repo: **Settings → Pages** (left sidebar).
2. Under "Build and deployment": Source = **Deploy from a branch**, Branch = **main**, Folder = **/ (root)** → **Save**.
3. Wait 1–2 minutes, refresh: you'll see **"Your site is live at https://sakshamgangrade.github.io/paisatools/"**.
4. Open it, click through every calculator, move sliders. It's live on the internet, free, forever.
5. Edit `README.md` (pencil icon on GitHub) and replace `sakshamgangrade` with your username so the live link works.

### Step 5 — Make the repo look professional (5 min)
1. Repo home → ⚙️ next to "About" (right side): add the live URL as Website, and topics: `india` `finance` `calculator` `sip` `income-tax` `open-source`.
2. **Settings → General**: ensure Issues is ticked (people can report bugs).
3. **Releases** (right sidebar) → **Create a new release** → Tag: `v1.0.0`, Title: `PaisaTools 1.0 — 7 calculators for FY 2026-27` → Publish. This timestamps version 1 publicly under your name.
4. Optional protection: **Settings → Branches → Add branch ruleset** → require pull requests before merging into `main`. Now nobody (including future contributors) can change your site without your approval.

### Step 6 — Custom domain (30 min, ~₹800/yr — needed before AdSense)
AdSense won't approve a `github.io` subdomain, so do this before monetizing:
1. Buy a domain (Cloudflare / GoDaddy / Hostinger — e.g. `paisatools.in` or your own name if taken).
2. In your repo: **Settings → Pages → Custom domain** → type `www.yourdomain.in` → Save.
3. At your domain registrar, add DNS records:
   - `CNAME` record: name `www` → value `sakshamgangrade.github.io`
   - Four `A` records: name `@` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
4. Back in GitHub Pages settings, tick **Enforce HTTPS** (appears after DNS propagates, up to 24h).
5. Update the placeholder domain inside the site files. Easiest: tell me your domain and I'll update all canonicals/sitemap/robots and re-zip; or edit on GitHub, or run locally:
   `sed -i '' 's/www.paisatools.in/www.yourdomain.in/g' *.html sitemap.xml robots.txt`

### Step 7 — Switch on the money engine
Follow `MONETIZATION.md` in this folder: Google Search Console (day 1), content publishing (weekly), AdSense application (week 3–4), affiliate links. The open-source repo actually HELPS here: a public GitHub with stars is a credibility signal, contributors keep rates updated for you, and "open source & privacy-first" is a marketing angle none of the big calculator sites have.

---

## PATH B — Git command line (if you install Git later)

```bash
cd path/to/paisatools
git init
git add .
git commit -m "Initial release"
git branch -M main
git remote add origin https://github.com/sakshamgangrade/paisatools.git
git push -u origin main
```
Then continue from Step 4 above. Future updates: edit files → `git add . && git commit -m "Update PPF rate" && git push` — the live site updates automatically in ~1 minute.

---

## Ongoing ownership checklist

- **You are the sole maintainer**: only you can merge PRs and push to `main`.
- **Review every PR's numbers** against official sources before merging — your reputation rides on accuracy.
- **Feb 1 every year (Budget day):** update tax slabs, then publish a release (e.g. `v2.0.0 — FY 2027-28 slabs`). Being first to update = traffic spike.
- **Keep `MONETIZATION.md` out of the public repo if you prefer** (delete it from GitHub after upload; it stays on your computer). Nothing breaks either way.
- If the project grows: add a `CODE_OF_CONDUCT.md`, enable GitHub Discussions, and pin a "good first issue" for new contributors.
