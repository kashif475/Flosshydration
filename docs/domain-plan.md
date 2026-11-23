# Domain plan: floshydration.com to the new site (T-007, draft 2026-11-23)

Status: plan only. No DNS or Netlify changes have been made. Per SOW 4.2, Kash sends this to Kaitlyn for written OK before anything changes.
Current records: `docs/dns-backup-floshydration-2026-11-23.md`.

## What changes for visitors
Today floshydration.com redirects to floshealth.com/hydration/ (via WordPress.com). After the switch it shows the new Flos Hydration site. The domain has no email (no MX records), so no mailbox is affected.

## Steps on launch day
1. **Export the zone** in GoDaddy (DNS > Export zone file) and save it in `docs/`.
2. **Netlify (project soft-cassata-578454):** Domain management > Add a domain > `floshydration.com`, and add `www.floshydration.com`. Do this on launch day, not before: once a custom domain is the primary domain, Netlify redirects the netlify.app staging address to it, so staging would break while DNS still points at WordPress.com.
3. **GoDaddy DNS**, using the exact values Netlify shows in step 2. Netlify's usual values for external DNS are:
   - `@` A record: replace 192.0.78.149 and 192.0.78.231 with Netlify's load balancer address (shown in Netlify, normally 75.2.60.5).
   - `www` CNAME: change from `floshydration.com` to `soft-cassata-578454.netlify.app`.
   - Keep `_dmarc` TXT as is. The WordPress verification TXT can stay until step 7.
4. **SSL:** Netlify issues the Let's Encrypt certificate automatically once DNS resolves (usually minutes, up to an hour). Turn on "Force HTTPS".
5. **Netlify environment variable:** `SITE_URL=https://floshydration.com`, then redeploy. Canonical, Open Graph tags, sitemap.xml and robots.txt follow it.
6. **GHL:** update the Privacy and Terms links on the inquiry form, and the privacy link in the SMS registration (T-005), to https://floshydration.com/privacy.html and /terms.html.
7. **After a few days stable:** in the WordPress.com account that holds the domain connection, remove floshydration.com from that site (so it doesn't try to renew a certificate or redirect), then delete the WordPress verification TXT record.
8. **Flos's WordPress site:** the old page floshealth.com/hydration/ should redirect to https://floshydration.com. That is a WordPress change on Flos's main site; confirm with Divya whether it is in scope ("Link the main Flos site to the Hydration site" is on the action list).

## Checks after the switch
- `dig floshydration.com` returns Netlify's address; `dig www.floshydration.com` returns the netlify.app name.
- https://floshydration.com and https://www.floshydration.com load the new site with a valid certificate, and www redirects to the bare domain (or the reverse, as set in Netlify).
- Booking calendars and the inquiry form load; sitemap.xml and canonical tags show floshydration.com.

## Rollback
In GoDaddy, put back the `@` A records 192.0.78.149 and 192.0.78.231 and the `www` CNAME `floshydration.com`. The WordPress.com redirect works again once DNS updates (TTL 600 seconds). In Netlify, remove the custom domain so the netlify.app address stops redirecting.

## Needs from others
- Kaitlyn: written OK on this plan.
- Kash: GoDaddy access on launch day (delegate access is in place) and access to the WordPress.com account holding the domain connection (step 7).
