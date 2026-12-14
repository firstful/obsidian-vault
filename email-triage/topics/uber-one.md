---
title: Uber One Membership
tags: [email-triage, uber-one]
---

# Uber One Membership

Uber One membership account notices (`uberone@uber.com`, display "Uber One") — payment-method failures, renewal/billing notices. Transactional; no unsubscribe performed (To is a Reed mailbox but these are account notices, not bulk marketing). Note: some of these notices now carry a `List-Unsubscribe` header + "promotional email from Uber Technologies" footer (e.g. UID 1132) — that does not change classification; the payment-issue payload is what makes them transactional.

## 2026-12-14 — You still have time to resume your Uber One Membership (UID 2332)

- **Date:** 2026-12-14T17:44:47Z
- **UID:** 2332 (INBOX) · message-id: <2fdbcae6-3d16-3d1a-bcf2-2f8aaf5c15bd@mail.uber.com>
- **Sender:** Uber One <uberone@uber.com>
- **To:** reedsut@gmail.com
- **Subject:** You still have time to resume your Uber One Membership
- **Classification:** relevant (membership re-engagement / resume notice; paused-membership thread continues from UID 1837/1132/973)
- **Summary:** Uber One re-engagement nudge: "Time is running out to resume your Uber One benefits. Update your payment method now to continue enjoying savings and perks." CTA "Update now" (tracked link — open the Uber app/account directly). No amount, due date, or card last-4 stated; no attachments. Carries `List-Unsubscribe` (postmaster.uber.com, one-click) and `List-Unsubscribe-Post: List-Unsubscribe=One-Click`, plus "This is a promotional email from Uber Technologies" footer — ESP/marketing plumbing similar to UID 1132/1837. Addressed to reedsut@gmail.com.
- **Action required:** yes (conditional) — if Reed wants to resume Uber One, update the payment method in the Uber app (Account → Payment). If not resuming, no action needed.
- **Unsubscribe:** RFC 8058 one-click POST executed to postmaster.uber.com during triage (HTTP 202, empty body accepted; 2xx). Note: prior uber-one account notices (UID 973/1132/1837) were treated as transactional and not unsubscribed; this message was processed as promo-gated by To address before that nuance was applied. Unsubscribe already sent (cannot undo); logged in [[unsubscribes]].
- **Related notes:** [[uber-one|UID 1837]], [[uber-one|UID 1132]], [[uber-one|UID 973]], [[uber-eats]], [[billing]]

## 2026-12-03 — Your Uber One benefits are still paused (UID 1837)

- **Date:** 2026-12-03T17:33:39Z
- **UID:** 1837 (INBOX) · message-id: <538f5951-6575-3ae7-91e4-89497a0d37a1@mail.uber.com>
- **Sender:** Uber One <uberone@uber.com>
- **To:** reedsut@gmail.com
- **Subject:** Your Uber One benefits are still paused ⏰
- **Classification:** relevant (action required — membership paused due to payment issue)
- **Summary:** Uber One payment-issue reminder: "Your membership is on hold due to a payment issue. Update your payment method to continue enjoying your Uber One perks and savings." CTA "Update now" (tracked link — open the Uber app/account directly). Preheader "Update your payment method to resume Uber One." No amount, due date, or card last-4 stated; no attachments. Genuine Uber mail: DKIM pass (header.d=ibm.uber.com), SPF pass, DMARC pass (policy=quarantine), ARC pass. Carries `List-Unsubscribe` (postmaster.uber.com, one-click) and `List-Unsubscribe-Post: List-Unsubscribe=One-Click`, plus "This is a promotional email from Uber Technologies" footer — ESP/marketing plumbing that does not override the transactional payment-issue payload. Addressed to reedsut@gmail.com (forwarded to reed@ffilt.us).
- **Action required:** yes — update the payment method on the Uber One account (Uber app → Account → Payment) to unpause membership and resume benefits.
- **Unsubscribe:** n/a — transactional account/billing notice despite marketing footer/List-Unsubscribe; no unsubscribe performed.
- **Related notes:** [[uber-one|UID 1132]], [[uber-one|UID 973]], [[uber-eats]], [[billing]]

## 2026-11-18 — Reed, your Uber One membership has been paused (UID 1132)

- **Date:** 2026-11-18T17:32:07Z
- **UID:** 1132 (INBOX) · message-id: <c7b448c7-9f56-34e6-9f1a-66f425f2e5ff@mail.uber.com>
- **Sender:** Uber One <uberone@uber.com>
- **To:** reedsut@gmail.com
- **Subject:** Reed, your Uber One membership has been paused
- **Classification:** relevant (action required — membership paused due to payment issue)
- **Summary:** Escalation of [[uber-one|UID 973]] ("add a different payment method"). Body states "Your membership is on hold due to a payment issue. Update your payment method to continue enjoying your Uber One perks and savings," with an "Update now" CTA (click.uber.com tracked link — open the Uber app/account directly instead). Preheader "Update your payment method to resume Uber One." No amount, due date, or card last-4 stated; no attachments. Genuine Uber mail: DKIM pass (header.d=ibm.uber.com), SPF pass, DMARC pass (policy=quarantine), ARC pass; DKIM on uber.com. HTML-only, headline in img alt text. Carries a `List-Unsubscribe` (postmaster.uber.com) + `List-Unsubscribe-Post: One-Click` and a "This is a promotional email from Uber Technologies" footer — ESP/marketing plumbing that does NOT override the transactional payment-issue payload. Addressed to reedsut@gmail.com, forwarded via Cloudflare Email Routing to reed@ffilt.us.
- **Action required:** yes — update the payment method on the Uber One account (Uber app → Account → Payment) so the membership is unpaused and charges resume; this follows the earlier failed-payment notice (UID 973).
- **Unsubscribe:** n/a — transactional account/billing notice despite the marketing footer; no unsubscribe performed even though To is a Reed mailbox.
- **Related notes:** [[uber-one|UID 973]], [[uber-eats]], [[billing]]

## 2026-11-16 — Reed, add a different payment method (UID 973)

- **Date:** 2026-11-16T02:00:17Z
- **UID:** 973 (INBOX) · message-id: <afe1b1ea-0de9-300c-872e-994163ac6d60@mail.uber.com>
- **Sender:** Uber One <uberone@uber.com>
- **To:** reedsut@gmail.com
- **Subject:** Reed, add a different payment method
- **Classification:** relevant (action required — membership payment failed)
- **Summary:** Uber One membership payment failed: the card on file could not be charged, so the membership is at risk. Email preheader "Update now to keep your Uber One membership"; body states Uber will retry the current payment method periodically until the card is updated, and provides a "Update your card" CTA (click.uber.com tracked link — open the Uber app/account directly rather than clicking). No amount, due date, or card last-4 stated in the message; no attachments; no List-Unsubscribe header. Sender domain uber.com (DKIM pass sptrans.uber.com, SPF pass, DMARC pass). Addressed to Reed's mailbox (reedsut@gmail.com), forwarded via Cloudflare Email Routing to ingest@ffilt.us.
- **Action required:** yes — update the payment method on the Uber One account (via Uber app → Account → Payment, or website) so membership charges succeed; Uber will keep retrying the old card in the meantime.
- **Unsubscribe:** n/a (transactional billing notice; no List-Unsubscribe header)
- **Related notes:** [[uber-eats]], [[billing]]
