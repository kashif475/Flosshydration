# T-007 DNS plan for floshydration.com (prepare only)
Owner: Dev | Priority: High | SOW 2.1 "Domain or subdomain setup, DNS and SSL" and SOW 4.2 (DNS changes need Flos's written approval of the plan)
Status: Plan drafted; waiting on Kash review, then Kaitlyn written OK

## Steps
1. GoDaddy (delegate access, kashif@floshealth.com), READ ONLY: list every record on floshydration.com (A, CNAME, MX, TXT, NS). Save to docs/dns-backup-floshydration-2026-11-23.md.
2. Netlify: add floshydration.com and www.floshydration.com to project soft-cassata-578454. Copy the exact records Netlify asks for.
3. Write docs/domain-plan.md: records to add or change, anything that must stay (MX, TXT for email), SSL step, SITE_URL=https://floshydration.com in Netlify env vars (canonical, sitemap, robots.txt), GHL inquiry form Privacy and Terms links to update, rollback.
4. Make NO DNS changes. Kash sends the plan to Kaitlyn for written OK.

## Done when
Plan written and reviewed by Kash.

## Dev notes (2026-11-23)
- DNS backup from public records: docs/dns-backup-floshydration-2026-11-23.md. Kash should also export the full zone file from GoDaddy (dev has no GoDaddy login in this setup).
- Finding: floshydration.com points to WordPress.com and redirects to floshealth.com/hydration/. No MX records, so no email is affected.
- Plan written: docs/domain-plan.md (records, SSL, SITE_URL, GHL links, WordPress.com clean-up, rollback).
- Changed from the ticket: the domain is **not** added to Netlify yet. Adding it as the primary domain makes Netlify redirect the netlify.app staging address to floshydration.com, which would break staging until DNS moves. It is step 2 of the launch-day plan instead.
- Open question for Divya: redirecting the old page floshealth.com/hydration/ to the new domain is a change on Flos's WordPress site. In scope ("link the main Flos site") or not?
- Next: Kash reviews the plan and sends it to Kaitlyn for written OK.
