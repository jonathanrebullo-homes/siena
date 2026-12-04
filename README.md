# Siena by Crown Asia

Marketing site for Siena by Crown Asia, Villar City, Bacoor.
Live at https://siena.rebullojonathan.com

## How this deploys

The site lives in `public/`. Cloudflare Workers Builds watches the `main`
branch and redeploys the `sienajr` Worker on every push — there is nothing
to upload by hand.

Deploy command:

    npx wrangler deploy --name sienajr --assets public --compatibility-date 2026-12-04

Only `public/` is published. Anything outside it, including this README and
the git history, stays private.

## Where the numbers come from

| Figure | Source |
| --- | --- |
| House-and-lot computations, 7 Premium and Signature models | Official Crown Asia sheets, 26 November 2026 |
| Lot-only prices, 13 lots | Official Crown Asia sheets, 12 November 2026 |
| Project facts (5.9 ha, 159 lots, 40% open space, Q4 2028) | Crown Asia fact sheet |

Total contract price = fixed house price + (lot area × ₱50,000). Verified
against all 38 official sheets with no deviation.

Prices change. Update them here and the live site follows.
