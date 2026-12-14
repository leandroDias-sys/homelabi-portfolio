# Homelabi — U.S. Technical Portfolio

Static, responsive technical portfolio in American English (en-US), prepared for deployment at **https://homelabi.dev**.

## Contents

- `index.html` — portfolio homepage and live lab links
- `style.css` — responsive styling
- `projects/` — 17 individual technical project profiles
- `_headers` — Cloudflare Pages security headers
- `404.html` — custom not-found page
- `robots.txt` and `sitemap.xml` — search engine discovery
- `favicon.svg` — Homelabi icon
- `DEPLOY-CLOUDFLARE.md` — deployment and DNS checklist

## Live lab environments

- GLPI: https://glpi.homelabi.dev
- Wazuh: https://wazuh.homelabi.dev
- Tactical RMM: https://rmm.homelabi.dev

These are separate services. Their authentication, MFA, DNS records, and origin certificates must remain managed independently from the public portfolio.

## Local preview

Open `index.html` in a browser. Keep `style.css`, `_headers`, `favicon.svg`, and the `projects/` directory in the same folder.

## Deployment

Follow [DEPLOY-CLOUDFLARE.md](DEPLOY-CLOUDFLARE.md). The portfolio is static and does not require direct access to the lab servers. Never publish credentials, private IP addresses, internal hostnames, customer information, or employer-sensitive screenshots.

## Content status

Project profiles distinguish personal lab work, professional experience, training, and exploration. Diagrams are conceptual and are not live network maps. Review all descriptions and add approved screenshots, professional links, resume, and contact details before public launch.
