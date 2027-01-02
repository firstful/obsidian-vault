---
title: Amazon Baby Registry
description: Amazon.com Baby Registry account/onboarding mail for the Sutliff household registry (no-reply@amazon.com, SES transport)
tags: [email-triage, amazon-baby-registry, amazon]
---

# Amazon Baby Registry

Onboarding/lifecycle mail from the Amazon Baby Registry service (`no-reply@amazon.com`, "Amazon.com Baby Registry", Amazon SES transport). Distinct stream from [[amazon-orders]] (order/shipment status). Household context: the family's baby registry (see also [[cord-blood-registry]], [[what-to-expect]]).

## 2027-01-02 — Welcome to Amazon Baby Registry! (UID 3055)

- **Date:** 2027-01-02T17:26:37Z
- **Sender:** "Amazon.com Baby Registry" <no-reply@amazon.com> (to emileesutliff@gmail.com, Gmail-forwarded via ingest@ffilt.us -> reed@ffilt.us)
- **Subject:** Welcome to Amazon Baby Registry!
- **Message-ID:** <010001a2d7706734-47bf160f-49d1-400c-952f-498078a0025d-000000@email.amazonses.com>
- **UID:** 3055 (INBOX)
- **Classification:** relevant — service-creation welcome documenting a household fact (Amazon Baby Registry created for Emilee); onboarding CTA content, not a bulk promo blast
- **Summary:** Congratulatory welcome confirming an Amazon Baby Registry exists, with links to build the registry, the baby checklist, shopping guides, and registry benefits (Welcome Box, Completion Discount, Diaper fund, Group Gifting). No verification step, no code, no order, no invoice, no dated event, no deadline. Genuine Amazon mail: DKIM pass d=amazon.com + d=amazonses.com, SPF pass (SES client-ip 54.240.13.99, bounces.amazon.com), ARC pass, Message-ID @email.amazonses.com, Feedback-ID/SES headers, X-AMAZON-MAIL-RELAY-TYPE: notification. Registry management links (completion discount/welcome box) deliberately not reproduced.
- **Action required:** no — informational; registry exists and is accessible from Emilee's Amazon account. Watch for future registry stream mail (gift purchases, group gifting, completion-discount deadlines) which may carry real dates.
- **Auto-unsubscribe:** n/a — To is emileesutliff@gmail.com (no "reed" -> Reed-recipient gate fails); independently confirmed zero mechanism: List-Unsubscribe and List-Unsubscribe-Post headers absent, Precedence/List-Id absent, raw body grep for unsubscribe/opt-out anchors = 0 hits. No unsubscribes.md row (not Reed-recipient, no endpoint).
- **Related notes:** [[amazon-orders]] (separate Amazon order-status stream), [[cord-blood-registry]] (parallel newborn-services marketing stream), [[what-to-expect]] (expecting-context)
