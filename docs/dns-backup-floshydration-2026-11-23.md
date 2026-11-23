# DNS backup: floshydration.com (2026-11-23)

Read from public DNS (`dig`) and WHOIS on 2026-11-23. No GoDaddy login was used, so records on names not listed here (other subdomains) are not visible. Before any change, Kash should also export the zone in GoDaddy (DNS > Export zone file) and save it next to this file.

| Name | Type | Value |
| --- | --- | --- |
| floshydration.com | NS | ns41.domaincontrol.com, ns42.domaincontrol.com (GoDaddy) |
| floshydration.com | SOA | ns41.domaincontrol.com, dns.jomax.net, serial 2026020701, minimum TTL 600 |
| floshydration.com | A | 192.0.78.149, 192.0.78.231 (WordPress.com) |
| floshydration.com | TXT | `wp-domain-ownership-verification.floshydration.com=swwBHJDUOok9ZDAUFRMrxmAaNojWEvEOhXak39ZWAFc=` |
| www.floshydration.com | CNAME | floshydration.com |
| _dmarc.floshydration.com | TXT | `v=DMARC1; p=quarantine; adkim=r; aspf=r; rua=mailto:dmarc_rua@onsecureserver.net;` |
| floshydration.com | MX | none (no email on this domain) |
| floshydration.com | AAAA, CAA | none |

Registrar: GoDaddy.com, LLC. Registered 2025-05-23, expires 2027-05-23.

What the domain does today: WordPress.com answers for it and redirects (HTTP 307) to https://floshealth.com/hydration/, the current hydration page on the Flos WordPress site. www redirects to the bare domain first.
