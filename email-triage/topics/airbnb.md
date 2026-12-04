---
title: Airbnb — travel/lodging mail (bookings, receipts, marketing)
tags: [email-triage, airbnb]
---

# Airbnb — travel/lodging mail (bookings, receipts, marketing)

Airbnb mail to emileesutliff@gmail.com. Includes transactional booking confirmations/receipts (`automated@airbnb.com`) and marketing trip picks (`discover@airbnb.com`).
Marketing items: no action required, no auto-unsubscribe gating (To has no "reed"). Transactional booking/receipt items: relevant, action as noted (watch charge/cancellation dates).

## 2026-12-04 — Airbnb: "Personalized picks for your next trip" (UID 1862)

- **Date:** 2026-12-04T06:59:57Z
- **Sender:** "Airbnb" <discover@airbnb.com> (to emileesutliff@gmail.com)
- **Subject:** Personalized picks for your next trip
- **Summary:** Airbnb marketing email with personalized trip recommendations and destination picks. Marketing only — no booking, payment, deadline, or account action implied.
- **Action required:** no
- **Message-ID:** <z-WKrVaRTsW2VMTXYsp6bw@geopod-ismtpd-178>
- **UID:** 1862 (INBOX)
- **Related notes:** none
- **Auth:** Promo fast-path — no body fetch; addressed to emileesutliff@gmail.com (no "reed" in To) → no auto-unsubscribe gating. Sender `discover@airbnb.com` is a known marketing sender pattern.

## 2026-12-04 — Airbnb booking confirmed: Logan OH trip Jan 8-10 2027 (UID 1892)

- **Date:** 2026-12-04T18:54:49Z
- **Sender:** "Airbnb" <automated@airbnb.com> (to emileesutliff@gmail.com)
- **Subject:** Confirmed: Your January 8 – 10 trip, here’s your Airbnb receipt
- **Summary:** Airbnb booking confirmation/receipt for Emilee. Stay: "HOCKING HILLS FAMILY CABIN W/ THEATER & DISC GOLF!" (entire home/apt, host Sarah), 31520 Cane Rd, Logan, OH 43138, USA. Check-in Fri 2027-01-08 (after 4:00 PM), check-out Sun 2027-01-10 (by 11:00 AM), 1 adult. Confirmation code: HM3C83929K. Price: $522.50 x 2 nights = $1,045.00 + $62.70 taxes = $1,107.70 USD total. Payment schedule: paid $522.50 on 2026-12-04 (Mastercard 4317); scheduled charge $585.20 on 2026-12-24 (Mastercard 4317, automatic). Free cancellation before 4:00 PM 2026-12-09; cancel before 4:00 PM 2027-01-01 for partial refund. No action required now (charge is automatic); note future charge date and cancellation windows.
- **Action required:** no
- **UID / Message-ID:** 1892 (INBOX) / <mJ8CplPFSy-cByxAzt_-rQ@geopod-ismtpd-146>
- **Related notes:** [[2027-01-08 - Airbnb stay Logan OH (HM3C83929K)]]
- **Classification:** relevant (transactional booking confirmation/receipt; concrete trip dates + scheduled payment)
- **Auth (mail_auth_digest.py):** asp-relay-pe.jellyfish.systems; dkim=pass header.d=automated.airbnb.com header.s=s1 header.b=V2LmEqkO; dkim=pass header.d=sendgrid.info header.s=smtpapi header.b=MYQwmHVg; arc=pass ("google.com:s=arc-20260327:i=2"); dmarc=pass (policy=reject) header.from=airbnb.com; spf=pass (asp-relay-pe.jellyfish.systems: domain of "emileesutliff+caf_=ingest=ffilt.us@gmail.com" designates 74.125.224.42 as permitted sender) smtp.mailfrom="emileesutliff+caf_=ingest=ffilt.us@gmail.com". List-Unsubscribe: ABSENT; List-Unsubscribe-Post: ABSENT; Precedence: ABSENT; List-Id: ABSENT.
