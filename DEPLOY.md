# Publish teamgomezrosillo.com for free (GitHub Pages)

Cost: $0. Your domain stays registered at Squarespace ($15/yr, as now). Only its DNS records change.
⚠ = a step only you can do. Plan on 30–45 minutes plus up to 24 hours for DNS/HTTPS to settle.

## 1. Put the site on GitHub ⚠
1. Create a free account at github.com (or sign in).
2. **New repository** → name it `teamgomezrosillo.com` → **Public** (free Pages needs a public repo; the site is public anyway) → Create.
3. On the empty repo page click **uploading an existing file**, then drag in **everything in this folder**: `index.html`, `privacy.html`, `404.html`, `CNAME`, `robots.txt`, `sitemap.xml`, and the `assets` and `value` folders. Commit.
4. Repo **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main` / `(root)` → Save.
   The site appears at `https://<your-username>.github.io/teamgomezrosillo.com/` within a minute or two — check it.

## 2. (Recommended) Verify the domain on GitHub ⚠
GitHub profile → **Settings → Pages → Add a domain** → `teamgomezrosillo.com`. GitHub shows a TXT record; add it in Squarespace DNS (step 3) and click **Verify**. This stops anyone else from claiming your domain on GitHub.

## 3. Point the domain at GitHub (Squarespace) ⚠
Squarespace → Domains → teamgomezrosillo.com:
1. **Website** tab → **Domain forwarding** → delete the rule that forwards to the C21 site.
2. **DNS** tab → **Custom records** → add:

| Type | Host | Data |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | `<your-username>.github.io` |

3. **Do not touch** the MX / email records (your @teamgomezrosillo.com email).
4. If Squarespace left any other A or CNAME records for `@` or `www` (from forwarding or an old site), remove them; extra records block HTTPS.

## 4. Turn on HTTPS ⚠
Back in the repo **Settings → Pages**: the custom domain should read `teamgomezrosillo.com` (from the CNAME file). When the DNS check passes, tick **Enforce HTTPS** (can take up to a day to become available).

## 5. Connect the valuation tool and booking page
After the Lead Hub is deployed (see the Lead Hub's HUB_SETUP.md):
- In `index.html` and `value/index.html`, set `HUB_URL` to the web-app URL ending in `/exec`.
- In `index.html`, set `BOOKING_URL` to your Google Calendar booking page.
- Upload the two changed files to GitHub (repo → file → ✏️ Edit, or upload again). Live in a minute.
Until then the site shows "Call us for your free valuation" with both phone numbers.

## 6. Use these addresses in marketing
- Home page: `https://teamgomezrosillo.com`
- QR codes, ads, postcards: `https://teamgomezrosillo.com/value?src=<campaign>` (add `&lang=es` for Spanish pieces). The campaign tag flows into the Lead Hub's Funnel tab.
- Privacy policy (Google Play listing): `https://teamgomezrosillo.com/privacy.html`

## Optional
- **Logo:** to use your real logo instead of the drawn house mark, upload it as `assets/logo.png` and ask Claude to switch the header to it.
- **Team photo:** upload `assets/team-photo.png` — it appears automatically in "Your team", scaled to fit, never cropped.
- **Edits:** text lives in `index.html`; each sentence has its Spanish version right next to it in `data-es="…"`.
- **Before publishing, confirm:** the "50+ transactions closed" figure and the city list under "Where we work".
