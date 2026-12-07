# T-016 Real-device testing
Owner: Kash tests, dev fixes | Priority: Medium | SOW 2.1 "Testing on desktop, iPhone and Android"
Status: Skipped by Kash's decision (2026-12-05); note SOW 2.1 lists "Testing on desktop, iPhone and Android"

## Checklist (iPhone Safari, Android Chrome, desktop Chrome, Safari, Firefox)
- Page loads, nav links scroll correctly
- IV and NAD+ booking tabs, calendar fully visible, a slot can be selected (don't book)
- Inquiry form visible and resizes, no inner scrollbar (don't submit unless testing T-003)
- Menu cards and "What's inside" toggles
- Phone link opens the dialer
- Footer legal links
Record results in docs/qa-devices.md with screenshots in qa/.

## Dev notes (2026-11-23)
- T-001 is on staging (df94b36), so this is ready for Kash's phone tests.
- Dev can add automated checks in Safari's and Firefox's engines on Kash's Mac, but Playwright isn't installed (about a few hundred MB of browser downloads). Waiting on Kash's OK to install. Real iPhone and Android tests stay with Kash.

## Dev notes (2026-12-05)
- Kash decided to skip real-device testing. SOW-FLOS-001 section 2.1 includes "Testing on desktop, iPhone and Android, and a staging review before launch", so this may come up at acceptance; Flos's own staging review on their phones can cover it.
- Checked 2026-12-05 in the built-in browser: the booking calendar renders on the staging site (the blank calendar on Dec 3 was the automated Chrome window, not the site).
