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
| Tool pages (`tech-audit.html`, `round-timer.html`, etc.) | Standalone JavaScript side projects, marked noindex |

## Deploying

GitHub Pages serves the `master` branch at the custom domain in `CNAME` (jamiekneiss.com). Push to `master` and the site updates in a minute or two.

## Things to update together

- **Domain change:** update `canonical` and `og:url` tags, the JSON-LD block in `index.html`, `robots.txt`, `sitemap.xml`, and the Web3Forms `redirect` field in the contact form.
- **Phone number:** appears in `index.html` (nav, contact section, JSON-LD), `case-studies.html`, and `thanks.html`.
