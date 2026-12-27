---
title: Optum Specialty Pharmacy
tags: [email-triage, optum, specialty-pharmacy]
---

# Optum Specialty Pharmacy

Transactional order-status and prescription-fulfillment messages from Optum Specialty Pharmacy (OptumRx). Distinct from UnitedHealthcare member-benefit marketing in [[unitedhealthcare]]; do not auto-unsubscribe these order notices even when they carry subscription-management links.

## 2026-11-25 — Optum Specialty Pharmacy order received / scheduled delivery 2026-11-28 (UID 1504)

- **Date:** 2026-11-25 18:07:49Z
- **Sender:** Optum Specialty Pharmacy <OptumSpecialty@information.optum.com>
- **To:** REEDSUT@gmail.com (forwarded to reed@ffilt.us via ingest@ffilt.us)
- **Subject:** Thank you for your Optum Specialty Pharmacy order
- **UID:** 1504 (INBOX)
- **message-id:** <ef384026-957e-453a-9251-4332f0c1ce91.ba973b91-aa50-47dc-accc-10565025ac56@information.optum.com>
- **Auth:** DKIM pass (d=information.optum.com), SPF pass, ARC pass. No marketing signals / no `List-Unsubscribe`, `List-Unsubscribe-Post`, or `Precedence: bulk` header.
- **Summary:** Transactional order-received status for Reed: "We are working on your order" / "No action needed at this time." Order #950481204, status "Ordered", scheduled delivery 2026-11-28, shipping address Pickerington OH, estimated order total $0.00, payment type PENDING. Prescription number 509895737 available for online-account registration; medication name is masked in the source ("DUP****"). Optum says it will contact Reed if more information is needed or the medication will not arrive by the estimated date; a footer link manages whether future order updates show full medication names. The footer "Unsubscribe" link is transactional pharmacy-notice preference management, not marketing — no unsubscribe action. No charge is stated ($0.00 estimated; card not charged until order is ready to ship).
- **Action required:** no (informational; monitor delivery around 2026-11-28)
- **Related notes:** [[calendar/2026-11-28 - Optum Specialty Pharmacy scheduled delivery]], [[unitedhealthcare]], [[medical-appointments]]


## 2026-11-27 — Optum Specialty Pharmacy order shipped / FedEx tracking (UID 1563)

- **Date:** 2026-11-27 15:02:51Z
- **Sender:** Optum Specialty Pharmacy <OptumSpecialty@information.optum.com>
- **To:** REEDSUT@gmail.com (forwarded to reed@ffilt.us via ingest@ffilt.us)
- **Subject:** We shipped your order
- **UID:** 1563 (INBOX)
- **message-id:** <2ecdc13c-0078-4a9c-970f-b61e72d2c001.9bf1630a-7592-45f7-a17b-07b69e581095@information.optum.com>
- **Auth:** No marketing signals — no `List-Unsubscribe`, `List-Unsubscribe-Post`, `List-Id`, `Precedence: bulk`, or `Feedback-ID` header.
- **Summary:** Shipping confirmation for the same order #950481204 first reported in the 2026-11-25 order-received notice (UID 1504). "Your Optum Specialty Pharmacy order is on its way." FedEx tracking number 496532090760 (tracking may not be available for up to 2 days); scheduled delivery 2026-11-28 to Pickerington, OH. Prescription number 509895737 for online-account registration; medication name masked in the source ("DUP****"). Footer "Show medication names" opt-in and "Unsubscribe" link are transactional pharmacy-notice preference management, not marketing — no unsubscribe action, even with a Reed To-address. No charge stated.
- **Action required:** no (informational; watch for delivery 2026-11-28 — see calendar note)
- **Related notes:** [[calendar/2026-11-28 - Optum Specialty Pharmacy scheduled delivery]], [[optum-specialty-pharmacy#2026-11-25 — Optum Specialty Pharmacy order received / scheduled delivery 2026-11-28 (UID 1504)]], [[unitedhealthcare]]


## 2026-11-28 — Optum Specialty Pharmacy order delivered (UID 1615)

- **Date:** 2026-11-28 15:30:52Z
- **Sender:** Optum Specialty Pharmacy <OptumSpecialty@information.optum.com>
- **To:** REEDSUT@gmail.com (forwarded to reed@ffilt.us via ingest@ffilt.us)
- **Subject:** Delivered: Your Optum Specialty Pharmacy order
- **UID:** 1615 (INBOX)
- **message-id:** <f76b353e-02e7-46a1-92f0-7bdfb21119ca.1c06c76d-1746-4b02-9bd6-f369cfc56b88@information.optum.com>
- **Auth:** DKIM pass (d=information.optum.com), SPF pass, DMARC pass (reject), ARC pass. No marketing signals — no `List-Unsubscribe`, `List-Unsubscribe-Post`, `List-Id`, `Precedence: bulk`, or `Feedback-ID` header.
- **Summary:** Delivery confirmation — terminal status update in the same order #950481204 thread (UID 1504 order-received, UID 1563 shipped). "Your Optum® Specialty Pharmacy medication was delivered." / "Your order has arrived" / "No action needed at this time"; status still displayed as "Ordered." FedEx tracking 496532090760, shipping address Pickerington, OH; medication name masked in the source ("DUP****"). Footer "Show medication names" opt-in and tokenized "Unsubscribe" link (medorderinfo-subscription.optum.com, `RXPROCOMM_ALERT`) are transactional pharmacy-notice preference management, not marketing — no unsubscribe action, even with a Reed To-address. No charge stated.
- **Action required:** no (order delivered; calendar reminder [[calendar/2026-11-28 - Optum Specialty Pharmacy scheduled delivery]] marked done)
- **Related notes:** [[calendar/2026-11-28 - Optum Specialty Pharmacy scheduled delivery]], [[optum-specialty-pharmacy#2026-11-27 — Optum Specialty Pharmacy order shipped / FedEx tracking (UID 1563)]], [[unitedhealthcare]]

## 2026-12-16 — Optum Specialty Pharmacy refill reminder / Express Checkout invite (UID 2438)

- **Date:** 2026-12-16 07:06:18Z
- **Sender:** Optum Specialty Pharmacy <OptumSpecialty@information.optum.com>
- **To:** REEDSUT@GMAIL.COM (forwarded to reed@ffilt.us)
- **Subject:** Refill your specialty prescriptions today
- **UID:** 2438 (INBOX)
- **message-id:** <53605b4d-86d0-4ce8-a9b0-cc2b0cfdb8c0.34dd1e5b-ed4f-4a60-8d2e-adc61311f52f@information.optum.com>
- **Auth:** DKIM pass (d=information.optum.com), SPF pass. `x-message-type: transactional`. No `List-Unsubscribe`, `List-Unsubscribe-Post`, `List-Id`, `Precedence: bulk`, or `Feedback-ID` header.
- **Summary:** Refill reminder (Express Checkout invite), not an order-status notice: "Ordering your Optum® Specialty Pharmacy refills is easier than ever" via Reed's personal Express Checkout page. Prescription number 509895737 for online-account registration; medication available for refill masked in the source ("DUP****", footnote 2: may not include all medication due to be refilled). Same Rx as the order #950481204 thread (UID 1504 order-received → UID 1563 shipped → UID 1615 delivered, Nov 2026). Footer "Show medication names" opt-in and tokenized "Unsubscribe" link (medorderinfo-subscription.optum.com, `RXPROCOMM_ALERT`) are transactional pharmacy-notice preference management, not marketing — no unsubscribe action, even with a Reed To-address. No order number, charge, or delivery date stated in this email.
- **Action required:** yes (if a refill is due, place it via Express Checkout at specialty.optumrx.com; no deadline stated in the email)
- **Related notes:** [[calendar/2026-11-28 - Optum Specialty Pharmacy scheduled delivery]], [[optum-specialty-pharmacy#2026-11-28 — Optum Specialty Pharmacy order delivered (UID 1615)]], [[unitedhealthcare]]

## 2026-12-18 — Optum Specialty Pharmacy refill reminder (UID 2523)

- **Date:** 2026-12-18 08:12:41Z
- **Sender:** Optum Specialty Pharmacy <OptumSpecialty@information.optum.com>
- **To:** REEDSUT@GMAIL.COM (forwarded to reed@ffilt.us)
- **Subject:** Reminder to refill your specialty prescriptions
- **UID:** 2523 (INBOX)
- **message-id:** <0b7e7596-e620-4eb1-8fba-d8324e1ccf07.1d1a82e4-f193-4868-bedd-92b57a3d4073@information.optum.com>
- **Auth:** DKIM pass (d=information.optum.com), SPF pass, DMARC pass, ARC pass (per envelope). `x-message-type: transactional`. No `List-Unsubscribe`, `List-Unsubscribe-Post`, `List-Id`, `Precedence: bulk`, or `Feedback-ID` header.
- **Summary:** Refill reminder (Express Checkout): "Ordering your Optum Specialty Pharmacy refills is easier than ever" via Reed's personal Express Checkout page (specialty.optumrx.com). Prescription number 509895737 for online-account registration; medication available for refill masked in source ("DUP****", may not include all medication due to be refilled). Same Rx as prior order #950481204 / refill-reminder thread (UID 1504/1563/1615/2438). Footer "Show medication names" opt-in and tokenized "Unsubscribe" link (medorderinfo-subscription.optum.com, `RXPROCOMM_ALERT`) are transactional pharmacy-notice preference management, not marketing — no unsubscribe action, even with a Reed To-address. No order number, charge, or delivery date stated.
- **Action required:** yes (if a refill is due, place it via Optum Specialty Pharmacy Express Checkout; no deadline stated in email)
- **Related notes:** [[optum-specialty-pharmacy#2026-12-16 — Optum Specialty Pharmacy refill reminder / Express Checkout invite (UID 2438)]], [[unitedhealthcare]], [[calendar/2026-11-28 - Optum Specialty Pharmacy scheduled delivery]]

## 2026-12-22 — Optum Specialty Pharmacy refill reminder (UID 2657)

- **Date:** 2026-12-22 08:11:40Z
- **Sender:** Optum Specialty Pharmacy <OptumSpecialty@information.optum.com>
- **To:** REEDSUT@GMAIL.COM (forwarded to reed@ffilt.us)
- **Subject:** Don't forget to refill your specialty prescriptions today
- **UID:** 2657 (INBOX)
- **message-id:** <7e6ed091-79f3-4f80-a807-89e71f762a09.99626afa-3839-45b5-9ef7-f6a2d10275ed@information.optum.com>
- **Auth:** DKIM pass (d=information.optum.com), SPF pass. `x-message-type: transactional`. No `List-Unsubscribe`, `List-Unsubscribe-Post`, `List-Id`, `Precedence: bulk`, or `Feedback-ID` header.
- **Summary:** Refill reminder (Express Checkout), third in the reminder series after UID 2438 and UID 2523: "Our records show you have not refilled one or more of your Optum® Specialty Pharmacy prescriptions"; refill via Reed's personal Express Checkout page (specialty.optumrx.com/click-to-fill). Prescription number 509895737 for online-account registration; medication available for refill masked in the source ("DUP****", footnote 2: may not include all prescription medication due to be refilled). Same Rx as the order #950481204 thread (UID 1504 order-received → 1563 shipped → 1615 delivered). Footer "Show medication names" opt-in and tokenized "Unsubscribe" link (medorderinfo-subscription.optum.com, `RXPROCOMM_ALERT`) are transactional pharmacy-notice preference management, not marketing — no unsubscribe action, even with a Reed To-address. No order number, charge, or delivery date stated.
- **Action required:** yes (if a refill is due, place it via Optum Specialty Pharmacy Express Checkout; no deadline stated in the email)
- **Related notes:** [[optum-specialty-pharmacy#2026-12-18 — Optum Specialty Pharmacy refill reminder (UID 2523)]], [[optum-specialty-pharmacy#2026-12-16 — Optum Specialty Pharmacy refill reminder / Express Checkout invite (UID 2438)]], [[unitedhealthcare]], [[calendar/2026-11-28 - Optum Specialty Pharmacy scheduled delivery]]

## 2026-12-23 — Optum Specialty Pharmacy refill reminder (UID 2702)

- **Date:** 2026-12-23 09:11:07Z
- **Sender:** Optum Specialty Pharmacy <OptumSpecialty@information.optum.com>
- **To:** REEDSUT@GMAIL.COM (forwarded to reed@ffilt.us via ingest)
- **Subject:** Don't forget to refill your specialty prescriptions today
- **UID:** 2702 (INBOX)
- **message-id:** <2e5682af-3442-4b6b-a667-dba57f541507.81fdfefa-eed3-4bf7-a95d-69c9979d3547@information.optum.com>
- **Auth:** DKIM pass (d=information.optum.com s=optum), SPF pass, DMARC pass (policy=reject), ARC pass (per envelope). `x-message-type: transactional`. No `List-Unsubscribe`, `List-Unsubscribe-Post`, `List-Id`, `Precedence: bulk`, or `Feedback-ID` header.
- **Summary:** Refill reminder (Express Checkout), fourth in the reminder series after UID 2438 → 2523 → 2657: "Our records show you have not refilled one or more of your Optum® Specialty Pharmacy prescriptions"; refill via Reed's personal Express Checkout page (specialty.optumrx.com/click-to-fill). Prescription number 509895737 for online-account registration; medication available for refill masked in the source ("DUP****", footnote 2: may not include all prescription medication due to be refilled). Same Rx as the order #950481204 thread (UID 1504 order-received → 1563 shipped → 1615 delivered). Footer "Show medication names" opt-in and tokenized "Unsubscribe" link (medorderinfo-subscription.optum.com, `RXPROCOMM_ALERT`) are transactional pharmacy-notice preference management, not marketing — no unsubscribe action, even with a Reed To-address. No order number, charge, or delivery date stated.
- **Action required:** yes (if a refill is due, place it via Optum Specialty Pharmacy Express Checkout; no deadline stated in the email)
- **Related notes:** [[optum-specialty-pharmacy#2026-12-22 — Optum Specialty Pharmacy refill reminder (UID 2657)]], [[optum-specialty-pharmacy#2026-12-18 — Optum Specialty Pharmacy refill reminder (UID 2523)]], [[unitedhealthcare]], [[calendar/2026-11-28 - Optum Specialty Pharmacy scheduled delivery]]

## 2026-12-24 — Optum Specialty Pharmacy refill reminder (UID 2764)

- **Date:** 2026-12-24 10:11:45Z
- **Sender:** Optum Specialty Pharmacy <OptumSpecialty@information.optum.com>
- **To:** REEDSUT@GMAIL.COM (forwarded to reed@ffilt.us via ingest)
- **Subject:** Don't forget to refill your specialty prescriptions today
- **UID:** 2764 (INBOX)
- **message-id:** <c72a3516-334b-4e2a-99d4-1126addc9aa9.156d5738-d9eb-4c8c-8764-a89804f84711@information.optum.com>
- **Auth:** DKIM pass (d=information.optum.com s=optum), SPF pass, DMARC pass (policy=reject), ARC pass (per envelope). `x-message-type: transactional`. No `List-Unsubscribe`, `List-Unsubscribe-Post`, `List-Id`, `Precedence: bulk`, or `Feedback-ID` header.
- **Summary:** Refill reminder (Express Checkout), fifth in the reminder series after UID 2438 → 2523 → 2657 → 2702: "Our records show you have not refilled one or more of your Optum® Specialty Pharmacy prescriptions"; refill via Reed's personal Express Checkout page (specialty.optumrx.com/click-to-fill). Prescription number 509895737 for online-account registration; medication available for refill masked in the source ("DUP****", footnote 2: may not include all prescription medication due to be refilled). Same Rx as the order #950481204 thread (UID 1504 order-received → 1563 shipped → 1615 delivered). Footer "Show medication names" opt-in and tokenized "Unsubscribe" link (medorderinfo-subscription.optum.com, `RXPROCOMM_ALERT`) are transactional pharmacy-notice preference management, not marketing — no unsubscribe action, even with a Reed To-address. No order number, charge, or delivery date stated.
- **Action required:** yes (if a refill is due, place it via Optum Specialty Pharmacy Express Checkout; no deadline stated in the email)
- **Related notes:** [[optum-specialty-pharmacy#2026-12-23 — Optum Specialty Pharmacy refill reminder (UID 2702)]], [[optum-specialty-pharmacy#2026-12-22 — Optum Specialty Pharmacy refill reminder (UID 2657)]], [[unitedhealthcare]], [[calendar/2026-11-28 - Optum Specialty Pharmacy scheduled delivery]]
