# Deploy Homelabi to Cloudflare Pages with GitHub

Production domain: **https://homelabi.dev**

This is a static website. It does not need a database, application server, or direct access to the lab servers. The recommended setup is GitHub integration so every push to the production branch can trigger a new deployment.

## 1. Create the GitHub repository

Create a **public** repository named `homelabi-portfolio` with this description:

> Professional IT infrastructure, networking, cybersecurity, and automation portfolio.

Do not initialize it with a README, license, or `.gitignore` because this project already includes its own README.

Upload/push the complete contents of this project to the repository root. The root must contain `index.html`, `style.css`, `_headers`, `404.html`, `robots.txt`, `sitemap.xml`, `favicon.svg`, and the `projects/` directory.

## 2. Connect GitHub to Cloudflare Pages

1. In the Cloudflare dashboard, open **Workers & Pages**.
2. Choose **Create application** and select **Pages** / **Connect to Git**.
3. Connect or authorize the GitHub account if prompted.
4. Select `homelabi-portfolio`.
5. Set the production branch to `main`.
6. Choose **None** as the framework preset.
7. Set the build command to `exit 0` (the site is static and has no compilation step).
8. Set the build output directory to `.` (the repository root).
9. Deploy the site.
10. Confirm the generated `*.pages.dev` preview works before attaching the custom domain.

The exact labels in the Cloudflare dashboard may vary slightly as the interface changes.

## 3. Attach homelabi.dev

1. In the Pages project, open **Custom domains**.
2. Select **Set up a custom domain**.
3. Enter `homelabi.dev` and follow Cloudflare's activation flow.
4. Because `homelabi.dev` is already registered with Cloudflare and its nameservers are confirmed, Cloudflare should be able to manage the apex-domain DNS record in the same zone.
5. Wait for the domain and HTTPS certificate to become active, then test `https://homelabi.dev`.
6. Optionally add `www.homelabi.dev` as another custom domain and configure a redirect to the apex domain.

Do not manually add a Pages CNAME before associating the domain with the Pages project in the dashboard. Follow the Custom Domains flow so Cloudflare creates/validates the correct record.

## 4. Protect existing lab services

The portfolio links to these independent services:

- `https://glpi.homelabi.dev`
- `https://wazuh.homelabi.dev`
- `https://rmm.homelabi.dev`

Keep their existing DNS records, origin certificates, authentication, and MFA configuration unchanged during the portfolio deployment. Adding `homelabi.dev` as the Pages custom domain should not require replacing these service records. Verify all three after deployment.

Do not enable or change proxying for these hostnames without checking their current tunnel, proxy, and TLS configuration first.

## 5. Security and launch checklist

- `_headers` applies baseline browser security headers to the static portfolio.
- HSTS is set for the portfolio host without `includeSubDomains`; no TLS setting is pushed to the lab applications.
- Test homepage, all project pages, search/filter controls, 404 page, mobile layout, and live lab links.
- Add only approved screenshots that do not expose credentials, private IPs, internal hostnames, customer data, or employer-sensitive details.
- Review project descriptions and certification names/status for accuracy.
- Add verified LinkedIn, GitHub, resume, and contact links.
- Never publish passwords, API keys, MFA recovery codes, or admin secrets.

## Rollback

Cloudflare Pages keeps prior deployments available for rollback. If a new deployment has a problem, use the Pages deployment history to restore the last known-good deployment. Do not roll back or modify the GLPI, Wazuh, or Tactical RMM servers as part of a portfolio-site rollback.
