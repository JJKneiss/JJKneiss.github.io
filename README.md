# Jamie Kneiss Web Studio

Source for https://jamiekneiss.com/, the site for Jamie Kneiss Web Studio (web design for Pittsburgh small businesses and trades).

## How it's built

- Plain HTML and one stylesheet (`assets/brand.css`). No build step, no JavaScript on the business pages.
- Fonts (Archivo, IBM Plex Mono) are self-hosted in `assets/fonts/` with metric-matched fallbacks.
- Each page sets a strict Content-Security-Policy in a `<meta>` tag. The homepage allows form posts to Web3Forms only.

## Pages

| Page | Purpose |
| --- | --- |
| `index.html` | Homepage: services, pricing, how it works, work, about, FAQ, contact form |
| `case-studies.html` | Three client case studies |
| `projects.html` | Side projects (linked from the footer) |
| `thanks.html` | Contact form redirect target (noindex) |
| `404.html` | Not-found page (noindex) |
| Tool pages (`tech-audit.html`, `round-timer.html`, etc.) | Standalone JavaScript side projects, marked noindex |

## Deploying

Hosted on Cloudflare Pages, connected to this repo. Pushing to `master` deploys to jamiekneiss.com in about a minute. Every other branch gets its own preview URL on `*.pages.dev` (kept out of search by `_headers`).

- Build command: none. Output directory: `/`.
- `_headers` sets security headers (HSTS, CSP with `frame-ancestors`, and so on) and font caching. The `<meta>` CSP tags in each page stay as a fallback.
- `404.html` is served for unknown paths.
- Cloudflare serves pages without `.html` (`/case-studies`), so canonicals and the sitemap use that form.

## Things to update together

- **Domain change:** update `canonical` and `og:url` tags, the JSON-LD block in `index.html`, `robots.txt`, `sitemap.xml`, and the Web3Forms `redirect` field in the contact form.
- **Phone number:** appears in `index.html` (nav, contact section, JSON-LD), `case-studies.html`, and `thanks.html`.
