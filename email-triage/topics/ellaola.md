---
title: EllaOla — order confirmations, subscription/shipping notices, and login codes
tags: [email-triage, ellaola, marketing, auth]
---

# EllaOla — orders, subscription/shipping notices, and login codes

Mail from EllaOla (`info@ellaola.com` via Klaviyo/Shopify, and `login@auth.skio.com` for account login codes). Subscription renewal reminders include a Klaviyo subscription portal (send-now / delay / manage). Login codes are transactional/security mail.

- No `List-Unsubscribe` / `List-Unsubscribe-Post` header observed on Klaviyo marketing; unsubscribe is via the Klaviyo footer link (`manage.kmail-lists.com/subscriptions/unsubscribe`) only.
- Addressed to `emileesutliff@gmail.com`, not Reed → no auto-unsubscribe gating; left untouched.

## 2026-11-24 — EllaOla: "Your EllaOla upcoming shipment" (UID 1391)

- UID: 1391 (INBOX) · message-id: <01M861B7WKRSXJ0PD5BSGY883E@klaviyomail.com>
- To: emileesutliff@gmail.com
- Summary: Klaviyo subscription-renewal reminder: "Your subscription from EllaOla is set to renew shortly." Recurring subscription (every 4 weeks); next charge/renewal pin date 2026-11-27T23:30:36Z. Includes subscription portal links (send now, delay 1/2 weeks, manage). Marketing only — no booking, payment failure, or account action implied.
- Action required: no
- Notes: Classified promo/marketing (shipping/subscription notification). To lacks "reed" → no auto-unsubscribe. No List-Unsubscribe header (footer-only Klaviyo link).

## 2026-12-01 — EllaOla: "Order #2969814 confirmed!" (UID 1711)

- UID: 1711 (INBOX) · message-id: <E1020004-18ED0EF6C6AA9C86-88674E6A@shopify.com>
- To: emileesutliff@gmail.com
- Summary: Shopify order confirmation from EllaOla (store+57687900323@t.shopifyemail.com): Order #2969814, Kids' Essential Multivitamin — Tasteless + Iron, qty 1, every 4 weeks (subscription), subtotal $79.00 + shipping $5.00 + tax $5.67 = $89.67 USD. Paid via Mastercard ending 4780. Shipping to Emilee Sutliff, 12703 Stonecreek Dr, Pickerington, OH 43147. Standard shipping; HSA/FSA reimbursement eligible. Order date 2026-12-01.
- Action required: no
- Notes: Classified relevant (transactional order confirmation / purchase), not marketing. To lacks "reed" → no auto-unsubscribe gating (and not promo). Related purchase note: [[purchases/EllaOla Order 2969814]].
## 2026-12-05 — EllaOla: "A shipment from order #2969814 is out for delivery" (UID 1942)

- UID: 1942 (INBOX) · message-id: <E1020004-18EE778C329A2DFF-4F0B8181@shopify.com>
- To: emileesutliff@gmail.com
- Summary: Shopify shipping notification from EllaOla (store+57687900323@t.shopifyemail.com): Order #2969814 (Kids' Essential Multivitamin — Tasteless + Iron, qty 1, every 4 weeks subscription) is out for delivery. Estimated delivery date 2026-12-05. Tracking: VHHFTF7PAZ85G5 (Shipveho). Links to same order as UID 1711 confirmation.
- Action required: no
- Notes: Classified promo/marketing shipping notification (delivery status update), action no. To lacks "reed" → no auto-unsubscribe gating; no List-Unsubscribe header observed. Paper-trail entry linked to existing order confirmation UID 1711 / [[purchases/EllaOla Order 2969814]]. No calendar note (delivery ETA, not appointment/bill due date).

## 2026-12-29 — EllaOla: "Your EllaOla login code is 2771 (expires in 10 minutes)" (UID 2923)

- UID: 2923 (INBOX) · message-id: <1a5df2fb-4cd0-4dff-9bce-f79459d0fcb7@mtasv.net>
- From: EllaOla <login@auth.skio.com> (Skio auth)
- To: emileesutliff@gmail.com
- Summary: One-time EllaOla login code (2771) delivered via Skio auth; code expires in 10 minutes. Transactional account-access email (not an order/subscription notice).
- Action required: no
- Notes: Classified relevant/transactional security mail (login code), not marketing. To lacks "reed" → no auto-unsubscribe. No unsubscribe flow attempted. No calendar/purchase note needed (ephemeral code).
