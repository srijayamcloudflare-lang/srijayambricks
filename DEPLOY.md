# Deploy to Cloudflare

The site itself (index.html, assets/, sitemap.xml, robots.txt) is unchanged.
Only Cloudflare config files were added.

## Option A – Wrangler CLI
    npm install
    npx wrangler login
    npm run deploy

## Option B – Git (Workers Builds / Pages)
- Connect the repo in Cloudflare dashboard -> Workers & Pages -> Create.
- Workers Builds: build command: (empty) ; deploy command: `npx wrangler deploy`
- Pages: build command: (empty) ; output directory: `/`

## Custom domain
Workers & Pages -> your project -> Settings -> Domains & Routes -> add
`www.srijeyambricks.com` (the canonical/sitemap URLs already use it).
Add a redirect from the apex `srijeyambricks.com` to `www` in Cloudflare Rules.
