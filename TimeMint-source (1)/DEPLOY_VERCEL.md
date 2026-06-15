# Deploy TimeMint to Vercel

This project is a TanStack Start app originally targeting Cloudflare Workers.
Vercel deployment runs as a **static SPA** — any `createServerFn` / API routes
will NOT execute on Vercel. If you need SSR or server functions, deploy to
Cloudflare instead (`bunx wrangler deploy`).

## Steps

1. Copy `vercel.json` and `.vercelignore` into the project root.
2. Push the project to a GitHub repo.
3. In Vercel: **Add New → Project → Import** your repo.
4. Framework Preset: **Other**. Leave Build/Install commands empty (read from `vercel.json`).
5. Click **Deploy**.

## What `vercel.json` does

- `buildCommand`: `bun run build` → runs `vite build`
- `outputDirectory`: `dist/client` → Vite's client bundle
- `rewrites`: SPA fallback so client routes load on refresh

## If the build fails

- Ensure `bun` is detected (Vercel auto-detects via `bun.lock`).
  Otherwise change `installCommand` to `npm install` and `buildCommand` to `npm run build`.
- If the build output path differs, update `outputDirectory` accordingly
  (check the `dist/` folder after a local `bun run build`).
