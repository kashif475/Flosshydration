# Intake form spec (T-012)

Source: Kaitlyn's email (2026-12-04) and "Flos Hydration Patient Intake.pdf". Question wording is copied exactly from Flos. We do not write or change clinical wording; Dr. Khan approves the final form.

- **Form name in GHL:** `Flos Hydration - Patient Intake`
- **When it's sent:** the PDF says "To be completed at every visit prior to service selection", so the link goes in the van booking confirmation (draft workflow 52c7dd98, replacing "[INTAKE LINK TO BE ADDED]").
- **HIPAA:** built in GHL (HIPAA add-on). Never embedded on the website. The submitter must not receive an email copy of their answers, and alerts must not include answers.

## Section 1: Patient details (all required)

| # | Field | Type | GHL field |
| --- | --- | --- | --- |
| 1 | First name | Text | Standard: First Name |
| 2 | Last name | Text | Standard: Last Name |
| 3 | Date of birth | Date | Standard: Date of Birth |
| 4 | Email | Email | Standard: Email |
| 5 | Phone number | Phone | Standard: Phone |
| 6 | Emergency contact name | Text | Custom: Emergency Contact Name `Hwf6RNZ1uxGtVpX32DOM` |
| 7 | Emergency contact phone number | Phone | Custom: Emergency Contact Phone `U99z1mwhc1wQzE6jy7mg` |
| 8 | Primary care physician name | Text | Custom: Primary Care Physician Name `nVy3gfYE1O5XuGoDxKcN` |
| 9 | Primary care physician phone number | Phone | Custom: Primary Care Physician Phone `63vLq7QEYvcfsHOTh8W9` |

## Section 2: Screening questions (each required, Yes or No)

Intro text, exactly as Flos wrote it: "To be completed at every visit prior to service selection."

1. Are you currently pregnant or breastfeeding?
2. Do you have kidney disease, are you on dialysis, or do you have a single kidney?
3. Do you have heart failure, a heart condition, or are you on a fluid restriction?
4. Have you been diagnosed with, or are you at risk for, G6PD deficiency?
5. Do you have a history of kidney stones?
6. Do you have a bleeding disorder or take blood thinners (including daily aspirin)?
7. Do you have a history of stomach ulcers or GI bleeding?
8. Are you allergic to NSAIDs (ibuprofen, naproxen, aspirin, Toradol)?
9. Do you have a heart rhythm problem or long QT syndrome?
10. Have you been told you have low B12 or pernicious anemia?
11. Do you have liver disease?
12. Do you have a fever or feel like you may be getting sick?
13. Do you have uncontrolled high blood pressure?
14. Are you having chest pain, shortness of breath, or have you fainted recently?
15. Have you ever had an allergic reaction to an IV or its ingredients?

## Open questions for Flos
1. **"Section 2" is missing.** The PDF says "Any 'yes' answer routes to the corresponding action in Section 2", but that section wasn't sent. We need it to set up what happens after a "yes": for example, tag the contact for clinician review and alert Kaitlyn, without listing the answers.
2. **Consent form wording:** still needed from Flos and Dr. Khan, as a separate form or a section at the end of this one.
3. **Every visit:** GHL can pre-fill details for returning patients. Should repeat patients re-answer all 15 questions each visit? The PDF suggests yes.

## Build status (2026-12-04)
- Done by API: all 19 custom fields created (4 details, 15 Yes/No questions named with the exact question text). Change log row; IDs in `.ghl-backups/intake_custom_fields_created_2026-12-04.json`.
- Not possible by API: creating the form itself, or submitting it. Kash builds it in the form builder (steps below); the test is one submission as Test Muhammad Kashif with dummy answers, then dev verifies by API.

## Build status (2026-12-08)
- **Form built** in GHL as `Flos Hydration - Patient Intake` (`ZJkksYo8O4jlXE0UfBgA`, the unused "Form 6"). All fields above are on it and required, in order, with the intro text before the 15 questions. Change log row 28.
- On-submit message set as below. Email notification and auto responder are off, so no one receives answers by email. No Facebook pixel.
- Not embedded or linked anywhere yet. Consent section not added (wording pending).
- Tested 2026-12-08: one dummy submission as the test contact; every answer saved to the right field (change log row 29). Issue found: phone fields pick the country from the visitor's location (+92 from Pakistan), GHL has no default-country setting, so on 2026-12-08 the country picker was turned on for all three phone fields (change log row 30): the flag shows and can be changed. US visitors get US by location.
- Still to do: Dr. Khan's review, then the link replaces "[INTAKE LINK TO BE ADDED]" in the van workflow by API.
- Cosmetic: the intro text shows in a large heading style; shrink it in the builder if Flos wants.

## Form builder steps (reference; dev built it this way on 2026-12-08)
1. Sites > Forms > Builder > **+ Add Form** > Start from scratch. Name: `Flos Hydration - Patient Intake`.
2. Add standard fields: First Name, Last Name, Date of Birth, Email, Phone. Mark each **Required**.
3. In the left panel, open **Custom Fields** and drag in, in order: Emergency Contact Name, Emergency Contact Phone, Primary Care Physician Name, Primary Care Physician Phone. Mark each **Required**.
4. Add a **Text** element (heading or paragraph) above the questions: "To be completed at every visit prior to service selection."
5. From **Custom Fields**, drag in the 15 questions in the order listed in Section 2 (search "Do you", "Are you", "Have you"). Mark each **Required**.
6. Do not add the consent section yet (wording pending).
7. Form settings: On submit **Message**: "Thank you. Your intake is complete. The Flos Hydration team will review it before your visit." Turn **off** any option that emails the submitter a copy of their answers.
8. Save. Do not embed it on the website or link it anywhere yet. Tell dev "intake form built" with the form name.

## Proposed build split (original plan)
- **Dev, by API (with Kash's OK, logged in the change log):** create the 4 custom fields in Section 1 and 15 Yes/No custom fields for Section 2.
- **Kash, in the GHL form builder:** assemble the form from those fields, turn off the submitter email, and set an on-screen thank-you message.
- **Dev, by API:** after Kaitlyn approves, replace the intake placeholder in the van draft with the form link. If Section 2 asks for it, add a "yes answer" review workflow as a draft.
