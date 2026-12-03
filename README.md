# Golden Vacation — calls-only version

A separate copy of the Golden Vacation landing page (goldenvacation.vercel.app) where every booking/contact button calls **9200 11782** (`tel:920011782`). The original site is unchanged.

- "احجز عبر واتساب" → "اتصل بنا الآن" (header and mobile bar); floating button, hero "احجز الآن", destination/hotel "احجز" and "اطلب السعر", form button and footer all call the number.
- All WhatsApp wording and icons replaced with phone wording and a phone icon.
- Destination and guests dropdowns are custom menus styled like the site (navy/gold), keyboard accessible; the native selects stay underneath so the page logic is unchanged.
- Favicon = the Golden Vacation logo PNG.
- Each call click pushes `{event: 'phone_call_click', phone_number: '920011782', cta_text}` to `dataLayer` for GTM call conversions.

Single static file: `index.html` (images embedded). Deployed on Vercel with no build step.
