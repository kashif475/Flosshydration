# End-to-end test report (2026-12-03)

Tested the business inquiry alert and the van booking messages for real, using only the test contact **Test Muhammad Kashif** (`w97LBxZFGnLv3HmWUYS5`, kashif@floshealth.com, Kash's US test mobile +1 786 ... 7118). Kash published the three draft workflows for the test, and approved Chrome for this test only, on the staging site and the public GHL booking widget. Results were verified through the GHL API (submissions, contact, opportunities, conversation messages and workflow run logs). Change log rows 23 to 26.

## Before the test
- **Repeat-booking bug fixed:** the van booking draft had "Allow re-entry" off, so a contact could go through it only once ever. Returning customers would get no confirmation or reminders. Turned on by API (v8 to v9); validated, read back, nothing else changed.
- **Safety checks:** none of Flos's 16 live workflows trigger on contact edits. The only other booking-triggered workflows are filtered to their own calendars, so the test couldn't set off anything else.
- **Test phone:** moved to Kash's US mobile, because GHL can't text the earlier +92 number (Error 21408).

## Test 1: business inquiry (passed)
Form "Flos Hydration - Business & Event Inquiry" submitted on the staging site at 21:33 UTC.

| Check | Result |
| --- | --- |
| Submission saved to the test contact | Pass |
| Tag `flos-hydration-business-inquiry` | Pass |
| Opportunity "Test Organization - event inquiry" in Business & Mobile, New inquiry | Pass |
| Email alert to Kaitlyn | Sent (run log: success) |
| "We got your inquiry" email to the customer | Sent (run log: success); Kash to confirm the inbox |
| Workflow run | All 4 steps succeeded |

## Test 2: van booking (passed, including the 2-hour reminder)
Booked IV Hydration Van (60 min) for Fri Dec 4, 9:00 AM Pacific, appointment `Ju4xcY3zzJU599LvKbk4`. Booked on the public GHL booking widget because the calendar appeared blank inside the staging page (see open issues).

| Check | Result |
| --- | --- |
| Appointment confirmed on the IV van calendar | Pass |
| Tag `flos-hydration-van-booked` | Pass |
| Opportunity "Test Muhammad Kashif - Van booking" in Van Appointments, Booked | Pass |
| SMS alert to Kaitlyn | Sent (run log: success) |
| Confirmation email | Sent (run log: success) |
| Confirmation SMS from the toll-free number | Delivered; Kash received it |
| 24-hour reminder | Skipped, as designed, for a booking under a day away |
| 2-hour reminder | Passed: email and SMS sent Fri Dec 4 at 15:02 UTC (7:02 AM Pacific); SMS delivered; Kash received the email |
| NAD+ tag workflow | Did not run, as expected for an IV booking |

## What this proves
- The website form sends inquiries straight into GHL, which tags them, adds them to the right pipeline and alerts Kaitlyn.
- A booking on the van calendar triggers the right workflow, adds the right tag and pipeline entry, alerts Kaitlyn, and sends a confirmation by email and text.
- Text messages send successfully from Flos's toll-free number to a US mobile.
- Returning customers will now get messages for every booking.

## Open issues found
1. **Resolved (2026-12-05):** the booking calendar showed blank inside the staging page only in the automated Chrome window. Checked in another browser: it renders correctly on the staging site.
2. **The booking messages show "[INTAKE LINK TO BE ADDED]"** until the intake form is built and approved (T-012). The van workflow must not stay published until that's replaced.
3. **The inquiry form's thank-you message is GHL's default** ("We appreciate your feedback!"). Kash changes it in the form builder.
4. **The calendar's own description still says "Mon, Wed, Fri, Sat".** Saturdays are only the 1st and 3rd. Edit it in the GHL calendar settings; the UI is safer than the API, because a calendar update by API can reset other settings.
5. **Times in messages use the booker's time zone** (the test showed "PKT"). This is fine for California customers; no change needed.

## Still to do after the test
1. After the 2-hour reminder (Fri 7:00 AM Pacific): dev confirms it in the run log.
2. Kash decided on 2026-12-03 to keep all three workflows published. Until the intake form exists, real bookings get the "[INTAKE LINK TO BE ADDED]" line; Kash chose to leave that line in for now (2026-12-03); keep the booking calendars unpublicized until the real link replaces it.
3. On Kash's OK: cancel appointment `Ju4xcY3zzJU599LvKbk4` and delete the two test opportunities by API.

## Follow-up (2026-12-04)
- 2-hour reminder email and SMS sent at 15:02 UTC; SMS delivered; workflow run finished with every step successful.
- All three Hydration workflows remain published (Kash's decision). Since going live: no bookings or inquiries from anyone other than the test contact.
- The test appointment is now in the past, so it doesn't need cancelling. The two test opportunities remain until Kash OKs deleting them.
