# Shree Enterprise website

Gujarati static website for Shree Enterprise, Palanpur. The repository root contains the GitHub Pages homepage and both service pages.

## Pages

- Main service chooser: `index.html`
- Courier and logistics: `courier-service.html`
- RTO and vehicle services: `rto.html`

The pages use relative links and assets, so they work at the project site URL: <https://inick9.github.io/SHREE-ENTERPRISE/>.

## GitHub Pages setup

In the repository settings, open **Pages** and set **Build and deployment** to **Deploy from a branch**, select the `main` branch and the `/(root)` folder, then save. GitHub Pages serves the root `index.html` at the project URL.

After publishing, the service pages are available at:

- <https://inick9.github.io/SHREE-ENTERPRISE/courier-service.html>
- <https://inick9.github.io/SHREE-ENTERPRISE/rto.html>

## Site files

- `index.html`: homepage and service links
- `courier-service.html`: courier enquiry form and WhatsApp message flow
- `rto.html`: RTO service page
- `styles.css`: RTO page styling
- `script.js`: RTO navigation and WhatsApp enquiry form
- `assets/`: shared logo and other assets

The courier page includes its own styles and enquiry script. WhatsApp enquiries use the business number configured in the page scripts.
