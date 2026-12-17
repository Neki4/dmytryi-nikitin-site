# Dmytryi Nikitin — website

Static landing page: websites, Google Ads and AI assistants for small businesses in Ireland.
No build step: plain HTML, CSS and JS.

## Deploy on Cloudflare Pages
- Framework preset: **None**
- Build command: *(leave empty)*
- Build output directory: `/`

`_headers` sets security headers and caching for fonts and images.

## After the domain is live
1. Web3Forms dashboard: change the allowed domain from `localhost` to the real domain, then send a test enquiry.
2. In `index.html`, make `og:image` an absolute URL (`https://<domain>/img/og.png`) and add `<meta property="og:url" content="https://<domain>/">`.

## Content
- Client reviews: add real ones to the `revs` array in `index.html`; the section stays hidden while it is empty.
