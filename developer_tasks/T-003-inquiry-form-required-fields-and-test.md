# T-003 Inquiry form: Organization required, end-to-end test
Owner: Kash, dev verifies | Priority: High
Status: Test done and passed (2026-12-03); thank-you message needs changing

## Steps (Kash, GHL UI)
1. Form "Flos Hydration - Business & Event Inquiry": set First name, Last name and Organization to Required.
2. Publish the T-002 workflow temporarily.
3. Submit the form once on staging as "test kashif business", notes "TEST" (the anti-bot check needs a person).
4. Set the workflow back to draft.

## Dev steps (read-only API)
Confirm for the test contact: tag present, opportunity in "New inquiry", workflow run recorded. Report results. Do not delete anything; Kash deletes the test opportunity.

## Done when
All four checks pass: tag, pipeline entry, alert received, customer email (if built) with no answers repeated.

## Dev notes (2026-11-23)
- No change yet: still 0 submissions on the new form (checked 2026-11-23).
- Dev can verify by API after the test: submission, contact, tag, opportunity. The alert to Kaitlyn and the customer email can't be seen by API without opening all conversations (see T-006); Kash checks the kashif@floshealth.com inbox and asks Kaitlyn.
- Check the "Alert - Inquiry Automation" clash in T-002 before the test, or Kaitlyn may get an extra alert.

## Dev notes (2026-11-23, workflows by API)
- T-002 workflow exists as a draft, so this is ready.
- Kash: in the form builder make First name, Last name and Organization required (Organization is used in the opportunity name). Optional, from the old WordPress form comparison: a "Services you're interested in" question (Full menu, One bag type, Custom package, Add-ons or boosters), and make date, location and guest count required.
- Then publish 760c18c2 for the test, submit once on staging, set it back to draft. Dev then checks by API: submission, tag, opportunity, and the workflow's run history (all steps succeeded). Kash checks the two emails (Kaitlyn's alert and the customer reply) in the inboxes.

## Dev notes (2026-12-03)
- End-to-end test passed (docs/test-report-2026-12-03.md). Submission, tag, opportunity, Kaitlyn alert and customer email all confirmed.
- Fix for Kash in the form builder: the on-submit message is GHL's default "We appreciate your feedback!". Suggested: "Thanks, we've received your inquiry. The Flos Hydration team will be in touch soon."
- Cleanup on Kash's OK: delete the test opportunity "Test Organization - event inquiry".
