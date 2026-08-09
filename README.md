# Tom Wilson Auto Repair — demo site

Single-page demo built for Wilson Innovations outreach.

- **Business:** Tom Wilson Auto Repair — independent auto service center, Sarasota, FL
- **Phone:** (941) 371-5086
- **Address:** 5532 Palmer Blvd, Sarasota, FL 34232
- **Rating shown:** 4.6 stars, 109 Google reviews (≥4.4, shown)
- **Hours:** Mon–Fri 8AM–5PM; Sat & Sun Closed
- **Staff referenced:** Tom (owner/business name), Angela (phone), Paul (service) — all named in real reviews; woven into copy, no personality section
- **Tier:** 1 (Clean Slate)
- **Fonts:** Fragment Mono (display) + Hubot Sans (body) — assigned pair, both Google Fonts
- **Palette:** deep racing green (#15653f) / graphite (#16191b) / off-white (#f4f2ec)
- **Live URL:** https://wilsoninnovations.net/tom-wilson-auto-repair/

## Images (self-hosted in assets/, Unsplash sources — record for cross-wave dedup)
- `assets/hero.jpg` and `assets/og-preview.jpg` ← `photo-1734535677978-b97074e264f0` (mechanic working under the hood with a wrench, cinematic shop)
- `assets/diagnostics.jpg` ← `photo-1615467517177-3157c0cd7ff5` (mechanic hands working precisely on a component at the bench)
- `assets/underservice.jpg` ← `photo-1664870546503-b6f134986baa` (B&W mechanic working underneath a raised vehicle with a ratchet — used on the dark band)
- `assets/engine.jpg` ← `photo-1610614810013-40aaecad27d7` (open engine bay with a tool resting on it during a repair)

All Unsplash IDs HTTP-200-verified and dedup-checked (grep over websites/*/index.html, websites/*/README.md, templates/*/) as unused at build time. All re-encoded with PIL ≤350KB. Every image visually inspected against its alt before use (many auto-shop candidates were rejected as car-show/off-brand or already used).

## Notes / facts verified
- Reviews are real Google reviews (Miranda W., Heidi D., Stacey L. — all 5-star), attributed first name + last initial. The two 1-star reviews in the source data were not used.
- Services (diagnostics, brakes/ABS, engine & clutch, oil & maintenance, gaskets/leaks, general repair) are grounded in the review texts (oil changes, clutch, master cylinder/ABS, valve cover gasket, brakes).
- No founding year, email, license numbers, or pricing invented. No contact form. No fixed bottom mobile call bar (header call CTA is the persistent contact affordance; icon-only ≤600px, flush right).
- Hours from GBP: Mon–Fri 8AM–5PM, Sat/Sun closed.
