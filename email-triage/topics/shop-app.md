---
title: Shop app (Shopify) — Gift Shop gift-guide and product-recommendation marketing
tags: [email-triage, shop-app]
---

# Shop app (Shopify) — Gift Shop gift-guide and product-recommendation marketing

## 2026-12-03 — Shop: "Your $20 expires soon ⏳" (UID 1826)

- **UID / Message-ID:** 1826 (INBOX) / <E1020100-18EDC95F4D95DD9E-7CC864C3@shopify.com>
- **Date:** 2026-12-03T15:53:57Z
- **From:** Shop <noreply@email.shop.app>
- **To:** emileesutliff@gmail.com
- **Subject:** Your $20 expires soon ⏳
- **Summary:** Promotional Shop app (Shopify) reminder that a $20 welcome-gift discount expires soon — "Your $20 welcome gift is waiting / Spend it in any store you like on Shop / Get $20", with a December 5, 2026 claim-by deadline for a $20 discount valid with this email, plus a product carousel (Invizi USA Nundies Youth Pants - Medium $11.50, Loops Lab Starter Set $139.00, Advwin LED Sensory Activity Table with Storage $154.99) and "Get $20" CTA. Footer states "This email contains promotional or sponsored content" and points at Shopify, 151 O'Connor Street, Ground floor, Ottawa ON, K2P 2L8. 70,583 bytes, HTML-only (no text/plain part), no attachments. DKIM pass on email.shop.app (s1) and sendgrid.info (smtpapi), DMARC pass (reject, policy=reject), ARC pass via Gmail forward, SPF pass. RFC 8058 one-click List-Unsubscribe present (shop.app/unsubscribe) with List-Unsubscribe-Post: List-Unsubscribe=One-Click. No order, cart, billing, account, or household action. The December 5 claim window is a promo deadline, not a household obligation — no calendar note.
- **Action required:** no
- **Classification:** promo/marketing.
- **Auto-unsubscribe:** NOT performed. Envelope to_addr = emileesutliff@gmail.com (no "reed" substring) → recipient gate fails; do not unsubscribe another household member's mail despite List-Unsubscribe being present.

## 2026-11-10 — Shop: "Need gift recs? Explore the Gift Shop 🎁"

- UID: 672 (INBOX) · message-id: <E1020100-18E6CE241A0869AB-719DED09@shopify.com>
- From: Shop <noreply@email.shop.app>
- To: reedsut@gmail.com (forwarded via Cloudflare Email Routing, `Return-Path: reedsut+caf_=ingest=ffilt.us@gmail.com`)
- Date: 2026-11-10T22:02:36Z
- Summary: Holiday gift-shopping marketing blast for the Shop app's "Gift Shop" (Shopify's consumer shopping app). No order, cart, account or reward facts — content is editorial gift-guide curation plus sponsored product picks: "Find gift guides for every kind of person", three-step how-to (explore gift guides "from athletes to mathletes", make custom gift lists, shop and share picks), a "Shop gifts for you, too" carousel (Stanley 1913 Quencher H2.0, United Brick Co bulk LEGO Duplo, SparkJump birdhouse), then a "Shop now" CTA. Footer states outright "This email contains promotional or sponsored content" and points at Shopify, 151 O'Connor Street, Ottawa ON. 97,969 bytes, no attachments, **HTML-only** (no `text/plain` part — the standard `email` walk yields nothing, so strip `<style>`/tags to read it; usable prose is only ~2.3 KB). Delivery: dkim=pass on `mailer3.email.shop.app` (`s=pdk2`) and `mailgun.org`, plus RFC 8058 one-click `List-Unsubscribe` (shop.app/unsubscribe). No account, billing, order, deadline or household action implied.
- Action required: no
- Notes: Promo / marketing. Backfilled 2026-11-11 (event id 672 stored during a triage outage; event id == UID here, confirmed by envelope). Repo-wide dup scan of all 59 markdown files found no prior triage entry for UID 672, this message-id, or sender `email.shop.app`; the only hit was an unsubscribe-attempt row in `topics/unsubscribes.md` (`| 2026-11-10 | noreply@email.shop.app | reedsut@gmail.com | INBOX/545 | $50 Shop Cash ends tonight! ⏰ | POST | 404 | One-click POST returned 404 |`) — a **different message** (INBOX/545, a Shop Cash promo whose one-click POST 404'd), not a triage record, so the census row was left untouched and this entry is genuinely new. No unsubscribe performed (backfill run — unsubscribes excluded), despite the To address being a Reed mailbox (`reedsut@gmail.com`) which would normally trip the recipient-based auto-unsubscribe gate. Silent on Discord (action-required = no).

## 2026-11-25 — Shop: "See what's in store for Black Friday 👀" (UID 1485)

- **UID / Message-ID:** 1485 / `<E1020100-18EB574326CFD94D-B4470DBC@shopify.com>`
- **Date:** 2026-11-25T16:40:22Z
- **From:** Shop <noreply@email.shop.app>
- **To:** reedsut@gmail.com (forwarded via Cloudflare Email Routing, `Return-Path: reedsut+caf_=ingest=ffilt.us@gmail.com`; delivered to reed@ffilt.us)
- **Subject:** See what's in store for Black Friday 👀
- **Summary:** Black Friday promotional blast from the Shop app (Shopify's consumer shopping app) — "The season's best deals, picked for you", a curated grid of discounted products (KidKraft, SparkJump, Mantis, United Brick Co, Surprise Box Depot, Stud Tubs, etc.) with "Save $X" badges, plus a snow-globe holiday CTA. Footer states "This email contains promotional or sponsored content" and points at Shopify, 151 O'Connor Street, Ottawa ON. No order, cart, account, billing, deadline or household action. 89,057 bytes, HTML-only, no attachments. DKIM pass on `mailer3.email.shop.app` (`s=pdk2`) and `mailgun.org`; ARC pass via Gmail forward; DMARC pass (p=REJECT). RFC 8058 one-click `List-Unsubscribe: <https://shop.app/unsubscribe?d=…>` with `List-Unsubscribe-Post: List-Unsubscribe=One-Click`.
- **Action required:** no
- **Classification:** promo/marketing — Black Friday product-deal roundup.
- **Auto-unsubscribe:** To contains "reed" → attempted. POST (RFC 8058 one-click) to the List-Unsubscribe HTTPS URL → 404 Not Found; GET fallback → 429 Too Many Requests (rate limited). Logged in `topics/unsubscribes.md`. No mailto fallback (HTTPS mechanism present).

## 2026-11-25 — Shop: "Your tonies® cart? It's saved on Shop ☃️"

- UID: 1487 (INBOX) · message-id: <E1020100-18EB577697D4A346-F5C10A15@shopify.com>
- From: Shop <noreply@email.shop.app>
- To: emileesutliff@gmail.com
- Date: 2026-11-25T16:44:03Z
- Summary: Cart-abandonment promo from the Shop app (Shopify) reminding the recipient that a tonies® cart is saved. Marketing only — no order, billing, deadline, or household action. 106,493 bytes, no attachments.
- Action required: no
- Notes: Promo / marketing. To address (emileesutliff@gmail.com) contains no "reed" substring, so no auto-unsubscribe performed. Silent on Discord (action-required = no).

## 2026-11-28 — Shop: "Get $20 off 🎁" (UID 1614)

- UID / Message-ID: 1614 (INBOX) / <E1020100-18EC3ECE5B43EE2F-6FDBC2F4@shopify.com>
- Date: 2026-11-28T15:23:27Z
- From: Shop <noreply@email.shop.app>
- To: emileesutliff@gmail.com
- Subject: Get $20 off 🎁
- Summary: Promotional welcome-gift offer from the Shop app (Shopify) — "Unwrap your welcome gift / Spend it in any store you like on Shop / Claim $20", with a December 5 claim-by deadline for a $20 discount valid with this email, plus a "Brands you love live here" product carousel (Loops Lab Starter Set $139.00, Advwin LED Sensory Activity $154.99, QuietSense Sound Reducing $63.00) and "Claim $20" CTA. Footer states "This email contains promotional or sponsored content" and points at Shopify, 151 O'Connor Street, Ottawa ON, K2P 2L8. 72,958 bytes, HTML-only (no text/plain part), no attachments. DKIM pass on email.shop.app (s1) and sendgrid.info (smtpapi), DMARC pass (reject), ARC pass via Gmail forward. RFC 8058 one-click List-Unsubscribe present (shop.app/unsubscribe) with List-Unsubscribe-Post: List-Unsubscribe=One-Click. No order, cart, billing, account or household action. The December 5 deadline is a promo claim window, not a household obligation — no calendar note.
- Action required: no
- Classification: promo/marketing.
- Auto-unsubscribe: NOT performed. Envelope to_addr = emileesutliff@gmail.com (no "reed" substring) → recipient gate fails; do not unsubscribe another household member's mail despite List-Unsubscribe being present.

## 2026-12-01 — Shop: "Your $20 is waiting 🎁" (UID 1728)

- UID / Message-ID: 1728 (INBOX) / <E1020100-18ED2B95AAF70E76-0D736F3C@shopify.com>
- Date: 2026-12-01T15:42:28Z
- From: Shop <noreply@email.shop.app>
- To: emileesutliff@gmail.com
- Subject: Your $20 is waiting 🎁
- Summary: Promotional welcome-gift offer from the Shop app (Shopify) — "Your welcome gift won't wait around / Spend it in any store you like on Shop / Claim $20", with a December 5, 2026 claim-by deadline for a $20 discount valid with this email, plus a product carousel (Loops Lab Starter Set $139.00, Advwin LED Sensory Activity $154.99, Invizi USA Nundies Youth Pants - Medium $11.50) and "Claim $20" CTA. Footer states "This email contains promotional or sponsored content" and points at Shopify, 151 O'Connor Street, Ground floor, Ottawa ON, K2P 2L8. 72,725 bytes, HTML-only (no text/plain part), no attachments. DKIM pass on email.shop.app (s1) and sendgrid.info (smtpapi), ARC pass, SPF pass. RFC 8058 one-click List-Unsubscribe present (shop.app/unsubscribe) with List-Unsubscribe-Post: List-Unsubscribe=One-Click. No order, cart, billing, account, or household action. The December 5 claim window is a promo deadline, not a household obligation — no calendar note.
- Action required: no
- Classification: promo/marketing.
- Auto-unsubscribe: NOT performed. Envelope to_addr = emileesutliff@gmail.com (no "reed" substring) → recipient gate fails; do not unsubscribe another household member's mail despite List-Unsubscribe being present.

## 2026-12-17 — Shop: "Your cart? It's saved on Shop ☃️" (UID 2484)

- **UID / Message-ID:** 2484 (INBOX) / <E1020100-18F1E877C485CF72-07189A3D@shopify.com>
- **Date:** 2026-12-17T02:08:47Z
- **From:** Shop <noreply@email.shop.app>
- **To:** emileesutliff@gmail.com
- **Subject:** Your cart? It's saved on Shop ☃️
- **Summary:** Shop app (Shopify) cart-saved / holiday-carts marketing promo ("Save all your holiday carts and get special offers", Shop app download CTA, product carousel including Flare Audio / tonies-style featured items visible in HTML). 95,999 bytes, HTML-only, no attachments. DKIM pass (mailer3.email.shop.app + mailgun.org), DMARC pass (reject, header.from=shop.app), ARC/SPF pass. RFC 8058 one-click List-Unsubscribe present (shop.app unsubscribe endpoint) with List-Unsubscribe-Post: List-Unsubscribe=One-Click. No order, billing, account, or household action.
- **Action required:** no
- **Classification:** promo/marketing.
- **Auto-unsubscribe:** NOT performed. Envelope to_addr = emileesutliff@gmail.com (no "reed" substring) → recipient gate fails; do not unsubscribe another household member's mail despite List-Unsubscribe being present.

## 2026-12-07 — Shop: "Your cart? It's saved on Shop ☃️" (UID 1976)

- **UID / Message-ID:** 1976 (INBOX) / <E1020100-18EED7E9680B19F5-FC78180C@shopify.com>
- **Date:** 2026-12-07T02:31:39Z
- **From:** Shop <noreply@email.shop.app>
- **To:** emileesutliff@gmail.com
- **Subject:** Your cart? It's saved on Shop ☃️
- **Summary:** Cart-abandonment promo from the Shop app (Shopify) reminding the recipient that a saved cart is waiting on Shop. Marketing only — no order, billing, deadline, or household action. 109,085 bytes, no attachments.
- **Action required:** no
- **Classification:** promo/marketing.
- **Auto-unsubscribe:** NOT performed. Envelope to_addr = emileesutliff@gmail.com (no "reed" substring) → recipient gate fails; do not unsubscribe another household member's mail despite List-Unsubscribe being present.

## 2026-12-18 — Shop: "Need last-minute gifts? 👀" (UID 2534)

- **UID / Message-ID:** 2534 (INBOX) / <E1020100-18F260595A2E92AB-0043E8AE@shopify.com>
- **Date:** 2026-12-18T14:45:38Z
- **From:** Shop <noreply@email.shop.app>
- **To:** reedsut@gmail.com
- **Subject:** Need last-minute gifts? 👀
- **Summary:** Last-minute gifting promo from the Shop app (Shopify) — "Shop gifts that don't need shipping": instant gifts (gift cards, subscription gifts), a "Shop for yourself, too" carousel (United Brick Co bulk LEGO Duplo, SparkJump Birdhouse Kit, KidKraft Building Bricks table), plus a shipping-cutoff disclaimer and "Shop now" CTA. Footer states "This email contains promotional or sponsored content" and points at Shopify, 151 O'Connor Street, Ottawa ON. 90,373 bytes, HTML-only, no attachments; DKIM pass (mailer3.email.shop.app s=pdk2, mailgun.org), Feedback-ID t_217915:c_172981:e_shopapp:shopify. No order, cart, billing, account, or household action.
- **Action required:** no
- **Classification:** promo/marketing.
- **Auto-unsubscribe:** performed. Envelope to_addr = reedsut@gmail.com (contains "reed") → gate passes. RFC 8058 one-click POST to the shop.app List-Unsubscribe HTTPS URL returned HTTP 200 with a 2-byte body (accepted) — first confirmed acceptance from this sender family after a long run of 404/429s. Logged in `unsubscribes.md`.

## 2027-01-01 — Shop: "Track your tonies® order 📦" (UID 3027)

- **UID / Message-ID:** 3027 (INBOX) / <E1020100-18F6B513FCAD3767-84AEF6AC@shopify.com>
- **Date:** 2027-01-01T17:23:18Z
- **From:** Shop <noreply@email.shop.app>
- **To:** emileesutliff@gmail.com
- **Subject:** Track your tonies® order 📦
- **Summary:** Shop app (Shopify) order-tracking notification promo for the household's tonies order — renders the merchant card "tonies®" with status "Fulfilled_partially" and a "Track your order" CTA into the Shop app; body copy "Track every holiday order to your door / See order details, receipts, and tracking for every purchase from millions of stores" plus a "$10 Shop Cash with Shop Pay / Chat with Muse" ad block. Footer states "This email contains promotional or sponsored content" and points at Shopify, 151 O'Connor Street, Ground floor, Ottawa ON, K2P 2L8. 77,636 bytes, HTML-only (no text/plain part — the email walk's "plain" payload is raw HTML; strip `<style>`/tags, usable prose ~1 KB), no attachments. DKIM/DMARC/SPF/ARC pass (verdicts in ARC-Authentication-Results continuation lines; top Authentication-Results truncated). Feedback-ID t_210730:c_28883:e_shopapp:shopify. RFC 8058 one-click List-Unsubscribe present (shop.app/email/unsubscribe) with List-Unsubscribe-Post: List-Unsubscribe=One-Click. Correlates with [[Tonies Order 7512991329]] (transactional partial-shipment notice was UID 3006 from hello@tonies.com; this is the Shop-app side notification, not a tonies send). No new shipment, delivery date, billing, or household action.
- **Action required:** no
- **Classification:** promo/marketing.
- **Auto-unsubscribe:** NOT performed. Envelope to_addr = emileesutliff@gmail.com (no "reed" substring) → recipient gate fails; do not unsubscribe another household member's mail despite List-Unsubscribe being present.
