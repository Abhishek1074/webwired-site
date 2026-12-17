# Webwired — webwired.site

Website for Webwired, a full-stack development studio by Abhishek Saxena.
Live at **https://webwired.site**.

## How it is hosted
- Static site in `public/`, served by a Cloudflare Worker (`wrangler.jsonc`).
- Cloudflare is connected to this repository: every push to `main` deploys automatically.
- Domain `webwired.site` is registered at GoDaddy, with DNS on Cloudflare.
- The enquiry form posts to Web3Forms and emails new enquiries.

## Making changes
1. Edit files in `public/` (the whole page is `public/index.html`).
2. Commit and push to `main`.
3. Cloudflare redeploys within a minute or two (see Workers & Pages → Deployments).

## Files
| Path | Purpose |
|---|---|
| `public/index.html` | The website (styles and script included) |
| `public/thanks.html`, `public/404.html` | Form thank-you page, not-found page |
| `public/demo/*` | Live demo builds of the four projects (see `demo-src/README.md`) |
| `public/images/work/*.webp` | Project screenshots shown in the Work section |
| `public/images/og.jpg` | Preview image for links shared on social media |
| `public/favicon.svg`, `public/apple-touch-icon.png` | Site icons |
| `public/robots.txt`, `public/sitemap.xml` | Search engine files |
| `public/_headers` | Security and caching headers |

_Deployed automatically by Cloudflare Workers Builds._
