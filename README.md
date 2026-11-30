# Trinity Crew website

Static site (HTML + CSS, no build step). One-page site (`index.html`) plus `privacy-policy.html`. Menu links scroll to sections.

## Before going live
1. Search every file for `TODO` and `[add]` and fill in the gaps (Dan's story, privacy policy, and testimonials (the section is hidden in a comment in `index.html` until you have some)).
2. Add photos to `images/` and replace each "Photo to add" box with `<img src="images/name.jpg" alt="describe it">`. Add `images/og-image.jpg` (1200x630) for link previews.
3. Contact form: create a free form at formspree.io and replace `YOUR_FORM_ID` in `contact.html`.
4. Confirm the "same working day" reply promise and service area ("London and across the UK") are true.
5. Delete the `CNAME` file if you are not using the custom domain on GitHub Pages.

## Images
Already included in `images/`: logo, logo-mark (white icon for the header), favicon, og-image (link preview), dan.jpg, 21 gallery photos and 8 client logos. To add a gallery photo, drop a JPG in `images/gallery/` and copy a `<figure>` line in the Our work section. Higher-resolution originals would look sharper on big screens.

## Publish on GitHub Pages
Repo > Settings > Pages > Deploy from a branch > `main` / root. Custom domain: `trinitycrew.co.uk`. Delete `CNAME` if not using it.
