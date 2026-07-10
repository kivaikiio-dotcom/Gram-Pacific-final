# Gram Pacific Inc. — Website + Talent OS Platform (V4)

Single-file web application for Gram Pacific Inc., a managed remote staffing company serving SMEs in the United States, Canada, Australia, and the United Arab Emirates.

## What's inside

- **Four country experiences**: /us, /ca, /au, /ae with local currencies (USD, CAD, AUD, AED) applied across pricing, the calculator, all 91 role pages, and the blog. Visitors are auto-routed by time-zone/language detection, with a flag switcher in the nav; the choice is remembered.
- **Clean URLs, no #**: /us/services, /ae/role/grant-writer, /ca/post/true-cost-of-hiring-2026, powered by the History API. Canonical + hreflang tags update per page and country; sitemap.xml lists all 416 country URLs with hreflang alternates.
- **Public site**: animated home (role rotator, marquee, scroll reveals), sortable 91-role directory (Popularity / By category / A to Z), two-tier pricing with calculator, blog (6 articles), careers with 91 tappable tracks, contact hub (WhatsApp, call, email, socials), FAQ chatbot with human handoff.
- **Talent OS demo** (Log in): Admin Control (including the Role Visibility switchboard that controls which career tracks are public), SME Client Portal, Talent Portal.

## Hosting (important for clean URLs)

- **Recommended: Cloudflare Pages or Netlify (free).** The included `_redirects` file serves index.html with HTTP 200 for every URL, which is ideal for SEO/AIO.
- **GitHub Pages**: works via the included `404.html` fallback. Users and JS-executing crawlers are fine, but deep URLs return HTTP 404 status. Good for staging, not ideal for production SEO.
- Update the domain in sitemap.xml, robots.txt, and the hreflang tags if not using www.grampacific.com.

## Before launch

- Replace the placeholder phone/WhatsApp number +1 (206) 555-0142 everywhere.
- Claim/update the social URLs (linkedin.com/company/grampacific, instagram/facebook/x @grampacific).
- Local prices are fixed marketing rates (C$4,100/C$5,500, A$4,550/A$6,100, AED 11,000/AED 14,700). Adjust in the COUNTRIES config in index.html if strategy changes.

© 2026 Gram Pacific Inc.
