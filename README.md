# DASH 2027 — dark academic workshop theme (v0.3)

Initial static website draft. No framework, third-party scripts, external fonts, dependencies, or build process. The acronym and official workshop title share the hero, with a compact dates column. Content is organized in simple, separated academic sections, inspired by HALO’s information architecture; no HALO code or assets are used. The site works locally and on GitHub Pages.

## Run locally

Open `index.html` directly, or run `python -m http.server 8000` in this directory and visit `http://localhost:8000`.

## Edit

- `index.html`: all workshop content, menu links, dates, CFP, program, organizers, and contact.
- `style.css`: theme tokens at the top; responsive layout, typography, components. System fonts are intentionally used for reliable, offline-friendly rendering. Add locally hosted fonts if desired.
- `script.js`: mobile menu only.
- Replace the organizer initials with approved images using the example comment in the committee section. Use square local images and consistent crops.
- Keep unconfirmed dates, submission rules, proceedings, invited speakers and venue details as TBA until confirmed. Verify organizer affiliations and final roster before publication. No fake dates or submission links are included.
- The CFP and research descriptions are draft text, not an approved call. Add an actual contact address and submission link once available.
- For another workshop, copy these files and adjust the brand, copy, and theme tokens. Remove incomplete sections and matching navigation entries if preferred.

## Deploy

Create a GitHub repository, commit these files to its root, then enable GitHub Pages under Settings → Pages → Deploy from a branch → main / (root). Relative paths support both project and organization Pages sites.

## OpenCode handoff

Preserve the mobile-first, restrained dark academic aesthetic. Avoid commercial marketing elements. Review rendered desktop and mobile screenshots after each design change. Test at 320, 390, 430, 768, 1280 and 1920 CSS pixels, checking horizontal overflow, navigation, keyboard operation, text wrapping, touch targets, and contrast. Playwright can be used for development-only checks; do not add a production build requirement.
