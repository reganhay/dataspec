# DataSpec

Paste a data header and example rows, describe the dataset, and export a `.dataspec.json` / `.md`
data structure file that tells Claude how to generate realistic fake data for it.

Installable PWA served by a Cloudflare Worker (static assets) at https://dataspec.reganhay.com

- App files: `public/`
- Cloudflare config: `wrangler.jsonc`
- Deploys automatically on every push to `main` (Workers Builds).
- After changing app files, bump `CACHE` in `public/sw.js` (e.g. `dataspec-v2`) so installed copies refresh.
