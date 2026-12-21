# shop — shop.mohnish.xyz

Free GitHub Pages site for the personal shop, so the address bar stays on
**https://shop.mohnish.xyz/** instead of redirecting to www.mohnish.xyz/shop.

## How it works

- Source of truth stays in [mohnisshhh/info](https://github.com/mohnisshhh/info): edit `shop.html` there as before. www.mohnish.xyz and www.mohnish.xyz/shop keep working unchanged.
- `.github/workflows/sync-shop.yml` runs every 6 hours (and manually from Actions > Run workflow). It copies `shop.html` from `info`, adapts canonical/OG/Home/Shop links for the subdomain, and commits the result here as `index.html`, `shop.html` and `shop/index.html`, plus `CNAME` = `shop.mohnish.xyz`. Do not edit those generated files by hand — they will be overwritten.
- GitHub Pages: Settings > Pages > Deploy from a branch `main` / (root), custom domain `shop.mohnish.xyz`, Enforce HTTPS.
- DNS (GoDaddy): `CNAME shop -> mohnisshhh.github.io`. No subdomain forwarding. The apex A records, `www` CNAME and `shopify` CNAME are untouched.

To publish a shop edit immediately: Actions > "Sync shop page from info repo" > Run workflow.
