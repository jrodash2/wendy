# Hollywood Bark landing page

The live entry document is `main_files/index.html`. It was adapted from the original index-2 template, which has been removed from the latest repository version. Other demo pages are not part of this landing page. No build or package installation is required.

## Preview and deploy

From the repository root:

```sh
python3 -m http.server 8000 --bind 127.0.0.1 --directory main_files
```

Open the server's root path. Deploy `main_files` as a static site with `index.html` as its entry document. Direct `file://` navigation is blocked by the cloud browser's administrator policy; use HTTP for the verified workflow.

## Files and design

- `main_files/index.html`: one-page English content, pricing, booking and policies. The latest owner-approved corrections take precedence over `website-copy-draft.pdf`.
- `main_files/assets/css/hollywood-bark.css`: responsive layout, navigation, focus styles and reduced-motion support.
- `main_files/assets/css/hollywood-brand.css`: final blush/raspberry palette approved by Wendy on November 13, 2026; includes decorated cards, buttons, accordions, loading animation, footer and scroll-to-top indicator. Source photographs retain their original colors.
- `main_files/assets/js/hollywood-bark.js`: confirmed phone number in one `contact` object, mobile menu, active section, accessible animated accordions, carousel controls, scroll reveals and branded scroll progress.
- `main_files/assets/img/favicon.svg`: petal/raspberry paw-and-heart favicon.
- `main_files/assets/img/hollywood-bark-mark-raspberry.png`: transparent paw/heart/dog/cat symbol prepared from the supplied November logo reference.
- `docs/brand/pink-palette-final-nov2026.html`: the owner-supplied palette reference, archived as documentation outside the public site root.
- `main_files/assets/css/hollywood-fonts.css` and `main_files/assets/fonts/hollywood-bark/`: original Anybody and DynaPuff fonts with their SIL Open Font Licenses, from the official google/fonts repository.

Original carousel, template classes, decorations, hover effects and vendor scripts are retained. The unrelated demo content is not included in the landing page.

## Current business information

- Location: San Antonio, TX. Hollywood Park is mentioned only for its residents' special discount; its amount is not published. The regular additional-dog boarding price remains $45/night.
- Boarding is billed per calendar night. Weekday check-in: 2:00–6:00 PM; checkout: 10:00 AM–12:00 PM; by appointment, with noon–2:00 PM reserved for cleaning. Late checkout after noon: +$25 per reservation. Early check-in before 2:00 PM: +$10 with prior notice and kennel readiness. No pickups after 6:00 PM; pickup moves to the next morning and an extra night is charged. Early pickup does not discount the night. Saturday handoffs: 11:00 AM–2:00 PM without extra charge. Sunday: 4:00–6:00 PM only by appointment arranged at booking, with a $20 fee per reservation.
- General cancellations: free up to 48 hours before drop-off; within 48 hours, 50% of the reservation.
- Holiday cancellations: payments are non-refundable for cancellations within 72 hours of drop-off. Holiday weekends start with Friday drop-offs; no Saturday/Sunday handoffs; Monday holiday handoffs only 4:00–6:00 PM. Closed Christmas Day and New Year's Day. Rates and listed holiday windows remain available under pricing.
- Confirmed phone: +1 (281) 908-9671. SMS and Instagram DM are available for returning clients; the free initial meet & greet is for new clients.
- Pet CPR & First Aid wording and the 10% military/first responder discount remain as requested by the owner. The owner plans to complete the CPR course before launch.

## Remaining assets

The current logo is the paw/heart with dog and cat, alongside the Hollywood Bark wordmark and Pet Sitting Services LLC subtitle. The symbol was prepared with an image-editing model from the owner-supplied November logo reference; it is an adaptation, not the original vector/master file. The logo is loaded as a regular PNG image with intrinsic dimensions, without CSS masks. The footer displays it on a small cream panel against the raspberry background. The brand stylesheet URL is versioned so browsers refresh the old mask-based styles. The previous tree logo file is retained only as a historical asset and is no longer used by the landing page.

The final palette replaces the previous blue scheme. Its six tokens live in `hollywood-brand.css`: blush `#F5D7E1`, raspberry `#A90A41`, deep raspberry `#790A2B`, petal `#D990AB`, cream `#FDF7F3`, and plum text `#4A1224`. Petal is used for borders and decoration, not small reading text. Template animations and photographs retain their behavior/colors. The November written request takes precedence over the old reference HTML’s historical note that the logo concept was pending.

Real Wendy/pack photos and permission-approved client quotes will be supplied later. Existing template photographs remain; no fictitious testimonials were added. Public placeholder notes have been removed. The review-count claim comes from the supplied business copy.

## Validation

Chromium/Playwright checks at 1440, 1024, 768, 390 and 360 px cover the updated business copy, cancellation and holiday policies, menu, booking links, SMS/Instagram destinations, accordions, carousel pause, reduced motion, branded colors and lack of horizontal overflow. Keyboard accordion behavior is checked separately. No page JavaScript errors, failed requests or HTTP errors were observed. External booking submission and account ownership are not tested.
