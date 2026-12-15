# Theater@Home — developer brief

Prepared 2026-12-15 for `abhivrup/theaterathome`
Live: https://abhivrup.github.io/theaterathome/

## Current state

- The repo is public and GitHub Pages deploys directly from `main` / root.
- The page title, on-screen header, home-screen name, and manifest now say **Theater@Home**.
- The code underneath is still the copied JCGS YouTube iPod app v1.15. Its menu, YouTube channel IDs, playlists, themes, and playback behavior have not yet been adapted.
- Do not touch `abhivrup/jcgs-live`; it is a separate production app.
- Direct pushes to `main` are intentionally left enabled for now, so every push to `main` goes live immediately. Verify the live URL after each change.

## Proposed menu

Keep the iPod wheel interaction, but replace the JCGS content model with Theater@Home sections:

1. **Demo Rooms** — featured room setups / experiences
2. **Projects** — completed installations
3. **Speakers**
4. **Amplifiers & Receivers**
5. **Projectors & Screens**
6. **Brands**
7. **Favorites** — keep the existing on-device favorites behavior, adapted to products/projects
8. **Contact** — call / WhatsApp / visit, once real details are supplied
9. **Settings** — keep only if themes remain useful; replace Diwali themes with Theater@Home-appropriate themes

## Implementation notes

- Do not only rename labels while the old JCGS actions remain underneath. Each menu item must open Theater@Home content, or be removed until its content exists.
- Remove or replace all JCGS-specific material: Live Darshan, JCGS Events, Reels, Playlists, Videos, YouTube Channel, channel IDs, playlist IDs, Diwali themes, and JCGS copy in comments/README.
- Replace the copied JCGS icon with a Theater@Home icon before sharing the link as a finished site.
- Keep the first version simple and static: baked-in product/project data in the repo is fine. No backend is needed for browsing, favorites, or contact links.
- Prices, brands, projects, address, phone/WhatsApp, and opening hours must come from the business. Do not publish invented catalogue or contact details; clearly mark any placeholder/demo content until real details replace it.

## Content needed from the business

- Logo / icon
- Address, phone, WhatsApp, email, opening hours
- Brands carried
- Product list by category, with prices if they should be shown
- Project photos and short descriptions
- Demo-room details, if customers can book or visit one

## Acceptance checks

- No visible JCGS, Live Darshan, Diwali, or YouTube-channel references remain.
- Every menu item opens the section its label promises.
- Favorites still work on-device after reload.
- The home-screen name and icon say Theater@Home.
- The live GitHub Pages URL is checked after deployment, not only the local file.
