---
title: Chick-fil-A — mobile ordering/delivery receipts
tags: [email-triage, chick-fil-a, restaurant-receipt]
---

# Chick-fil-A — mobile ordering/delivery receipts

Transactional mobile-ordering receipts from Chick-fil-A (`one@email.chick-fil-a.com`, Amazon SES; Reply-To `no-reply@chick-fil-a.com`). Relevant, action-required only if a change/refund is needed — never unsubscribe. Footer self-labels transactional: unsubscribing stops special offers/event details, "you may continue to receive transactional emails such as electronic receipts." No List-Unsubscribe / List-Unsubscribe-Post / Precedence / List-Id headers; AmazonSES Feedback-ID present (ESP tell, not a marketing signal).

## 2026-12-15 — Chick-fil-A mobile ordering receipt: Family Style Meal, $52.15 (UID 2403)

- **UID:** 2403 (INBOX)
- **Date:** 2026-12-15T20:19:14Z (order date 12/15/2026)
- **Sender:** Chick-fil-A <one@email.chick-fil-a.com> (To: Emilee Sutliff <emileesutliff@gmail.com>; forwarded via Cloudflare Email Routing → ingest@ffilt.us; envelope `to_addr` emileesutliff@gmail.com — no "reed", and transactional anyway)
- **Subject:** Chick-fil-A® Mobile Ordering Receipt
- **Classification:** relevant (transactional order receipt) — action-required: **no**
- **Summary:** Mobile-ordering delivery receipt, order number 5965541, customer Emilee Sutliff. Restaurant: Reynoldsburg (OH) #04248, 2364 Taylor Park Dr, Reynoldsburg, OH 43068, (614) 501-1719. Delivery address 12703 Stonecreek Drive, Pickerington, OH 43147. Items: Large Chick-fil-A Waffle Potato Fries (qty 1, Free); Large Freshly-Brewed Sweetened Iced Tea (qty 1, Free); Chick-fil-A Chick-n-Strips Family Style Meal ($40.95) including 10 ct Chick-fil-A Chick-n-Strips, Ketchup ×5, Chick-fil-A® Sauce, Honey Mustard Sauce ×2, Medium Waffle Potato Fries ×3, Medium Mac & Cheese; Chocolate Chunk Cookie ×4. Subtotal $43.10, tax $0.00, tip $5.06, Chick-fil-A Delivery fee $3.99, **Total $52.15**. Payment: MasterCard ending 4317, Authorization Code 015288. Earned 474 points on this purchase. HTML-only body (~102 KB); no attachments. Footer confirms transactional status (unsubscribe would still allow electronic receipts).
- **Action required:** no (receipt only; no order issue, refund, or follow-up requested)
- **Message-ID:** `<010001a27b5bf740-ae9ca619-7c71-4232-a36b-a0e2c185f3c6-000000@email.amazonses.com>`
- **Auth:** DKIM pass (header.d=chick-fil-a.com s=uugl2pitzoofmkl4hbt2rpe3kla6mzjq; amazonses.com), SPF pass (Jellyfish relay), DMARC pass (policy=reject) header.from=email.chick-fil-a.com, ARC pass.
- **Related notes:** [[chick-fil-a]]

## 2026-12-23 — Chick-fil-A mobile ordering receipt: Chick-n-Strips Family Style Meal, $53.55 (UID 2722)

- **UID:** 2722 (INBOX)
- **Date:** 2026-12-23T17:32:11Z (order date 12/23/2026)
- **Sender:** Chick-fil-A <one@email.chick-fil-a.com> (To: reedsut@gmail.com; forwarded via Cloudflare Email Routing → ingest@ffilt.us; transactional, never unsubscribe)
- **Subject:** Chick-fil-A® Mobile Ordering Receipt
- **Classification:** relevant (transactional order receipt) — action-required: **no**
- **Summary:** Mobile-ordering delivery receipt, order number 5988853, customer Reed Sutliff. Restaurant: Reynoldsburg (Oh) #04248, 2364 Taylor Park Dr, Reynoldsburg, OH 43068, (614) 501-1719. Delivery address 12703 Stonecreek Drive, Pickerington, OH 43147. Items as printed: Chick-n-Strips Family Style Meal $40.95 (10 ct Chick-n-Strips, Ketchup ×4, Chick-fil-A® Sauce ×4, Garden Herb Ranch Sauce ×4, Medium Waffle Potato Fries ×3, Medium Mac & Cheese); Mac & Cheese $2.15; Chocolate Chunk Cookie ×4. Subtotal $43.10, tax $0.00, tip $6.46, Chick-fil-A Delivery fee $3.99, **Total $53.55** (arithmetic checks: 43.10 = 40.95 + 2.15; 53.55 = 43.10 + 6.46 + 3.99). Payment: Google Pay, Authorization Code 023867. Earned 517 points. HTML-only body (~95 KB); no attachments. Sibling of UID 2403 (same family/template, different order).
- **Action required:** no (receipt only; no order issue, refund, or follow-up requested)
- **Message-ID:** `<010001a2a3f5e7d6-1d993f41-0014-4ae9-94e1-01241899bc67-000000@email.amazonses.com>`
- **Auth:** DKIM pass (header.d=chick-fil-a.com s=uugl2pitzoofmkl4hbt2rpe3kla6mzjq; amazonses.com), SPF pass (Jellyfish relay), DMARC pass (policy=reject) header.from=email.chick-fil-a.com, ARC pass.
- **Related notes:** [[chick-fil-a]], [[Chick-fil-A Order 5988853]]
