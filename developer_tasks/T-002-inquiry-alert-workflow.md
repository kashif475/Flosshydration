# T-002 Inquiry alert workflow
Owner: Kash builds in the GHL UI, dev verifies via API | Priority: High | SOW 2.1 "A separate inquiry path ... with its own pipeline and tags" and "pipelines and automations"
Status: Verified end to end (2026-12-03); back to draft until Kaitlyn approves

## Why
The business inquiry form is live on staging but nothing happens after a submission. Nobody is alerted.

## Spec (Kash builds, see docs/ghl-build-guide.md Task 3)
New workflow "Flos Hydration - Business Inquiry Alert":
1. Trigger: Form Submitted, form = "Flos Hydration - Business & Event Inquiry".
2. Add tag flos-hydration-business-inquiry.
3. Create/update opportunity in "Flos Hydration - Business & Mobile" (YRpliMJjYQjxyGPCh0cm), stage "New inquiry", status open.
4. Internal notification to Kaitlyn (email, plus SMS once A2P is approved): name, organization, phone, email, event type, location, date, guest count, link to the contact. Do NOT include the free-text notes field (could contain health details).
5. Optional: short email to the customer, "We got your inquiry", no answers repeated, no images.
Save as draft until tested.

## Dev steps
1. Check docs/ghl-build-guide.md Task 3 matches the spec above; update it if not.
2. After Kash builds it, verify via read-only API that the workflow exists with the right trigger, and log it in docs/ghl-change-log.md.

## Done when
Built, verified, logged. Test happens in T-003.

## Dev notes (2026-11-23)
- Build guide updated to this spec (docs/ghl-build-guide.md Task 3): the free-text notes line is removed from Kaitlyn's alert; the SMS alert step is marked to add only after A2P approval (T-005); First name, Last name and Organization marked required before building.
- Possible clash found: Flos already has a **published** workflow "Alert - Inquiry Automation" (fa6cd88a-c4ff-4b34-9fc0-3b1ae9f11afa, v11). The API can't read its trigger (Workflows API not enabled). If it triggers on any form, it would also fire for the new inquiry form. Kash: open it (don't edit) and check its trigger before testing.
- The workflow does not exist yet (checked by API). Waiting on Kash to build it. Dev will then confirm it exists and is a draft; trigger and steps can't be verified by API.

## Dev notes (2026-11-23, workflows by API)
- HighLevel enabled the Workflows API for Flos on 2026-11-23, so dev built it by API: draft "Flos Hydration - Business Inquiry Alert" `760c18c2-2a88-4b3b-a0c4-982c71c4fd14` (change log row 21).
- Steps: Form Submitted (only form jfqKBPuYcoXjSDDQDull) > tag flos-hydration-business-inquiry > opportunity in Business & Mobile, "New inquiry", open, "{{contact.company_name}} - event inquiry" > email alert to Kaitlyn (name, organization, phone, email, event type, location, date, guests, contact link; no notes) > plain reply email to the customer from info@floshealth.com. Re-entry on.
- Verified: passed GHL's validate check, created as draft, read back and matches. Earlier concern cleared: "Alert - Inquiry Automation" triggers only on the tag "non-accelerated", so it won't fire for this form.
- Not built: SMS alert to Kaitlyn (add after A2P, T-005).
- Not tested yet: no form has been submitted. Test is T-003. Kash: open the draft in the builder once to confirm it displays correctly (it was created by API).

## Dev notes (2026-12-03, end-to-end test)
- Kash published 760c18c2 for the test; one submission on staging as the test contact. All 4 steps succeeded: tag, opportunity in Business & Mobile at New inquiry, email alert to Kaitlyn, customer email. Details: docs/test-report-2026-12-03.md.
- Next: Kaitlyn confirms she got the alert; Kash sets it back to Draft until she approves, then publishes for good.
