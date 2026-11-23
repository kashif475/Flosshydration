# T-016 Real-device testing
Owner: Kash tests, dev fixes | Priority: Medium | SOW 2.1 "Testing on desktop, iPhone and Android"
Status: Ready for Kash (T-001 on staging); automated checks need Playwright install OK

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
