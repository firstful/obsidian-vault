---
title: Cloudflare — account, zone/domain & invoice notifications
description: Cloudflare account notifications — zone activation confirmations, invoices, and service notices (transactional)
tags: [email-triage, cloudflare]
---

# Cloudflare — account, zone/domain & invoice notifications

## 2026-11-23 — arewefucked.xyz is active on Cloudflare (Free plan) (UID 1344)

- Date: 2026-11-23 14:38 UTC
- UID: 1344 (INBOX) · message-id: <vYT5AsbBRetPjTfAKquVT7ohxDMrZe0fru5A@notify.cloudflare.com>
- Sender: Cloudflare <noreply@notify.cloudflare.com>
- To: reedsut@gmail.com
- Subject: [Confirmation] arewefucked.xyz is active (Free plan)
- Summary: Cloudflare confirmation that zone **arewefucked.xyz** completed verification and is now **active on the Free plan** — "Our network is now boosting arewefucked.xyz's speed and security." Account `Reedsut@gmail[.]com's Account`. Nameservers switched off the registrar defaults (`dns1.registrar-servers.com`, `dns2.registrar-servers.com`) to Cloudflare (`meadow.ns.cloudflare.com`, `noah.ns.cloudflare.com`). Follows the Namecheap registrar contact-verification saga tracked at [[namecheap#2026-11-20 — Verify contact information for domain(s) — arewefucked.xyz (UID 1265)]] (that deadline tracked in [[calendar/2026-12-05 - Verify Namecheap domain contact information (arewefucked.xyz)]]). Transactional account notice: `Feedback-ID` bulk-classification header present but no `List-Unsubscribe` and no `Precedence: bulk`; auth clean (DKIM notify.cloudflare.com + cloudflare-smtp.com, SPF/DMARC pass). To contains "reed" but the auto-unsubscribe gate does NOT apply to transactional mail — no unsubscribe attempted.
- Action required: no (informational confirmation that the zone is active; no response or Rook action needed).
- Related notes: [[namecheap]], [[calendar/2026-12-05 - Verify Namecheap domain contact information (arewefucked.xyz)]]

## 2026-12-01 — Please update your payment information (UID 1713)

- Date: 2026-12-01 09:00 UTC
- UID: 1713 (INBOX) · message-id: <010001a230d58599-ba903ada-36c6-4c89-87a3-18be2f1f6bb5-000000@email.amazonses.com>
- Sender: Cloudflare, Inc. <card-expiring@notify.cloudflare.com> (Reply-To billing@cloudflare.com)
- To: reedsut@gmail.com
- Subject: Please update your payment information
- Summary: Cloudflare (Stripe) billing notice that the Mastercard ending in **4772** on file expires at the end of December 2026; asks to update the payment method before expiry to avoid interruption. Includes a Stripe billing-session link to update the card. Transactional billing notice (no `List-Unsubscribe`); auth clean (DKIM notify.cloudflare.com + amazonses.com, SPF/DMARC pass). To contains "reed" but the auto-unsubscribe gate does NOT apply to transactional mail — no unsubscribe attempted.
- Action required: yes — update the card on file via the Cloudflare/Stripe billing portal before the card expires at month end. Deadline tracked in [[calendar/2026-12-31 - Update Cloudflare payment method (Mastercard 4772 expires)]].
- Related notes: [[calendar/2026-12-31 - Update Cloudflare payment method (Mastercard 4772 expires)]]

## 2026-12-18 — Cloudflare ESA/SSA and Privacy Policy update (effective 2027-01-15) (UID 2562)

- Date: 2026-12-18 23:44 UTC
- UID: 2562 (INBOX) · message-id: <oqOrI7XxsuIlj86dnOrUJyPsEx4pYHbAkMNe@notify.cloudflare.com>
- Sender: Cloudflare <noreply@notify.cloudflare.com>
- To: reedsut@gmail.com
- Subject: Updates to our Terms and Privacy Policy
- Summary: Cloudflare legal notice that the Enterprise Subscription Agreement (ESA), Self-Serve Subscription Agreement (SSA), and Privacy Policy are being updated, effective **2027-01-15**. States the changes won't affect how Reed uses Cloudflare and don't change privacy commitments or personal-data handling; links to the blog post and the updated ESA/SSA/Privacy Policy pages for review. Legal/transactional notice: no `List-Unsubscribe` / `List-Unsubscribe-Post` / `Precedence: bulk` in the raw message; auth clean (DKIM notify.cloudflare.com s=cf-bounce + cloudflare-smtp.com, SPF pass, DMARC pass). To contains "reed" but the auto-unsubscribe gate does NOT apply to transactional mail — no unsubscribe attempted.
- Action required: no (review optional; no response needed). Effective date tracked in [[calendar/2027-01-15 - Cloudflare ESA, SSA and Privacy Policy update effective]].
- Related notes: [[calendar/2027-01-15 - Cloudflare ESA, SSA and Privacy Policy update effective]]

## 2026-12-25 — Automatic SSL/TLS upgrades for your domain (arewefucked.xyz) (UID 2807)

- Date: 2026-12-25 04:46 UTC
- UID: 2807 (INBOX) · message-id: <XrCF9vGUZYRAZaN9CH0Hr15ofQDJNWBAqoKq@notify.cloudflare.com>
- Sender: Cloudflare <noreply@notify.cloudflare.com>
- To: reedsut@gmail.com
- Subject: Automatic SSL/TLS upgrades for your domain
- Summary: Cloudflare notice that Automatic SSL/TLS upgrades were applied for domain **arewefucked.xyz** (encryption mode upgraded from **Full** to **Strict**). Links to dashboard SSL/TLS page for the zone. Notes automatic upgrades are enabled and can be reviewed/disabled in SSL/TLS settings. Transactional service/security notice; no List-Unsubscribe / List-Unsubscribe-Post / Precedence: bulk observed. Auth clean (DKIM notify.cloudflare.com cf-bounce + cloudflare-smtp.com, SPF pass, DMARC pass, ARC pass). To contains "reed" but auto-unsubscribe gate does NOT apply to transactional mail — no unsubscribe attempted.
- Action required: no (informational; confirms stricter origin TLS. Review only if origin cert/SSL mode causes issues).
- Related notes: [[cloudflare#2026-11-23 — arewefucked.xyz is active on Cloudflare (Free plan) (UID 1344)]]
