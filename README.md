# Dessert On Wheel

Original static HTML / CSS / vanilla JavaScript website. 

## Files
- `index.html`: homepage, category tabs, brand story, promos, gallery, hours, reviews, FAQ.
- `pages/about.html`, `pages/menu.html`, `pages/contact.html`, `pages/404.html`: requested pages.
- `404.html`: GitHub Pages custom error page. For deep missing paths under a project URL, relative asset resolution may require configuring a project-specific base path.
- `css/style.css`: all authored styles and responsive rules.
- `js/site.js`: vanilla JS interactions.
- `assets/`: compressed business images, original scallop mask, final menu PDF. `assets/fonts/` documents the external Google Fonts dependency; fonts are not bundled.
- `DESIGN-SPEC.md`, `ASSETS.md`: reference analysis and provenance.

## Editing / launch notes
All 48 products are authored in `pages/menu.html`; homepage features are in `index.html`. Update prices in both if applicable. `assets/menu.pdf` is the supplied draft rate sheet. Replace it after owner approval. Opening hours, rating and review count are a snapshot and should be confirmed periodically. WhatsApp links are enquiries, not a checkout system. Contact form opens a composed WhatsApp message; it does not store or send a message automatically. The social follow button replaces newsletter functionality (no subscription system exists). No unverified offers, images or videos are claimed. Confirm permission to reuse supplied social story photos before public launch. Replace representative photos with official, product-specific high-resolution shots as available.

## QA
Relative HTML image, stylesheet, JS, and page links checked; 48 menu rows confirmed; JavaScript syntax checked. Chromium fixture tests at 1440px and 390px exercised featured tabs, menu filters/search, gallery dialog, review carousel and mobile navigation; no JavaScript errors observed in these fixture tests. Normal local-page navigation was blocked by the execution environment, so fixture tests inline local resources and exclude live Google Fonts/maps. External integrations and actual GitHub Pages hosting have not been tested or deployed. See DESIGN-SPEC.md for fidelity limits.

## Version 2
The homepage hero uses two original supplied waffle cutouts and an inline cream scallop, no external mask needed. Display font is Fraunces and body font is DM Sans, loaded via Google Fonts; offline Georgia/Arial fallbacks apply. The two dots select the hero image. The menu and deployment process remain unchanged.


## Version 3 update
Fraunces is used for all text including body, navigation, buttons and headings. The font is requested from Google Fonts; Georgia is the offline fallback. No font binary is distributed. The default hero is the supplied Waffle No BG(1).png (stacked chocolate waffles), converted to transparent WebP; Waffle Front(1).png is the secondary hero, accessible with the second selector. The scalloped cream panel is inline SVG. All previous content and assets remain included. Reference layout was checked against the supplied recording. The requested serif family intentionally differs from Deux’s condensed headline type.
