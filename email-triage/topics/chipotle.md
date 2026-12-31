---
title: Chipotle Mexican Grill — online pickup order confirmations/receipts
tags: [email-triage, chipotle]
---

# Chipotle Mexican Grill — online pickup order confirmations/receipts

Transactional pickup-order confirmations/receipts from Chipotle Mexican Grill (`chipotle@email.chipotle.com`, Salesforce Marketing Cloud). Restaurant receipts — relevant, action-required only if a change/cancel is needed, never unsubscribe. No List-Unsubscribe header.

## 2026-12-03 — Chipotle order confirmation: Chicken Bowl + Carnitas Burrito, $31.15 (UID 1856)

- **Date:** 2026-12-04T00:31:07Z (order placed 12/03/2026; pickup ready 7:40 PM EST 12/03/2026)
- **Sender:** Chipotle Mexican Grill <chipotle@email.chipotle.com> (To: Reed Sutliff <reedsut@gmail.com>; forwarded via Cloudflare Email Routing → ingest@ffilt.us)
- **Subject:** Thanks for your order, Reed.
- **UID:** 1856 (INBOX, message-id `<aa8a4d46-40a8-4458-a327-39013a270381@atl1s11mta1196.xt.local>`)
- **Classification:** relevant (transactional order receipt) — action-required: **no**
- **Summary:** Online pickup (Chipotlane drive-thru) order confirmation for Chipotle Mexican Grill, Pickerington, 1291 Hill Rd N, Pickerington, OH 43147-7989. Order confirmation #3VD-JA2. Customer Reed. Estimated pickup 7:40 PM 12/03/2026. Items: Chicken Bowl (Brown Rice, Roasted Chili-Corn Salsa Extra, Tomatillo-Green Chili Salsa, Sour Cream Extra, Cheese, Romaine Lettuce, No Beans, Extra Chicken $4.15) $19.25; Chips & Guacamole, Tortilla on the Side; Carnitas Burrito (White Rice, Black Beans, Roasted Chili-Corn Salsa, Sour Cream Extra, Cheese, Romaine Lettuce) $12.40; Chips. Napkins & Utensils $0.00. Bag total $31.65; FREE TORTILLA -$0.50; subtotal $31.15; tax $0.00; crew tip $0.00; total $31.15. Paid via Google Pay (ending 4772) $31.15. No attachments. No List-Unsubscribe header; transactional, never unsubscribe.
- **Action required:** no (receipt only; no order issue, refund, or follow-up requested)
- **Auth:** DKIM pass (header.d=email.chipotle.com, s11.y.mc.salesforce.com), SPF pass, DMARC pass (p=REJECT), ARC pass.

## 2026-12-26 — Chipotle delivery order confirmation: Carnitas Bowl + Large Fresh Tomato Salsa, $23.92 (UID 2849)

- **Date:** 2026-12-26T20:11:33Z (estimated arrival 03:47 PM 12/26/2026)
- **Sender:** Chipotle Mexican Grill <chipotle@email.chipotle.com> (To: reedsut@gmail.com; forwarded via Cloudflare Email Routing → ingest@ffilt.us)
- **Subject:** Thanks for your order, Reed.
- **UID:** 2849 (INBOX, message-id `<f2e53295-9d5f-442c-b428-16fe84c00d17@atl1s11mta1195.xt.local>`)
- **Classification:** relevant (transactional order receipt) — action-required: **no**
- **Summary:** Delivery order confirmation RW2-YA2 from Chipotle Mexican Grill, Taylor Square, 7611 Farmsbury Dr, Reynoldsburg, OH 43068-3151, delivered (estimated arrival 03:47 PM 12/26/2026) to Reed Sutliff, 12703 Stonecreek Dr, Pickerington, OH 43147; instructions: Leave it at my door. Items: Carnitas Bowl (Brown Rice, Black Beans, Pinto Beans, Fresh Tomato Salsa (Extra), Sour Cream (Extra), Cheese (Extra), Romaine Lettuce (Extra)) $14.10; Large Fresh Tomato Salsa $3.10; Napkins & Utensils $0.00. Bag total $17.20; subtotal $17.20; delivery fee $1.00; service fee $1.72; tax $0.00; driver tip $4.00; total $23.92. Paid via Google Pay (ending in 4809) $23.92. Sibling of UID 1856 (2026-12-03 pickup order); distinct order confirmation number. No attachments. No List-Unsubscribe header; transactional, never unsubscribe.
- **Action required:** no (receipt only; no order issue, refund, or follow-up requested)
- **Auth:** DKIM pass (header.d=email.chipotle.com, s11.y.mc.salesforce.com), SPF pass, DMARC pass (p=REJECT), ARC pass.
- **Related notes:** [[purchases/Chipotle Order RW2-YA2]]

## 2026-12-29 — Chipotle credit posted to Quicksilver ...4809 — $23.92 (UID 2935)

- **Date:** 2026-12-29T16:14:55Z (credit posted Dec. 28, 2026 per body)
- **Sender:** Capital One | Quicksilver <capitalone@notification.capitalone.com> (To: reedsut@gmail.com; forwarded via Gmail CAF → reed@ffilt.us)
- **Subject:** You have a credit from CHIPOTLE MEX GR ONLINE
- **UID:** 2935 (INBOX, message-id `<E2.50.21248.F7CD33B6@i-0e4dea8a5c606fea8.mta6vrest.sd.prd.sparkpost>`)
- **Classification:** relevant (transactional merchant-credit notice completing the order/receipt chain) — action-required: **no**
- **Summary:** Issuer alert that CHIPOTLE MEX GR ONLINE credited $23.92 to Quicksilver Credit Card ...4809 on Dec. 28, 2026 ("+$23.92 added to your available credit"). Amount matches the 2026-12-26 Chipotle delivery order #RW2-YA2 total $23.92 (UID 2849, paid via Google Pay ending 4809) → the merchant refunded that order to the card. Sender is Capital One (notification family), not chipotle@email.chipotle.com; no refund reason stated in mail. No List-Unsubscribe header (transactional alert; footer opt-out is for the alert type — never unsubscribe).
- **Action required:** no (informational; refund completes receipt chain UID 2849)
- **Related notes:** [[purchases/Chipotle Order RW2-YA2]], [[capital-one#2026-12-29 — You have a credit from CHIPOTLE MEX GR ONLINE (UID 2935)]]
