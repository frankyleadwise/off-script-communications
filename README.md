# Off-Script Communications

Landing page for Tayler Bungo — high-stakes communication & public-speaking coaching
(the Off-Script Method™). Static single-page site, deployed via GitHub Pages.

**Live:** https://frankyleadwise.github.io/off-script-communications/

## Design
"Stage Light" direction — light base, bold Bricolage Grotesque display, hot coral accent,
JetBrains Mono labels, "off-script" teleprompter motif. Deliberately distinct from the
warm-serif house style used on other client sites.

## Notes
- `index.html` — entire site (self-contained; headshot embedded, no build step)
- `assets/og-image.jpg` — social-share preview card
- Contact form posts via Formspree AJAX. **Set the real endpoint** in the form `action`
  (currently `https://formspree.io/f/REPLACE_FORM_ID`). Includes honeypot + timing + validation.
- Pricing intentionally omitted ("discussed on your free call").
- When a custom domain is added to this repo, GitHub auto-redirects the github.io URL;
  update canonical/OG URLs in `index.html` to the new domain.
