# T-005 SMS registration (A2P 10DLC)
Owner: Kash | Priority: High (longest outside wait) | Needed for SOW 2.1 SMS reminders
Status: Done (2026-12-05): Kash confirmed texting is verified; test SMS delivered Dec 3 and Dec 4

## Steps
1. GHL > Settings > Phone Numbers > Trust Center (or A2P wizard): check current status.
2. If not registered: business = Flos Health, Inc., use case = appointment reminders and customer care, privacy policy link = the site's privacy page (update after legal wording lands).
3. If it asks for details only Flos has (EIN, exact address), stop and add them to the Kaitlyn call list.
4. Test texts only to a US number. The account can't text Pakistan numbers.

## Dev steps
Note the status and date in docs/action-items.md. If approval won't land by Dec 11, the agreed fallback is email-only reminders at launch.

## Dev notes (2026-11-23, read-only API checks)
- The account has one texting number: toll-free **+1 (844) 256-3567** ("Donald's number", default, SMS and MMS enabled). Toll-free numbers need **toll-free verification**, not A2P 10DLC brand and campaign registration, so step 2 of this ticket may not apply.
- Texts are already going out: in the last 30 days Flos's published workflows ran text steps 59 times with "success" and no failures (Flos Rx confirmations and reminders, booking flows, staff alerts; latest Nov 17). That strongly suggests the number is verified and working.
- Not verified: actual carrier delivery. Checking delivery status means opening customer conversations (Flos Rx patients), which dev did not do. Kash: Settings > Phone Numbers (Trust Center) > confirm the toll-free verification status says Verified (2 minutes). If it does, this ticket is done.
- Two things to note for Kaitlyn: (1) this number forwards calls to +1 (562) 837-2753; confirm whose phone that is. (2) The website shows 1-844-967-FLOS (a different number), so customers who reply to a text reach 844-256-3567 in GHL, not the website number. Fine, but the team should know.
- Our only failed texts so far were to the test contact's Pakistan number (+92), which US toll-free numbers can't text. Test with a US number.

## Dev notes (2026-12-03)
- The van booking test sent a confirmation SMS from the toll-free number to a US mobile; status delivered and received by Kash.

## Dev notes (2026-12-05)
- Kash confirmed verification. Closed.
