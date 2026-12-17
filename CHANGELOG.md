# Changelog — Theatre@home speakers

Versioning starts fresh at **v0.1** (2026-12-17). This app was copied from
the JCGS YouTube iPod app (its v1.15) on 2026-12-15; that version history
does not carry over. Every release from here gets an entry below, newest
first, and the version shown in the app header (`APP_VERSION` in
`index.html`) is bumped to match.

## v0.7 — 2026-12-17
- Logo banner removed from the player screen (owner: logo is for the
  phone home-screen webapp icon only). Favicon/home-screen icons
  from v0.6 stay.

## v0.6 — 2026-12-17
- New Theatre @Home logo (owner-supplied, tagline corrected to
  "Imagine - Invent - Integrate"): shown as a banner on the home
  menu, and as the favicon / home-screen icon (replacing the copied
  JCGS icon). Icon URLs cache-busted with ?v=6.

## v0.5 — 2026-12-17
- Fix: full-screen brochure now has its own control bar (‹ prev,
  page count, next ›, ✕ exit) since the wheel is covered in
  full-screen. Swipe left/right flips pages, tapping the left/right
  third of the page flips, tapping the centre zooms — in and out of
  full-screen.

## v0.4 — 2026-12-17
- Brochure viewer gains full-screen mode: tap the ⛶ button (top-right
  of the page) or press play/pause on the wheel. MENU/↩ exits
  full-screen first, then returns to the menu. Uses the native
  Fullscreen API where available, with a full-viewport overlay
  fallback on iPhone Safari. Rotate the phone for a full landscape
  page; page flipping and zoom work the same in full-screen.

## v0.3 — 2026-12-17
- **Unique In wall speakers** now opens the MAGNA brochure as a
  page-image viewer inside the screen (60 pages, rendered from the
  142 MB PDF, which was too large for Drive preview). Wheel scroll /
  Next / Previous flip pages, SELECT or tap toggles zoom, MENU/↩
  returns to the menu. Page images live in `brochure/inwall/`.

## v0.2 — 2026-12-17
- Experiment: **Unique In wall speakers** (first menu item) now opens a
  Google Drive brochure (FINAL MAGNA_Brochure.pdf) embedded inside the
  iPod screen. Press **MENU/↩** on the wheel to come back to the menu.
  Other three menu items are still labels only.

## v0.1 — 2026-12-17
- Title renamed to **Theatre@home speakers** (page title, on-screen
  header, home-screen/manifest name).
- Removed the Jain Center of Greater Sacramento note under the menu.
- Menu replaced with four speaker categories (labels only for now,
  no content behind them yet):
  - Unique In wall speakers
  - Unique In ceiling speakers
  - Unique Floor stand speakers
  - Unique Outdoor speaker
- Removed the copied JCGS app-open counter so this site's opens no
  longer ping the JCGS metrics sheet.
- Version reset to v0.1; this changelog started.
