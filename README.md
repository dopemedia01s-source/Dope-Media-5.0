# Dope Media website

Static site (no build step). Open `index.html`, or host the folder on GitHub Pages.

## Files
- `index.html` – the home page (styles and scripts are inline, so one file to edit)
- `privacy.html`, `terms.html`, `refund.html` – legal pages (shared styles in `assets/legal.css`)
- `assets/` – images, reel videos, favicon and logo. Replace the media but keep the file names, or update the paths in `index.html`.

## Before you launch
1. **Set your real domain.** The canonical tags, Open Graph tags and JSON-LD use the placeholder `https://YOUR-DOMAIN.com`. Replace it in `index.html`, `privacy.html`, `terms.html` and `refund.html`:
   `sed -i 's#https://YOUR-DOMAIN.com#https://yourdomain.com#g' index.html privacy.html terms.html refund.html`
   (The deploy workflow prints a warning while the placeholder is still there.)
2. **Replace the client reviews.** The review wall holds sample text. Use real testimonials, with the client's permission.
3. **Check the legal pages** with a lawyer or accountant, and confirm the payment, refund and 48-hour turnaround terms match how you actually work.

## Forms
The enquiry and free-audit forms validate the details, then open WhatsApp with the message filled in (number set by `WAN` in the script at the bottom of `index.html`). Nothing is stored on a server.

## Deploy with GitHub Actions
1. Push this folder to a repository's `main` branch (keep `.github/workflows/deploy.yml`).
2. In the repository go to Settings → Pages → Source and choose **GitHub Actions**.
3. Every push to `main` now publishes the site. Check progress in the Actions tab; the URL appears in the deploy job.
