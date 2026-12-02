# ARPA – Renovados por Amor

Bilingual (Spanish / English), accessible and SEO-ready website for **Asociación Renovados por Amor (ARPA)**, a Guatemalan nonprofit working for children's medical care, nutrition and education.

**Live site:** https://renovadosporamor.org/

| Home | Donation page (desktop) | Donation page (mobile) |
| --- | --- | --- |
| <img width="800" height="506" alt="home-desktop" src="https://github.com/user-attachments/assets/0fd1e7a2-065a-4cf7-a3ab-e42a0b5791a9" /> | <img width="800" height="506" alt="donation-desktop" src="https://github.com/user-attachments/assets/bd17aa51-b1db-4570-b857-6883a1a05def" /> | <img width="750" height="1624" alt="donation-mobile" src="https://github.com/user-attachments/assets/39f682d1-2dcb-48a1-9516-135aa4425927" />

## What the site does

- **Bilingual content** – every page exists in Spanish (`/`) and English (`/en/`) with a language switcher and proper `hreflang` links.
- **Donation page** – bank-transfer and Binance Pay details with a one-click **copy** button on every value (clipboard API with a fallback for older browsers), a QR code, and an infographic section with charts about child health and nutrition in Guatemala (Chart.js).
- **Responsive donation cards** – on desktop each value sits on one line; on mobile the label and value stack on two lines. A small script scales the font so the longest value always fits the card edge without wrapping.
- **Forms** – volunteer and corporate-partner forms sent through [Web3Forms](https://web3forms.com/), with client-side validation and a consent line linking to the privacy policy.
- **Privacy policy** – `/privacy/` and `/en/privacy/` explain what data is collected, why, who can see it, how long it is kept and how to request deletion.
- **Custom 404 page**, `robots.txt` and an XML sitemap with language alternates.

## Tech stack

| Area | Details |
| --- | --- |
| Content / layout | Static HTML and CSS exported from WordPress + Elementor with Simply Static, then hand-edited |
| Interactivity | Vanilla JavaScript (copy-to-clipboard, text fitting, mobile menu, chart observers) |
| Charts | Chart.js |
| Fonts | Abril Fatface and Archivo (Google Fonts) |
| Forms | Web3Forms |
| Hosting | Cloudflare Pages (static, no build step) |
| Analytics | Cloudflare Web Analytics (cookie-free) |

## Accessibility (WCAG 2.2)

- Colour contrast fixes across the header, cards, buttons and charts so text meets AA contrast.
- Landmark regions and labels for screen readers, descriptive `aria-label`s on icon-only copy buttons, visible focus outlines on the copy buttons and privacy links.
- Automated check with **axe-core**: 0 violations on the 8 core pages (ES and EN) at the time of the audit.
- Still to do: manual keyboard-only and screen-reader testing.

## SEO and security

- Absolute `canonical` URLs, `hreflang` (`es-GT`, `es`, `en`, `x-default`), meta descriptions, Open Graph and Twitter card tags.
- `sitemap.xml` and `robots.txt`.
- `_headers` file for Cloudflare Pages: `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy` and `Strict-Transport-Security`.

## Project structure

```
.
├── index.html              # Home (Spanish)
├── about-us/               # About us
├── contact-us/             # Contact + volunteer / partner forms
├── donate/                 # Donation page
├── privacy/                # Privacy policy
├── en/                     # English version of every page above
├── 404.html                # Custom not-found page
├── robots.txt
├── sitemap.xml
├── _headers                # Cloudflare Pages security headers
├── images/                 # Site images
├── wp-content/             # Assets exported from WordPress (Elementor CSS/JS, uploads)
├── wp-includes/            # WordPress runtime files required by the export
└── docs/screenshots/       # Images used in this README
```

## Run it locally

The pages use root-relative paths (`/wp-content/...`), so serve the folder from its root instead of opening the files directly.

```bash
# Python 3
python -m http.server 8000
```

```bash
# or Node.js
npx serve .
```

Then open http://localhost:8000/.

## Notes

- The bank and Binance Pay details on the donation page are public by design: they only allow receiving donations.
- The Web3Forms access keys in the forms are public client-side keys. Restrict them to the site's domain in the Web3Forms dashboard.

## Image credits

Photographs from [Unsplash](https://unsplash.com/) by Amonwat Dumkrut, Bram Wouters, Esteban Benites, Julio Reynaldo, Kim Ampie, Perry Grone and Sandra Seitamaa, used under the Unsplash License. Other images belong to ARPA.

## Author

Built and maintained by **Giacomo Calianno** – [LinkedIn](https://www.linkedin.com/in/giacomo-calianno-01153719a))

## License

Site content and branding belong to Asociación Renovados por Amor (ARPA). All rights reserved.
