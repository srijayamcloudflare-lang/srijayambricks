# Deploy to Cloudflare

Website files live in `public/` (unchanged). Config files are in the root.

## Cloudflare dashboard (Git)
- Build command: (leave empty)
- Deploy command: `npx wrangler deploy`
- Root directory: `/`
- The `name` in wrangler.jsonc MUST equal the project name in Cloudflare.

## CLI
    npm install && npx wrangler login && npm run deploy
