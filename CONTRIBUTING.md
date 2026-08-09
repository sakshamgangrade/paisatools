# Contributing to PaisaTools

Thanks for helping make financial planning easier for India!

## Ways to contribute

1. **Report a wrong number** — open an Issue with your inputs, the result you got, and the result you expected (with source, e.g. bank statement or IT portal).
2. **Add a calculator** — copy an existing page (e.g. `fd-calculator.html`) as a template; it contains all shared CSS/JS inline. Keep the pattern: inputs panel → results panel → formula section → FAQ (with matching JSON-LD).
3. **Update rates** — after each Budget or quarterly small-savings notification, with a link to the official source.
4. **Translate** — Hindi versions of pages under `/hi/` are very welcome.

## Rules

- **Zero dependencies.** No frameworks, no CDNs, no build step. Each page must work as a single offline file.
- **Show the formula.** Every calculator page must display its formula and assumptions.
- **Cite official sources** for any rate/slab change (incometax.gov.in, finmin notifications, RBI).
- Keep PRs focused — one calculator or one fix per PR.

## Testing

Open the page in a browser, move every slider, type edge values (0, huge numbers), and verify against a known reference (bank calculator, Groww/ClearTax, or hand calculation). State your reference values in the PR description.

## Conduct

Be kind and assume good faith. Financial topics attract strong opinions; keep discussions factual and sourced.
