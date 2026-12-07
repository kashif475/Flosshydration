# T-006 Trim the GHL API token's permissions
Owner: Kash (GHL UI), dev lists scopes | Priority: High (BAA exposure)
Status: Done (2026-12-05), per Kash

## Why
The current Private Integration token can read Flos Rx patient records and payments, which this project doesn't need.

## Dev steps
List the smallest scopes the repo and tickets actually use (calendars read, contacts read/write for verification, opportunities and pipelines read/write, tags, custom fields, forms read, workflows read). Write them in docs/gohighlevel.md.

## Kash steps
Create a new Private Integration with only those scopes, put it in .env (never in chat or code), confirm the dev's read-only checks still work, then delete the old token.

## Dev notes (2026-11-23)
- Minimum scope list written in docs/gohighlevel.md ("Minimum API token scopes"): 11 scopes, with the reason for each.
- Decision for Kash: leave out the conversations scopes (recommended). They would let dev confirm test emails but open every conversation, including Flos Rx patients.
- Note: contacts.readonly can't be limited to Hydration contacts. Dev only reads the test contact.
- Next: Kash creates the new Private Integration, puts the token in .env as GHL_TOKEN, tells dev to re-run the read-only checks, then deletes the old token.

## Dev notes (2026-11-23, workflows by API)
- Scope list updated in docs/gohighlevel.md: add workflows.write and workflows.logs (needed now that workflows are built by API) and calendars/events.readonly. Leave out workflows.publish and workflows.delete.

## Dev notes (2026-12-05)
- Kash says the token work is done. A smaller token isn't a SOW deliverable (it was security hygiene). Closed.
