# T-012 Intake and consent form in GHL
Owner: Dev specs, Kash builds | Priority: Medium | SOW 2.1 GHL integration "forms"; clinical wording is Flos's (legal/clinical review out of scope)
Status: Form built in GHL (2026-12-08, `ZJkksYo8O4jlXE0UfBgA`); tested 2026-12-08; next Dr. Khan's review; still waiting on Section 2 and consent wording

## Steps (when questions arrive)
1. Dev: field-by-field GHL form spec using Kaitlyn's wording exactly. Write no clinical questions or consent text ourselves.
2. Kash builds it in the GHL form builder. Dr. Khan approves.
3. Add the form link to the draft van workflow (T-004) where the intake placeholder is.

## Dev notes (2026-12-08)
- Built the form in the GHL builder at Kash's request, using only that form's builder page. Name, 9 detail fields, intro text and 15 Yes/No questions, all required; on-submit message set; email notification and auto responder off. Confirmed by API. Change log row 28.
- Test submission done (change log row 29): all 19 answers and date of birth map correctly; no messages sent. Phone fields defaulted to +92 from the tester's location; GHL has no default-country option, so the country picker is now on for the 3 phone fields (row 30). Test contact phones and time zone restored to US.
- Next: Dr. Khan review, then swap the intake placeholder in van workflow 52c7dd98 by API.

## Dev notes (2026-12-04)
- Kaitlyn sent the intake questions (PDF) plus patient details to collect. Spec in docs/intake-form-spec.md, wording copied exactly.
- Open with Flos: the PDF refers to a "Section 2" for yes answers that wasn't sent; consent wording still needed.
- Next: with Kash's OK, create the 19 custom fields by API; Kash assembles the form.
- 2026-12-04: created all 19 custom fields by API (change log). Forms can't be created or submitted by API, so Kash builds it; test = one submission as the test contact with dummy answers, verified by API.

## Dev notes (2026-12-03)
- The booking test showed "[INTAKE LINK TO BE ADDED]" in the confirmation text, as expected. Replace it by API once Kash builds the form and Dr. Khan approves it; the van workflow must not go live before that.
