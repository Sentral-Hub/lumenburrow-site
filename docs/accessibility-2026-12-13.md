# Accessibility fixes, 2026-12-13
Source: scan of lumenburrow.com on 2026-12-12.
Changes (index.html):
1. Skip link ("Skip to main content") first in body, `<main id="main">` wraps hero through safety section (nav and footer outside), `.skip` CSS.
2. App mockup "Reply to the crew…" text colour #8f8b83 -> #939088 (`.box span` only; `--dim` unchanged elsewhere).
3. Crew cards `tabindex="0"`; `.card:focus-within` added beside all three `.card:hover` rules; `.card:focus-visible` gold outline.
4. Footer `a[href="#safety"]` is inline-block with 6px vertical padding (34px tall).
5. Bobbing characters (hero bot, crew cards, download row) `animation-iteration-count: 2` (4.8 s). Painting pulse left alone. prefers-reduced-motion rule untouched.
Not done: footer "Accessibility" contact line. The site has no contact email; none invented. Open question for Cam.
Checks (headless Chromium, local build):
- axe-core (wcag2a/aa, 2.1, 2.2aa, best-practice): 0 violations, 41 rules passed (docs/accessibility-2026-12-13-axe.json).
- First Tab focuses the skip link, visible at 8px,8px.
- Tab reaches all 4 crew cards; focus outline shown.
- WebAbility scan_page not run (needs public URL); re-run after deploy.

## Live check, 2026-12-12 ET (WAVE)
Run on https://lumenburrow.com/ in Chrome through wave.webaim.org (no extension installed).
- Errors 0, contrast errors 0, alerts 0. Features 26, structure 21, ARIA 15. AIM score 10/10.
- First Tab shows "Skip to main content".
- Tab order: skip link, logo, 4 nav links, 2 hero buttons, then Sprocket, Ziggy, Palette, Quill cards. Focused card shows its outline.
- Not covered: screen reader, mobile widths.
