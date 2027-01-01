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
## 2026-12-04 — Airbnb host message: Hocking Hills Family Cabin reservation (Jan 8-10 2027) (UID 1893)

- **Date:** 2026-12-04T18:56:08Z
- **Sender:** "Airbnb" <express@airbnb.com> (to emileesutliff@gmail.com)
- **Subject:** RE: Reservation for Hocking Hills Family Cabin w/ Theater & Disc Golf!, Jan 8 – 10
- **Summary:** Airbnb reservation thread message from host Sarah for "Hocking Hills Family Cabin w/ Theater & Disc Golf!" (home/apt, hosted by Sarah; Airbnb room 711665083180847426). Host thanks Emilee for booking and says detailed info/check-in instructions will be sent three days before arrival; notes firewood not provided. Reservation details: check-in Friday 2027-01-08 4:00 PM, checkout Sunday 2027-01-10 11:00 AM, 1 adult guest. Includes links to Hocking Hills food/entertainment guide, Google Maps pins, home inventory sheet, and Airbnb thread reply link. Automated host message but invites questions.
- **Action required:** no (informational host welcome/check-in notice; no payment or response required now)
- **Message-ID:** <J0bhtpBkQXWxFCVY886BPg@geopod-ismtpd-82>
- **UID:** 1893 (INBOX)
- **Related notes:** [[calendar/2027-01-08 - Airbnb check-in Hocking Hills Family Cabin]]
- **Auth:** asp-relay-pe.jellyfish.systems; dkim=pass header.d=express.airbnb.com header.s=s1 header.b=PxMtZ7KX; dkim=pass header.d=sendgrid.info header.s=smtpapi header.b=ISlf2GDI; dmarc=pass (policy=reject) header.from=airbnb.com; arc=pass ("google.com:s=arc-20260327:i=2"); spf=pass (domain of "emileesutliff+caf_=ingest=ffilt.us@gmail.com" designates 209.85.128.171 as permitted sender). No List-Unsubscribe/Precedence/List-Id/Feedback-ID. To emileesutliff@gmail.com (no "reed") => no auto-unsubscribe.

## 2026-12-21 — Airbnb payment reminder: $585.20 charge on Dec 24 (Logan OH stay) (UID 2642)

- **Date:** 2026-12-21T22:26:23Z
- **Sender:** "Airbnb" <automated@airbnb.com> (to emileesutliff@gmail.com)
- **Subject:** Reminder: $585.20 will be charged on December 24
- **Summary:** Airbnb payment reminder for the previously booked Logan, OH stay "Hocking Hills Family Cabin w/ Theater & Disc Golf!" (host Sarah, room 711665083180847426). Second installment of $585.20 scheduled to auto-charge to Mastercard 4317 on 2026-12-24 (first $522.50 paid 2026-12-04; total $1,107.70). Airbnb asks the card be up to date; early payment possible before Dec 24. No new amount, date change, or problem stated.
- **Action required:** no (automatic charge; only act if card 4317 details change)
- **Message-ID:** <YA6pxeEqRQikeV19-sUMSg@geopod-ismtpd-126>
- **UID:** 2642 (INBOX)
- **Related notes:** [[calendar/2026-12-24 - Airbnb scheduled charge $585.20 (Logan OH stay HM3C83929K)]], [[calendar/2027-01-08 - Airbnb stay Logan OH (HM3C83929K)]]
- **Classification:** relevant (transactional billing reminder; matches booking UID 1892 payment schedule)
- **Auth:** asp-relay-pe.jellyfish.systems; dkim=pass header.d=automated.airbnb.com header.s=s1; dkim=pass header.d=sendgrid.info header.s=smtpapi; arc=pass ("google.com:s=arc-20260327:i=2"); dmarc=pass (policy=reject) header.from=airbnb.com; spf=pass. List-Unsubscribe: ABSENT; Precedence: ABSENT; List-Id: ABSENT. To emileesutliff@gmail.com (no "reed") => no auto-unsubscribe gating (and transactional anyway).

## 2026-12-24 — Action needed: Pay for your Logan trip (payment failed, HM3C83929K) (UID 2791)

- **Date:** 2026-12-24T21:43:16Z
- **Sender:** "Airbnb" <automated@airbnb.com> (to emileesutliff@gmail.com)
- **Subject:** Action needed: Pay for your Logan trip
- **Summary:** Airbnb payment-failure notice for Emilee's existing Logan, OH stay "HOCKING HILLS FAMILY CABIN W/ THEATER & DISC GOLF!" (host Sarah, reservation HM3C83929K, Jan 8-10 2027; same booking as UID 1892/2642). Charge of $585.20 USD to Mastercard 4317 did not go through on Thu, 2026-12-24. Airbnb says to update payment details before 2026-12-31 to keep the trip on track; after that they will need to cancel the reservation. Help/contact code: HM3C83929K.
- **Action required:** yes (Emilee — update Airbnb payment method for HM3C83929K before 2026-12-31 or reservation may be canceled; no Rook action)
- **UID / Message-ID:** 2791 (INBOX) / <sQyezpA-Ru-4sB4r4Huprw@geopod-ismtpd-103>
- **Related notes:** [[calendar/2026-12-24 - Airbnb scheduled charge $585.20 (Logan OH stay HM3C83929K)]], [[calendar/2027-01-08 - Airbnb stay Logan OH (HM3C83929K)]]
- **Classification:** relevant (transactional billing/payment failure; deadline 2026-12-31 to avoid cancellation)
- **Auth:** asp-relay-pe.jellyfish.systems; dkim=pass header.d=automated.airbnb.com header.s=s1 header.b=Y1O+lOdV; dkim=pass header.d=sendgrid.info header.s=smtpapi header.b=yjcsgRFZ; arc=pass ("google.com:s=arc-20260327:i=2"); dmarc=pass (policy=reject) header.from=airbnb.com; spf=pass (asp-relay-pe.jellyfish.systems: domain of "emileesutliff+caf_=ingest=ffilt.us@gmail.com" designates 74.125.224.54 as permitted sender) smtp.mailfrom="emileesutliff+caf_=ingest=ffilt.us@gmail.com". List-Unsubscribe: ABSENT; List-Unsubscribe-Post: ABSENT; Precedence: ABSENT; List-Id: ABSENT. To emileesutliff@gmail.com (no "reed") => no auto-unsubscribe gating (transactional).

## 2026-12-24 — Action needed: Pay for your Logan trip (payment failed Google Pay, HM3C83929K) (UID 2800)

- **Date:** 2026-12-24T23:09:32Z
- **Sender:** "Airbnb" <automated@airbnb.com> (to emileesutliff@gmail.com)
- **Subject:** Action needed: Pay for your Logan trip
- **Summary:** Airbnb payment-failure notice for Emilee's existing Logan, OH stay "HOCKING HILLS FAMILY CABIN W/ THEATER & DISC GOLF!" (entire home/apt hosted by Sarah, room 711665083180847426, reservation HM3C83929K, Jan 8-10 2027; same booking as UID 1892/2642). $585.20 USD did not go through on Thu, 2026-12-24 — this notice states the attempt was to Google Pay (distinct from UID 2791 at 21:43:16Z, which stated Mastercard 4317). Airbnb says "UPDATE YOUR PAYMENT DETAILS OR YOUR TRIP WILL BE CANCELED" and to update before Dec 31, 2026 to keep the trip on track; after that they will need to cancel the reservation. Reservation code HM3C83929K.
- **Action required:** yes (Emilee — update Airbnb payment details for HM3C83929K before 2026-12-31 or reservation may be canceled; no Rook action)
- **UID / Message-ID:** 2800 (INBOX) / <5kTU0d1JSIuRGE_Vyup6OA@geopod-ismtpd-116>
- **Related notes:** [[calendar/2026-12-24 - Airbnb scheduled charge $585.20 (Logan OH stay HM3C83929K)]], [[calendar/2027-01-08 - Airbnb stay Logan OH (HM3C83929K)]], [[calendar/2026-12-31 - Airbnb payment update deadline Logan OH (HM3C83929K)]]
- **Classification:** relevant (transactional billing/payment failure; deadline 2026-12-31 to avoid cancellation)
- **Auth:** asp-relay-pe.jellyfish.systems; dkim=pass header.d=automated.airbnb.com header.s=s1 header.b=J9l0c+sv; dkim=pass header.d=sendgrid.info header.s=smtpapi header.b=JYaWjBjG; dmarc=pass (policy=reject) header.from=airbnb.com; arc=pass ("google.com:s=arc-20260327:i=2"); spf=pass (asp-relay-pe.jellyfish.systems: domain of "emileesutliff+caf_=ingest=ffilt.us@gmail.com" designates 74.125.224.51 as permitted sender) smtp.mailfrom="emileesutliff+caf_=ingest=ffilt.us@gmail.com". List-Unsubscribe: ABSENT; List-Unsubscribe-Post: ABSENT; Precedence: ABSENT; List-Id: ABSENT; Feedback-ID: ABSENT. To emileesutliff@gmail.com (no "reed") => no auto-unsubscribe gating (transactional anyway).

## 2026-12-26 — Action needed: Pay for your Logan trip (payment failed Google Pay, HM3C83929K) (UID 2823)

- **Date:** 2026-12-26T01:09:30Z
- **Sender:** "Airbnb" <automated@airbnb.com> (to emileesutliff@gmail.com)
- **Subject:** Action needed: Pay for your Logan trip
- **Summary:** Airbnb payment-failure notice for Emilee's existing Logan, OH stay "HOCKING HILLS FAMILY CABIN W/ THEATER & DISC GOLF!" (entire home/apt hosted by Sarah, room 711665083180847426, reservation HM3C83929K, Jan 8-10 2027; same booking as UID 1892/2642). $585.20 USD did not go through to Google Pay (attempt shown as Fri, 2026-12-25). Airbnb says "UPDATE YOUR PAYMENT DETAILS OR YOUR TRIP WILL BE CANCELED" and to update before Dec 31, 2026 to keep the trip on track; after that they will need to cancel the reservation. Distinct notice from UID 2791 (2026-12-24, stated Mastercard 4317, failed 2026-12-24) and UID 2800 (2026-12-24, stated Google Pay, failed 2026-12-24) — same reservation/amount/deadline but different UID/Message-ID and different attempt-date wording; not merged.
- **Action required:** yes (Emilee — update Airbnb payment details for HM3C83929K before 2026-12-31 or reservation may be canceled; no Rook action)
- **UID / Message-ID:** 2823 (INBOX) / <L8kvDdUXRdCLEZTCb-gEUA@geopod-ismtpd-15>
- **Related notes:** [[calendar/2026-12-24 - Airbnb scheduled charge $585.20 (Logan OH stay HM3C83929K)]], [[calendar/2027-01-08 - Airbnb stay Logan OH (HM3C83929K)]], [[calendar/2026-12-31 - Airbnb payment update deadline Logan OH (HM3C83929K)]]
- **Classification:** relevant (transactional billing/payment failure; deadline 2026-12-31 to avoid cancellation)
- **Auth:** asp-relay-pe.jellyfish.systems; dkim=pass header.d=automated.airbnb.com header.s=s1 header.b=sEQpQ2x7; dkim=pass header.d=sendgrid.info header.s=smtpapi header.b=nfa5Ib+B; dmarc=pass (policy=reject) header.from=airbnb.com; arc=pass ("google.com:s=arc-20260327:i=2"); spf=pass (asp-relay-pe.jellyfish.systems: domain of "emileesutliff+caf_=ingest=ffilt.us@gmail.com" designates 74.125.224.45 as permitted sender) smtp.mailfrom="emileesutliff+caf_=ingest=ffilt.us@gmail.com". List-Unsubscribe: ABSENT; List-Unsubscribe-Post: ABSENT; Precedence: ABSENT; List-Id: ABSENT. To emileesutliff@gmail.com (no "reed") => no auto-unsubscribe gating (transactional).

## 2026-12-26 — Action needed: Pay for your Logan trip (payment failed Google Pay, HM3C83929K) (UID 2855)

- **Date:** 2026-12-26T21:45:38Z
- **Sender:** "Airbnb" <automated@airbnb.com> (to emileesutliff@gmail.com)
- **Subject:** Action needed: Pay for your Logan trip
- **Summary:** Airbnb payment-failure notice for Emilee's existing Logan, OH stay "HOCKING HILLS FAMILY CABIN W/ THEATER & DISC GOLF!" (entire home/apt hosted by Sarah, room 711665083180847426, reservation HM3C83929K, Jan 8-10 2027; same booking as UID 1892/2642). $585.20 USD did not go through to Google Pay (unable to process payment on Sat, December 26, 2026). Airbnb says "UPDATE YOUR PAYMENT DETAILS OR YOUR TRIP WILL BE CANCELED" and to update before Dec 31, 2026 to keep the trip on track; after that they will need to cancel the reservation. Distinct notice from UID 2791 (2026-12-24, stated Mastercard 4317), UID 2800 (2026-12-24, stated Google Pay), and UID 2823 (2026-12-26, stated Google Pay, attempt shown Fri 2026-12-25) — same reservation/amount/deadline but different UID/Message-ID and different attempt-date wording; not merged.
- **Action required:** yes (Emilee — update Airbnb payment details for HM3C83929K before 2026-12-31 or reservation may be canceled; no Rook action)
- **UID / Message-ID:** 2855 (INBOX) / <-xt_r6KeSXincIJRDvmiow@geopod-ismtpd-51>
- **Related notes:** [[calendar/2026-12-24 - Airbnb scheduled charge $585.20 (Logan OH stay HM3C83929K)]], [[calendar/2027-01-08 - Airbnb stay Logan OH (HM3C83929K)]], [[calendar/2026-12-31 - Airbnb payment update deadline Logan OH (HM3C83929K)]]
- **Classification:** relevant (transactional billing/payment failure; deadline 2026-12-31 to avoid cancellation)
- **Auth:** asp-relay-pe.jellyfish.systems; dkim=pass header.d=automated.airbnb.com header.s=s1 header.b=WqJlahx5; dkim=pass header.d=sendgrid.info header.s=smtpapi header.b=Rf0ycpfu; arc=pass ("google.com:s=arc-20260327:i=2"); dmarc=pass (policy=reject) header.from=airbnb.com; spf=pass (asp-relay-pe.jellyfish.systems: domain of "emileesutliff+caf_=ingest=ffilt.us@gmail.com" designates 74.125.224.46 as permitted sender) smtp.mailfrom="emileesutliff+caf_=ingest=ffilt.us@gmail.com". List-Unsubscribe: ABSENT; List-Unsubscribe-Post: ABSENT; Precedence: ABSENT; List-Id: ABSENT; Feedback-ID: ABSENT. To emileesutliff@gmail.com (no "reed") => no auto-unsubscribe gating (transactional).
## 2026-12-27 — Airbnb confirmation code (UID 2873)

- **Date:** 2026-12-27T18:57:33Z
- **Sender:** "Airbnb" <automated@airbnb.com> (to emileesutliff@gmail.com)
- **Subject:** Your confirmation code is [redacted]
- **Summary:** Airbnb account confirmation/verification code email to Emilee. Body states "Here's your Airbnb code" and instructs never to share the code (Airbnb employees will never ask for it). A 6-digit confirmation code is present in subject and body; code not recorded here (no prior Airbnb OTP precedent in ledger). No booking, payment, or travel-change content.
- **Action required:** yes (time-sensitive if Emilee requested this code; if not Emilee-requested, review Airbnb account security) — no Rook action
- **UID / Message-ID:** 2873 (INBOX) / <wQ0f-VUBSrKJ_g64Xr-EoA@geopod-ismtpd-44>
- **Related notes:** [[airbnb]]
- **Classification:** relevant (transactional account security / verification code)
- **Auth:** asp-relay-pe.jellyfish.systems; dkim=pass header.d=automated.airbnb.com header.s=s1 header.b=WLOV6o3T; dkim=pass header.d=sendgrid.info header.s=smtpapi header.b=Q4b9cD35; arc=pass ("google.com:s=arc-20260327:i=2"); dmarc=pass (policy=reject) header.from=airbnb.com; spf=pass (asp-relay-pe.jellyfish.systems: domain of "emileesutliff+caf_=ingest=ffilt.us@gmail.com" designates 74.125.224.54 as permitted sender) smtp.mailfrom="emileesutliff+caf_=ingest=ffilt.us@gmail.com". List-Unsubscribe: ABSENT; List-Unsubscribe-Post: ABSENT; Precedence: ABSENT; List-Id: ABSENT; Feedback-ID: ABSENT. To emileesutliff@gmail.com (no "reed") => no auto-unsubscribe gating (transactional).

## 2026-12-27 — Airbnb receipt: $585.20 paid for Logan OH stay (HM3C83929K) (UID 2876)

- **Date:** 2026-12-27T19:05:09Z
- **Sender:** "Airbnb" <automated@airbnb.com> (to emileesutliff@gmail.com)
- **Subject:** Your receipt from Airbnb
- **Summary:** Airbnb receipt (RC3SWREAAP, 2026-12-27) for Emilee's existing Logan, OH stay "HOCKING HILLS FAMILY CABIN W/ THEATER & DISC GOLF!" (entire home/apt, 5 beds, 1 guest, host/listing room 711665083180847426), Jan 8-10 2027 (Fri-Sun, 2 nights), confirmation HM3C83929K. Price: $522.50 x 2 nights = $1,045.00 + $62.70 lodging tax = $1,107.70 USD total. Payment shown: Mastercard •••• 2838 charged $585.20 on 2026-12-27 2:05:02 PM EST; amount paid (USD) $585.20. Cancellation policy shown: cancel before 4:00 PM on January 1 for a partial refund; after that non-refundable. Same reservation as UID 1892/2642/2791/2800/2823/2855; this receipt indicates the previously failed $585.20 installment was paid (card shown as MC 2838, distinct from earlier notices naming MC 4317/Google Pay).
- **Action required:** no (receipt/informational; confirms $585.20 payment recorded. Emilee may still want to confirm reservation status in Airbnb given prior failure notices.)
- **UID / Message-ID:** 2876 (INBOX) / <rn7lBYxYSA6Kn82lsDXvZg@geopod-ismtpd-49>
- **Related notes:** [[calendar/2026-12-24 - Airbnb scheduled charge $585.20 (Logan OH stay HM3C83929K)]], [[calendar/2026-12-31 - Airbnb payment update deadline Logan OH (HM3C83929K)]], [[calendar/2027-01-08 - Airbnb stay Logan OH (HM3C83929K)]]
- **Classification:** relevant (transactional receipt/payment confirmation for existing booked stay)
- **Auth:** asp-relay-pe.jellyfish.systems; dkim=pass header.d=automated.airbnb.com header.s=s1 header.b=Perc7STx; dkim=pass header.d=sendgrid.info header.s=smtpapi header.b=vSc2rnE9; dmarc=pass (policy=reject) header.from=airbnb.com; arc=pass ("google.com:s=arc-20260327:i=2"); spf=pass (asp-relay-pe.jellyfish.systems: domain of "emileesutliff+caf_=ingest=ffilt.us@gmail.com" designates 74.125.224.49 as permitted sender) smtp.mailfrom="emileesutliff+caf_=ingest=ffilt.us@gmail.com". List-Unsubscribe: ABSENT; List-Unsubscribe-Post: ABSENT; Precedence: ABSENT; List-Id: ABSENT; Feedback-ID: ABSENT. To emileesutliff@gmail.com (no "reed") => no auto-unsubscribe gating (transactional).

## 2026-12-28 — Airbnb car rental promo: up to 20% off + $150 credit (UID 2900)

- **Date:** 2026-12-28T14:55:11Z
- **Sender:** "Airbnb" <discover@airbnb.com> (to emileesutliff@gmail.com)
- **Subject:** Find car rentals on Airbnb and save up to 20%
- **Summary:** Airbnb marketing promo for car rentals via preferred partners (Avis, Enterprise, Hertz): up to 20% off a car rental, plus $150 USD Airbnb credit on a first rental (min booking $200 USD excluding taxes/fees/add-ons after discounts). Terms stated in body: book by January 10, 2027; rental must be completed by January 10, 2027; booking via link from Airbnb with limited booking info shared with CarTrawler (CarTrawler responsible for rental/payment); Airbnb Credit expires after two years. No booking, payment, or account action implied.
- **Action required:** no
- **Message-ID:** <d65c410gSfmeqyP95DVUXg@geopod-ismtpd-54>
- **UID:** 2900 (INBOX)
- **Related notes:** none
- **Classification:** promo/marketing (discover@airbnb.com marketing family; established series topic entry + index sub-line per send)
- **Auth:** asp-relay-pe.jellyfish.systems; dkim=pass header.d=discover.airbnb.com header.s=s1 header.b=bDgd5fQY; dkim=pass header.d=sendgrid.info header.s=smtpapi header.b=U+YklNu9; dmarc=pass (policy=reject) header.from=airbnb.com; arc=pass ("google.com:s=arc-20260327:i=2"); spf=pass (asp-relay-pe.jellyfish.systems: domain of "emileesutliff+caf_=ingest=ffilt.us@gmail.com" designates 74.125.224.48 as permitted sender) smtp.mailfrom="emileesutliff+caf_=ingest=ffilt.us@gmail.com". List-Unsubscribe: PRESENT (269 chars, HTTPS callbacks.airbnb.com One-Click); List-Unsubscribe-Post: List-Unsubscribe=One-Click; Precedence: ABSENT; List-Id: ABSENT; Feedback-ID: ABSENT. To emileesutliff@gmail.com (no "reed") => no auto-unsubscribe gating; no unsubscribe POST/GET performed and no unsubscribes.md row (non-Reed gate).


## 2026-12-31 — Airbnb reservation reminder: Logan OH stay Jan 8-10 2027 (HM3C83929K) (UID 3010)

- **Date:** 2026-12-31T21:22:31Z
- **Sender:** "Airbnb" <automated@airbnb.com> (to emileesutliff@gmail.com)
- **Subject:** Reservation reminder - January 8, 2027
- **Summary:** Standard Airbnb "PACK YOUR BAGS!" reservation reminder (X-Template: BOOKING_RESERVATION_REMINDER_TO_GUEST, X-User-ID 325579391 — same Airbnb account as prior Logan stay mail) sent 8 days before check-in for the existing Logan, OH stay: "HOCKING HILLS FAMILY CABIN W/ THEATER & DISC GOLF!" (room 711665083180847426, entire home/apt hosted by Sarah), check-in Fri 2027-01-08 after 4:00 PM, check-out Sun 2027-01-10 by 11:00 AM, address 31520 Cane Rd, Logan, OH 43138, 1 adult, self check-in with smart lock. House rules (up to 12 overnight guests, no pets, no smoking), safety notes (exterior security cameras, CO/smoke alarms), damage-responsibility notice. No payment or new booking content; arrival reminder only. Reservation remains active as of this notice — closes the December failed-installment chain (UIDs 2791/2800/2823/2855, resolved by receipt UID 2876) with no cancellation language. Same stay as UID 1892/1893/2642/2876.
- **Action required:** no (informational pre-arrival reminder; existing calendar notes cover the stay)
- **UID / Message-ID:** 3010 (INBOX) / <GUkFjeIiQuahaV_x6LJgAQ@geopod-ismtpd-45>
- **Related notes:** [[calendar/2027-01-08 - Airbnb stay Logan OH (HM3C83929K)]], [[calendar/2027-01-08 - Airbnb check-in Hocking Hills Family Cabin]], [[airbnb#2026-12-27 — Airbnb receipt: $585.20 paid for Logan OH stay (HM3C83929K) (UID 2876)]]
- **Classification:** relevant (transactional booking/reservation reminder, automated@airbnb.com booking family)
- **Auth:** asp-relay-pe.jellyfish.systems; dkim=pass header.d=automated.airbnb.com header.s=s1 header.b=avAuaVQH; dkim=pass header.d=sendgrid.info header.s=smtpapi header.b=ixkUiTVf; dmarc=pass (policy=reject) header.from=airbnb.com; arc=pass ("google.com:s=arc-20260327:i=2"); spf=pass (asp-relay-pe.jellyfish.systems: domain of "emileesutliff+caf_=ingest=ffilt.us@gmail.com" designates 74.125.224.53 as permitted sender) smtp.mailfrom="emileesutliff+caf_=ingest=ffilt.us@gmail.com". List-Unsubscribe: ABSENT; List-Unsubscribe-Post: ABSENT; Precedence: ABSENT; List-Id: ABSENT; Feedback-ID: ABSENT. To emileesutliff@gmail.com (no "reed") => no auto-unsubscribe gating (transactional either way).
