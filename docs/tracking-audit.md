# Tracking and third-party script audit (preview site)

Checked 2026-12-04 on https://soft-cassata-578454.netlify.app (the deployed build) and on the GoHighLevel embeds it loads. Method: the deployed HTML and JavaScript, GHL's embed script and the three GHL widget pages were downloaded and searched for known tracker and ad-pixel code; GHL calendar and location settings were read through the API. No browser was used, so scripts that GHL loads later at runtime inside its iframes are not confirmed (see "Not yet confirmed").

## What loads on the preview site

| Script or embed | From | What it is | Ad pixel or session replay? |
| --- | --- | --- | --- |
| `assets/index-*.js` | Our own site | The website itself | No |
| GA4 loader (`gtag.js`) | Google | In our code but switched off: loads only when `VITE_GA_MEASUREMENT_ID` is set. No ID is set, so it does not load today | No (analytics only, when switched on) |
| `form_embed.js` | GoHighLevel (link.msgsndr.com) | Sizes the booking and form iframes; supports cookie-consent tools (Cookiebot, OneTrust, Usercentrics) | No |
| `/.netlify/scripts/hud` | Netlify | Netlify's preview toolbar, added by Netlify on its own domain | No, but remove at launch (T-017) |
| Booking iframes (IV 60 min, NAD+ 2 hours) | GoHighLevel (api.leadconnectorhq.com, stcdn.leadconnectorhq.com) | The booking calendars, plus phone-number formatting and iframe-resize helpers | None found |
| Business inquiry form iframe | GoHighLevel | The inquiry form | None found |
| Google reCAPTCHA | Google, inside the GHL booking and form iframes | Spam and bot protection | Not an ad pixel, but it is a Google service on the booking and form pages |

Also checked through the API:
- **Facebook pixel on the van calendars:** none set (`pixelId` empty on both).
- **After booking:** the calendars show an on-screen thank-you message inside the iframe. There is no separate confirmation page, so there is nowhere a pixel could fire on confirmation.
- **GHL chat widget:** not on the site. Web chat is enabled in the GHL account, but no chat script is installed.
- **No Meta, Google Ads, TikTok, LinkedIn, Hotjar, Clarity or other session-replay or ad code** was found in any of the above.

## Not yet confirmed
GHL's widgets build themselves in the visitor's browser and can load extra files at runtime, such as fonts, Stripe.js once payments are switched on, or GHL's own error reporting. Confirming that needs a one-time recorded page load in a real browser, which needs Kash's OK.

## Issue in our own code
The site's analytics event `booking_type_select` sends `iv_60` or `nad_120`. That reveals which treatment someone picked, so it conflicts with the privacy policy rule. Fix before GA4 goes live: send the event without the visit type, or drop it. No data has been sent, because GA4 is not switched on.

## Recommended approach to conversion tracking
1. **No ad pixels or session replay anywhere on the site for now.** The booking calendars sit on the home page, so the home page counts as a booking page.
2. **GA4 for general traffic only, after the fix above.** Use page views and generic clicks ("booking button clicked", "phone clicked"), with no treatment names or booking details. In GA4, turn off Google signals, ads personalization and data sharing with Google Ads.
3. **Count real conversions in GoHighLevel, not with pixels.** Completed bookings and inquiries already land in the "Flos Hydration - Van Appointments" and "Flos Hydration - Business & Mobile" pipelines, which give accurate counts without sharing anything with ad platforms.
4. **If Flos runs paid ads later,** put booking on its own page with no pixels or analytics. Track ads only on general marketing pages, with a generic event such as "visited booking page" and no treatment named. Revisit with counsel first.
