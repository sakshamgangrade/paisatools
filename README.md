# ₹ PaisaTools

**Free, fast, open-source financial calculators for India.** No signup, no tracking of your inputs, no dependencies — every page is a single self-contained HTML file that works offline.

**Live site:** https://sakshamgangrade.github.io/paisatools/ *(update after enabling GitHub Pages)*

## Calculators

| Tool | Highlights |
|---|---|
| [SIP Calculator](sip-calculator.html) | Annual step-up support, exact month-by-month compounding |
| [EMI Calculator](emi-calculator.html) | Year-wise amortization schedule |
| [Income Tax Calculator](income-tax-calculator.html) | FY 2026-27, new vs old regime, 87A rebate + marginal relief + surcharge |
| [GST Calculator](gst-calculator.html) | Add/remove GST, CGST/SGST split |
| [FD Calculator](fd-calculator.html) | Bank-style quarterly compounding |
| [PPF Calculator](ppf-calculator.html) | Current 7.1% rate, year-wise schedule |
| [Lumpsum Calculator](lumpsum-calculator.html) | Inflation-adjusted real value |

## Why another calculator site?

- **Accurate:** slabs and rates verified against Budget 2026 and the latest Ministry of Finance small-savings notification; formulas match banks/AMCs.
- **Private:** all math runs in your browser. Nothing you type leaves your device.
- **Fast:** zero JavaScript frameworks, zero external requests, system fonts. Each page is one file.
- **SEO-ready:** FAQ schema, sitemap, canonical tags included.

## Run locally

No build step. Clone and open any `.html` file in a browser:

```bash
git clone https://github.com/sakshamgangrade/paisatools.git
cd paisatools && open index.html
```

## Deploy your own

Works on any static host: GitHub Pages (Settings → Pages → deploy from `main`), Cloudflare Pages, Netlify, Vercel. Then replace the placeholder domain in canonicals:

```bash
sed -i '' 's/www.paisatools.in/yourdomain.in/g' *.html sitemap.xml robots.txt   # macOS
sed -i 's/www.paisatools.in/yourdomain.in/g' *.html sitemap.xml robots.txt      # Linux
```

## Contributing

Bug reports and PRs welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). Highest-value contributions: new calculators (SWP, NPS, gratuity, HRA exemption, RD), Hindi translations, and rate updates after each Budget.

## Updating rates

- **Every Union Budget (Feb 1):** tax slab arrays `NEW_SLABS` / `OLD_SLABS` in `income-tax-calculator.html`, plus the slab tables.
- **Every quarter:** PPF rate default in `ppf-calculator.html` (Ministry of Finance notification).

## License

[MIT](LICENSE) © 2026 Saksham Gangrade. Use it, fork it, learn from it — attribution required. The PaisaTools name/logo are not part of the license.

## Disclaimer

Educational estimates only — not financial, tax or investment advice. See [disclaimer](disclaimer.html).
