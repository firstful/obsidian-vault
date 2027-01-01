---
title: Namecheap — account, domain verification, order/billing & Private Email mail
description: Namecheap domain-registrar account/contact-verification and billing/order notices plus Private Email product/marketing mail
tags: [email-triage, namecheap]
---

# Namecheap — account, domain verification, order/billing & Private Email mail

## 2027-01-01 — Private Email auto-renewal payment failed again (ffilt.us) (UID 3019)

- Date: 2027-01-01 11:26 UTC
- UID: 3019 (INBOX) · message-id: <TGFb_qIsQUKB_SbOSVyImA@geopod-ismtpd-59>
- Sender: Namecheap Support <support@namecheap.com>
- To: reedsut+namecheap@gmail.com (delivered to reed@ffilt.us via ingest)
- Subject: Sorry, we couldn’t auto-renew your subscription
- Summary: Namecheap says it tried to renew the **Private Email** subscription for **ffilt.us** and could not process the payment (same template as UID 2659). The email asks Reed to update payment details or renew manually if starting a new plan. Subscription details printed: plan name `Private-launch`, domain `ffilt.us`, expiration date **Jan 16, 2027**, subscribed on Jan 16, 2023, billing period 12 months, renewal price **$14.88** (*applicable fees and taxes may apply). Namecheap states that if the subscription is not renewed manually, it will attempt payment **one more time**. Suggested causes listed: lack of funds in the Namecheap account, outdated card details or insufficient balance, or new RBI regulations for Indian banks. No `List-Unsubscribe` / `List-Unsubscribe-Post` headers; links are `mailtrackemailout1.namecheap.com` click trackers — transactional billing notice, so the auto-unsubscribe gate does NOT apply despite the To address containing "reed". Follow-up to UID 2182 (expired-card warning) and UID 2659 (prior auto-renew failure); tracked in [[calendar/2026-12-17 - Update Namecheap expired credit card before ffilt.us Private Email auto-renewal]].
- Action required: yes (Reed must update the card/payment method or renew manually in the Namecheap account before the retry / Jan 16, 2027 expiry; no Rook action)


## 2026-12-22 — Private Email auto-renewal payment failed (ffilt.us) (UID 2659)

- Date: 2026-12-22 11:27 UTC
- UID: 2659 (INBOX) · message-id: <9g63VcmWSVyx3EwpZvkJBg@geopod-ismtpd-98>
- Sender: Namecheap Support <support@namecheap.com>
- To: reedsut+namecheap@gmail.com (delivered to reed@ffilt.us via ingest)
- Subject: Sorry, we couldn’t auto-renew your subscription
- Summary: Namecheap says it tried to renew the **Private Email** subscription for **ffilt.us** and could not process the payment. The email asks Reed to update payment details (or renew manually if starting a new plan). Subscription details printed: plan name `Private-launch`, domain `ffilt.us`, expiration date **Jan 16, 2027**, subscribed on Jan 16, 2023, billing period 12 months, renewal price **$14.88** (*applicable fees and taxes may apply). Namecheap states that if the subscription is not renewed manually, it will attempt payment **one more time**. Suggested causes listed: lack of funds in the Namecheap account, outdated card details or insufficient balance, or new RBI regulations for Indian banks. No `List-Unsubscribe` / `List-Unsubscribe-Post` headers, and the links are `mailtrackemailout1.namecheap.com` click trackers — transactional billing notice, so the auto-unsubscribe gate does NOT apply despite the To address containing "reed". Follow-up to the 2026-12-11 expired-card warning (UID 2182); tracked in [[calendar/2026-12-17 - Update Namecheap expired credit card before ffilt.us Private Email auto-renewal]].
- Action required: yes (Reed must update the card/payment method or renew manually in the Namecheap account before the retry / Jan 16, 2027 expiry; no Rook action)

## 2026-12-11 — Expired credit card blocks auto-renewal (privateemail-launch for ffilt.us) (UID 2182)

- Date: 2026-12-11 03:03 UTC
- UID: 2182 (INBOX) · message-id: <k6GJZvuZSzmi9gIhe4NaDg@geopod-ismtpd-9>
- Sender: Namecheap Renewals <renewals@namecheap.com>
- To: reedsut+namecheap@gmail.com (delivered to reed@ffilt.us via ingest)
- Subject: Reed, update expired credit card for auto-renewal
- Summary: Namecheap reports the default credit card on file has expired. Auto-renewal for **privateemail-launch for ffilt.us** (expires/renews Jan 16, 2027; renewal cost $14.88, total $14.88* before applicable fees/taxes) will not succeed during the auto-renewal window **2026-12-17 to 2027-01-15** unless the card is updated. Namecheap will try account funds first, then the default card. No `List-Unsubscribe` / marketing headers; transactional billing/account notice. Auth clean (DKIM pass namecheap.com + sendgrid.info, SPF/DMARC pass). Action/deadline tracked in [[calendar/2026-12-17 - Update Namecheap expired credit card before ffilt.us Private Email auto-renewal]].
- Action required: yes (update/replace expired credit card on Namecheap before 2026-12-17 so privateemail-launch for ffilt.us can auto-renew; Reed must do this in Namecheap account — no Rook action).

## 2026-11-20 — Verify contact information for domain(s) — arewefucked.xyz (UID 1266, re-send of UID 1265)

- Date: 2026-11-20 23:17 UTC
- UID: 1266 (INBOX) · message-id: <qYTStSllTQeILOC3St_zCw@geopod-ismtpd-56>
- Sender: Namecheap Support <support@namecheap.com>
- To: Reed <reedsut+namecheap@gmail.com>
- Subject: Action required: Verify your contact information for your domain(s)
- Summary: Re-send of the ICANN registrar contact-verification notice tracked in full at [[namecheap#2026-11-20 — Verify contact information for domain(s) — arewefucked.xyz (UID 1265)]] — same domain (**arewefucked.xyz**), same contact info (Reed Sutliff / `reedsut+namecheap@gmail.com`), same **2026-12-05** suspension deadline, and the SAME verification key (`f0179ccf…`) as UID 1265. Arrived ~20 min later with a different MTA queue id (`ismtpd-56` vs `ismtpd-82`); body wording identical. No new information or new deadline — one underlying event, no second calendar note (deadline tracked in [[calendar/2026-12-05 - Verify Namecheap domain contact information (arewefucked.xyz)]]). No `List-Unsubscribe`/`Precedence: bulk` headers, auth clean (DKIM namecheap.com + sendgrid.info, SPF/DMARC pass) — transactional account notice, so the auto-unsubscribe gate does NOT apply despite the "reed" To address.
- Action required: yes — the same verification remains due by 2026-12-05, already tracked on UID 1265 and the calendar note; this re-send adds no new action beyond the pending verification (Reed must click the verification link — no Rook action).

## 2026-11-20 — Verify contact information for domain(s) — arewefucked.xyz (UID 1265)

- Date: 2026-11-20 22:57 UTC
- UID: 1265 (INBOX) · message-id: <XgHpWv5yRv23PBIJPSt49Q@geopod-ismtpd-82>
- Sender: Namecheap Support <support@namecheap.com>
- To: reedsut+namecheap@gmail.com (delivered to reed@ffilt.us via ingest)
- Subject: Action required: Verify your contact information for your domain(s)
- Summary: Namecheap (ICANN registrar contact-data verification) asks Reed to confirm the registrant contact info on file for domain **arewefucked.xyz** — name "Reed Sutliff", email `reedsut+namecheap@gmail.com`. If not verified by **2026-12-05**, the domain will be **suspended**. Action: open the "Verify your contact information" link in the email (raa.namecheap.com `ConfirmProfile.aspx`; verification key redacted here — public vault) or paste the URL into a browser to confirm; no further action after that. Auth is clean (DKIM pass namecheap.com + sendgrid.info, SPF/DMARC pass, policy=reject). No `List-Unsubscribe`/`Precedence: bulk`/bulk-ESP marketing payload — transactional/account notice, so the auto-unsubscribe gate does NOT apply. Deadline tracked in [[calendar/2026-12-05 - Verify Namecheap domain contact information (arewefucked.xyz)]].
- Action required: yes (verify domain contact info by 2026-12-05 or the domain is suspended; Reed/Rook must click the verification link — no Rook action beyond flagging)

## 2026-11-20 — Namecheap order summary: domain registration, order #220122484

- UID: 1264 (INBOX) · message-id: <oaGG2q-7QteIKMOnfujTsQ@geopod-ismtpd-55>
- Date: 2026-11-20 22:56 UTC (05:56 PM EST)
- Sender: Namecheap Support <support@namecheap.com>
- To: reedsut+namecheap@gmail.com
- Subject: Namecheap Order Summary (Order# 220122484);
- Summary: Transactional purchase receipt for Namecheap account `ffiltus` — $1.70 charged to credit card ****4772: 1-year domain registration `arewebfucked.xyz` ($1.50) + ICANN fee ($0.20), with free Domain Privacy ($0.00). Order #220122484, transaction ID 267130389, Stripe approval ch_3Ue0ivI2aKwfvOvn0cJ3vF59. No `List-Unsubscribe` / `List-Unsubscribe-Post` / `Precedence` / `List-Id` / `Feedback-ID` headers — genuine transactional receipt, not marketing. Auth clean: DKIM pass namecheap.com (s1) + sendgrid.info (smtpapi), SPF pass, DMARC pass (reject), ARC pass.
- Action required: no (receipt only; no reply, payment, or link needed)
- Notes: Auto-unsubscribe gate does NOT apply — message is transactional, not promo, despite To containing "reed". No concrete renewal due date stated (1-year term only), so no calendar note. Sibling to uid 669 marketing blast — same sender domain, opposite class (payload + bulk fingerprint decide).

## 2026-11-10 — Namecheap: "Private Email on iOS and Android"

- UID: 669 (INBOX) · message-id: <AaQDDl6NTYyO_FWnxD9-3Q@geopod-ismtpd-125>
- To: reedsut+namecheap@gmail.com
- Summary: Launch announcement for the new Namecheap Private Email mobile app (iOS + Android) — pitches AI email drafts, customizable swipe actions and offline mode, with App Store / Google Play download links, a "View in browser" header and a 24/7-support footer. No account, billing, renewal, security, or deadline content. Bulk-mail fingerprint (Iterable Feedback-ID 27997872:20959647:9775:iterable) consistent with a marketing blast from Namecheap's ESP.
- Action required: no (product marketing; nothing to do — no reply, renewal or link needed)
- Notes: Backfilled 2026-11-11 (message stored 2026-11-10 21:38Z during a triage outage; 48,851 bytes, no attachments, HTML+plain). Distinct campaign from the earlier pesupport "Reminder: Private Email webmail is changing" notice (tracked only in the unsubscribes table) — different subject and message-id. No unsubscribe performed (backfill run).

## 2026-12-23 — Keep your plan active: Private Email grace period ends 2026-12-25 (UID 2728)

- Date: 2026-12-23 21:50 UTC (22:50 +0100)
- UID: 2728 (INBOX) · message-id: <20261223223915.9971E9BCCFCFC432@noreply.sginet.it>
- Sender: Renewal Team <notif@noreply.sginet.it>
- To: reed@ffilt.us
- Subject: Keep your plan active
- Summary: Namecheap Private Email subscription notice for the ffilt.us domain. HTML-only body (no plain part; 3,429 bytes HTML) states the current subscription period **ended 25/11/2026** and a **30-day grace period** is active: the mailbox can be renewed **before 25/12/2026**. If the grace period ends without renewal the subscription may enter a **redemption stage**, where restoring service requires contacting support and some items (calendar entries, contacts) may no longer be available; if not restored it is eventually closed and associated data removed. Support contact given as help@namecheap.com. No `List-Unsubscribe` / `List-Unsubscribe-Post` headers and a "This is a service notification about your subscription" footer — transactional servicing notice, so the auto-unsubscribe gate does NOT apply despite the To address containing "reed". Third notice in the same renewal thread as UID 2182 (expired card, 2026-12-11) and UID 2659 (auto-renew payment failed, 2026-12-22); no amount printed in this message. Deadline tracked in [[calendar/2026-12-25 - Renew ffilt.us Private Email before grace period ends]].
- Action required: yes (Reed must renew/pay the Private Email subscription for ffilt.us before 2026-12-25 or risk redemption-stage recovery with possible loss of calendar entries/contacts; no Rook action)
