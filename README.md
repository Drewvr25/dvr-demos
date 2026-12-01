# dvr-demos

Website redesign demos that DVR Design (Magical Mates LLC dba DVR Design) sends with cold outreach.
Each prospect gets one folder, published by a single Cloudflare Pages project.

## Layout
```
/index.html              minimal noindex landing ("DVR Design demos"), intentionally lists no prospects
/robots.txt              disallows all crawlers
/_headers                Cloudflare Pages header rule: X-Robots-Tag noindex on every path
/<prospect-slug>/        one static demo per prospect (index.html + img/)
  aplin-scott-dentistry/ Marci Aplin-Scott Dentistry, Redmond OR
```
Demo URL pattern: `https://<pages-domain>/<prospect-slug>/`

## Add a new demo
1. Create a folder named with a lowercase, hyphenated slug (e.g. `davis-tire-towing/`).
2. Put a self-contained static site in it: `index.html` plus assets, using **relative** paths (`img/hero.jpg`, not `/img/hero.jpg`).
3. Keep `<meta name="robots" content="noindex">` in each demo's `<head>` and the "Demo redesign by DVR Design" footer note.
4. Do not add the new slug to the root `index.html`; prospects should not be able to find each other's demos.
5. Commit and push to `main`. Cloudflare Pages deploys automatically in about a minute.

## Cloudflare Pages settings
- Connect this repo in Cloudflare dashboard → Workers & Pages → Create → Pages → Connect to Git.
- Production branch: `main`
- Framework preset: None
- Build command: *(leave empty)*
- Build output directory: `/` (repo root)
- Optional: add a custom domain such as `demos.<your-domain>` under the project's Custom domains tab.

## Rules for demo content
- Only real facts from the prospect's own site. No invented credentials, prices, insurance, awards or reviews.
- Placeholders must be clearly labeled. Use stock (Unsplash) or generated images.
- Appointment and contact forms are demo-only and must not send anything.
