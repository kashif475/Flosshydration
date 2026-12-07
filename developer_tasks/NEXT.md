# Next actions (PM, 2026-11-23)

Who does what next, in priority order. Ticket files hold the details. Same list lives in the tracker Sheet, tab "Next actions".

## Kash (GHL UI and accounts)
1. **T-003** Make First name, Last name and Organization required on "Flos Hydration - Business & Event Inquiry". Open draft 760c18c2 once in the builder to check it displays. Publish it, submit one test on staging with a US phone number ("test kashif business", notes "TEST"), set it back to draft. Check Kaitlyn's alert email and the customer reply. (15 min)
2. **T-005** Settings > Phone Numbers > Trust Center: confirm the toll-free number (+1 844 256 3567) shows Verified. If yes, close T-005. (2 min)
3. **T-006** Create the trimmed Private Integration token (scopes in docs/gohighlevel.md: include workflows.write and workflows.logs, exclude workflows.publish and workflows.delete). Put it in .env, confirm dev checks still work, delete the old token. (10 min)
4. Push the local commits 7c5f327, 9a8a504, 3e48fbd (docs only). (1 min)
5. **T-013** Book a 30-min call with Kaitlyn (and Divya) before Dec 2. Agenda: Stripe (business details, deposit vs full, membership terms), approve the van messages, intake questions, who owns (562) 837-2753, texting number 844-256-3567 vs website number 1-844-967-FLOS, Workspace and RingCentral sign-offs, "Services you're interested in" question for the inquiry form. (5 min)
6. Reply to Kaitlyn: yes to the intake form, reassign a RingCentral line being cut (no new paid line), NAD+ infusion dose, OK to show ingredients publicly, legal wording (overdue), DNS plan for her OK (docs/domain-plan.md). (10 min)
7. **T-009** WordPress > Forms > Import/Export > Export Forms: export the consult form .json, screenshot its Confirmations, Notifications and feeds, note the entry count and latest entry date (never export entries). Hand to dev. (5 min)
8. **T-016** Phone tests on staging, iPhone and Android, checklist in the ticket. (30 min)
9. **T-010** Google Admin > Directory > Users: export the user list with last sign-in and storage. (10 min)
10. **T-008** Create the GA4 property under Flos's Google account; add VITE_GA_MEASUREMENT_ID in Netlify and .env. (15 min)
11. **T-015** List top-level Dropbox folders with size and who they're shared with. (15 min)

## Developer
1. **T-003** After Kash's test: verify by API the submission, tag, opportunity and the workflow run history (all steps succeeded). Report. Don't delete anything.
2. **T-009** When the export arrives: field-by-field spec, flag health fields, build what the API allows (custom fields, tags, any workflow for notifications), click-by-click form builder steps for Kash. No "[BUSINESS NAME]", optional SMS consent, privacy and terms links.
3. **T-010** Format the seat report (docs/workspace-seats-2026-11.md), sorted by last sign-in, no recommendations.
4. **T-008** After the ID is set: check events in GA4 DebugView.
5. **T-015** After the folder list: draft docs/dropbox-move-plan.md.
6. **T-012** When Kaitlyn's intake questions arrive: spec the form; after Kash builds it, replace "[INTAKE LINK TO BE ADDED]" in the van draft 52c7dd98 by API.
7. **T-011** When legal wording arrives: put it on the three pages, remove noindex, add to sitemap.
8. Hold: do NOT publish any workflow. The van draft (52c7dd98) and the NAD+ tag draft (64f47a33) are published together by Kash, only after the intake placeholder is replaced and Kaitlyn approves.

## Waiting on Flos
- Legal wording (T-011), overdue since Nov 20
- Intake questions (T-012)
- DNS plan approval (T-007)
- RingCentral line reassigned to Kash (T-014)
- Stripe call (T-013)

## Rules
Same as README: no commits or pushes without Kash's OK, stay inside the SOW, never read or print .env, log every live GHL change with its rollback, no test submissions without asking, no em dashes.
