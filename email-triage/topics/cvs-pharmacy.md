---
title: CVS Pharmacy
tags: [email-triage, cvs-pharmacy]
---

# CVS Pharmacy

## 2026-11-08 — Prescription order confirmation (CVS Pharmacy)

- **Date:** 2026-11-08
- **Sender:** CVSPharmacy@alerts.cvs.com
- **Subject:** Your CVS Order Confirmation
- **Summary:** Transactional order confirmation for a prescription order placed 11/08/2026 for Emilee (Rx#***8392). Pickup at CVS Pharmacy Store #6185, 1100 Hill Rd N, Pickerington, OH 43147. Payment due at checkout; CVS will call/text when the order is ready. Arrived via the Emilee mailbox forward (To: jackson.emileemae@gmail.com). Not marketing (X-Delivery: Transactional); no unsubscribe action.
- **Action required:** no (informational receipt; separate ready-for-pickup notice is the actionable one)

## 2026-11-10 — Prescription order confirmation (CVS Pharmacy)

- **Date:** 2026-11-10 (Tue 12:23:45 -0600 / 18:23:45Z)
- **Sender:** "CVS Pharmacy" <CVSPharmacy@alerts.cvs.com>
- **To:** jackson.emileemae@gmail.com (Emilee's mailbox, forwarded emileesutliff@gmail.com -> ingest@ffilt.us -> reed@ffilt.us)
- **Subject:** Your CVS Order Confirmation
- **UID:** 656 (INBOX)
- **message-id:** <b1f5e8b6-2008-4987-b60a-52d8db8eb52c@dfw1s10mta1805.xt.local> (tail b1f5e8b6)
- **Auth:** SPF pass, DKIM pass (d=alerts.cvs.com s=10dkim1; second sig d=s10.y.mc.salesforce.com), DMARC pass p=REJECT. `X-Delivery: Transactional`, Feedback-ID 100030864:2650905.
- **Summary:** Transactional order confirmation for a prescription order placed 11/10/2026 for Emilee (Rx#***8392). "Hello EMILEE — We've received your order and will begin processing it shortly." Pickup at CVS Pharmacy Store #6185, 1100 Hill Rd N, Pickerington, OH 43147. Payment method: payment due at checkout. CVS will call or text when the order is ready for pickup. Same template as the 2026-11-08 confirmation (that copy is UID 560, cited in its commit but with no UID field in the entry body); this is a later re-order of the same Rx, not a duplicate — different date and message-id. No `List-Unsubscribe` header (only `List-Help` subscription_center link); no unsubscribe action taken (backfill).
- **Action required:** no (informational receipt; the separate ready-for-pickup notice is the actionable one)

## 2026-12-07 — Caregiver access accepted: manage Reed's CVS prescriptions (UID 1999)

- **Date:** 2026-12-07 (Mon 12:02:38 -0600 / 18:02:38Z)
- **Sender:** "CVS Pharmacy" <info@alerts.cvs.com>
- **To:** jackson.emileemae@gmail.com (Emilee's mailbox, forwarded emileesutliff@gmail.com -> ingest@ffilt.us -> reed@ffilt.us)
- **Subject:** Your Request to Manage a Caregivee's CVS.com Prescriptions Was Accepted
- **UID:** 1999 (INBOX)
- **message-id:** <832779cf-ee96-4e3b-8eac-e94189107729@dfw1s10mta1807.xt.local> (tail 832779cf)
- **Auth:** SPF pass, DKIM pass (d=alerts.cvs.com s=10dkim1; second sig d=s10.y.mc.salesforce.com), DMARC pass p=REJECT, ARC pass. `X-Delivery: Transactional`, Feedback-ID 100030864:1982995.
- **Summary:** Transactional caregiver-access confirmation addressed to Emilee: "You're now a caregiver for Reed — Reed Sutliff has accepted your request to help manage their care." Emilee can now manage Reed's prescriptions across CVS Pharmacy, CVS Caremark and CVS Specialty, view some records (vaccine history, prescription spending), and discuss care with CVS pharmacists. Access is revocable at any time from CVS.com or the app. No amounts, Rx numbers, order numbers, dates or pickup details in this notice — purely an access-grant confirmation; distinct from the prescription order confirmations already in this topic (UIDs 560/656). Two CTAs ("Manage prescriptions", "View health records") are tokenized click.em.cvs.com links. No `List-Unsubscribe`/`List-Unsubscribe-Post` header (only a `List-Help` subscription_center JWT link), and the message self-labels as a confirmation, so it is not marketing.
- **Action required:** no (informational access-grant confirmation; nothing to approve or pay. Worth noting for the household that Emilee now has read/manage access to Reed's CVS pharmacy records.)

## 2026-12-13 — CVS Medallia post-visit survey invitation (UID 2303)

- **Date:** 2026-12-13T22:43:16Z
- **Sender:** CVS Pharmacy <cvs@express.medallia.com> (via Medallia express.medallia.com, administered by Medallia on behalf of CVS)
- **To:** jackson.emileemae@gmail.com (Emilee mailbox, forwarded via Gmail to ingest@ffilt.us / reed@ffilt.us)
- **Subject:** Thanks for visiting CVS! It only takes 1 minute to let us know how we did.
- **UID:** 2303 (INBOX, message-id <mxmfjpum.rfqme51yplrp@express.medallia.com>)
- **Summary:** Marketing/feedback survey solicitation (promo) — Medallia post-visit survey for Emilee's visit to CVS at 1100 Hill Rd. N, Pickerington, OH; "How likely are you to recommend CVS Pharmacy to a friend or family member?" (0-10). Body states invitation expires December 20, 2026 at 2:42 PM. No bill, order, appointment, or required household action; distinct from transactional CVS prescription order confirmations and caregiver-access notice already in this topic. RFC 8058 one-click List-Unsubscribe present (mailto + HTTPS survey.medallia.com reject=yes, List-Unsubscribe-Post: List-Unsubscribe=One-Click), but no auto-unsubscribe performed because envelope To is jackson.emileemae@gmail.com (does not contain "reed") — gate not met, no POST/no mailto sent, no unsubscribes.md row. DKIM/SPF/DMARC pass (express.medallia.com). No survey token/URL recorded.
- **Action required:** no (optional 1-minute feedback survey; expires 2026-12-20 14:42 — informational only, no calendar/bills/purchases/money note)
- **Classification:** promo/marketing (survey solicitation with List-Unsubscribe + one-click header; precedent: Capital One Medallia survey UID 1329 ledgered same way, Press Ganey UID 1988 survey promo)

## 2026-12-15 — Prescription order confirmation (CVS Pharmacy) (UID 2400)

- **Date:** 2026-12-15 (Tue 13:12:29 -0600 / 19:12:29Z)
- **Sender:** "CVS Pharmacy" <CVSPharmacy@alerts.cvs.com>
- **To:** jackson.emileemae@gmail.com (Emilee's mailbox, forwarded emileesutliff@gmail.com -> ingest@ffilt.us -> reed@ffilt.us)
- **Subject:** Your CVS Order Confirmation
- **UID:** 2400 (INBOX)
- **message-id:** <80ed06cb-61c5-4829-a7e2-39e9810afb9e@dfw1s10mta1803.xt.local> (tail 80ed06cb)
- **Auth:** SPF pass, DKIM pass (d=alerts.cvs.com s=10dkim1; second sig d=s10.y.mc.salesforce.com), DMARC pass p=REJECT, ARC pass. `X-Delivery: Transactional`, Feedback-ID 100030864:2650905:13.111.143.86:sfmktgcld.
- **Summary:** Transactional order confirmation dated December 15, 2026 for Emilee ("Hello EMILEE — We've received your order and will begin processing it shortly."). Rx#***2407 — a new masked Rx, distinct from prior confirmations (UIDs 560/656 Rx#***8392; UID 2200 Rx#***8255). Pickup at CVS Pharmacy Store #6185, 1100 Hill Rd N, Pickerington, OH 43147. Payment method: payment due at checkout. CVS will call or text when the order is ready for pickup or delivery; no hard ready date/time or amount stated in the body. No `List-Unsubscribe` header; no unsubscribe action.
- **Action required:** no (informational receipt; the separate ready-for-pickup notice is the actionable one)

## 2026-12-16 — CVS Medallia post-visit survey reminder (UID 2481)

- **Date:** 2026-12-16T22:43:47Z
- **Sender:** CVS Pharmacy <cvs@express.medallia.com> (via Medallia express.medallia.com, administered by Medallia on behalf of CVS)
- **To:** jackson.emileemae@gmail.com (Emilee mailbox, forwarded via Gmail to ingest@ffilt.us / reed@ffilt.us)
- **Subject:** Reminder : Please Tell Us How We Did
- **UID:** 2481 (INBOX)
- **message-id:** <mxqpw345.10erhwujfvkp0@express.medallia.com> (tail mxqpw345)
- **Auth:** DKIM d=express.medallia.com; Feedback-ID cvs-66c636ce:cvs.medallia.com-cvs:MedalliaInc. List-Unsubscribe (mailto + HTTPS survey.medallia.com reject=yes) + List-Unsubscribe-Post: One-Click present; no auto-unsubscribe performed because envelope To is jackson.emileemae@gmail.com (does not contain "reed") — gate not met, no POST/no mailto sent, no unsubscribes.md row.
- **Summary:** Reminder for the CVS post-visit survey at 1100 Hill Rd. N, Pickerington, OH ("Hello Emilee, Thanks for visiting the CVS® ... Please tell us about your experience by completing this short survey; it will take about a minute"; plain part shows unrendered "Hello FIRSTNAME", HTML renders "Hello Emilee"). Same survey expiration as the UID 2303 invitation: December 20, 2026 at 2:42 PM. No bill, order, appointment, or required household action. No survey token/URL recorded.
- **Action required:** no (optional feedback survey; expires 2026-12-20 14:42 — informational only, no calendar/bills/purchases/money note)
- **Classification:** promo/marketing (survey solicitation with List-Unsubscribe + one-click; same family as UID 2303)

## 2026-12-24 — CVS Medallia post-visit survey invitation (UID 2794)

- **Date:** 2026-12-24T22:48:12Z
- **Sender:** CVS Pharmacy <cvs@express.medallia.com> (via Medallia express.medallia.com, administered by Medallia on behalf of CVS)
- **To:** jackson.emileemae@gmail.com (Emilee mailbox, forwarded via Gmail to ingest@ffilt.us / reed@ffilt.us)
- **Subject:** Thanks for visiting CVS! It only takes 1 minute to let us know how we did.
- **UID:** 2794 (INBOX, message-id <my25kpoy.riggl6lqi7yt@express.medallia.com>)
- **Summary:** Marketing/feedback survey solicitation (promo) — Medallia post-visit survey for Emilee's visit to CVS at 1100 Hill Rd. N, Pickerington, OH; ~1-minute survey. Body states invitation expires December 31, 2026 at 2:46 PM. No bill, order, appointment, or required household action; distinct from transactional CVS prescription order confirmations and caregiver-access notice already in this topic. RFC 8058 one-click List-Unsubscribe present (mailto + HTTPS survey.medallia.com reject=yes, List-Unsubscribe-Post: List-Unsubscribe=One-Click), but no auto-unsubscribe performed because envelope To is jackson.emileemae@gmail.com (does not contain "reed") — gate not met, no POST/no mailto sent, no unsubscribes.md row. DKIM/SPF/DMARC/ARC pass (express.medallia.com). No survey token/URL recorded.
- **Action required:** no (optional 1-minute feedback survey; expires 2026-12-31 14:46 — informational only, no calendar/bills/purchases/money note)
- **Classification:** promo/marketing (survey solicitation with List-Unsubscribe + one-click header; same family as UID 2303 invitation / UID 2481 reminder)

## 2026-12-29 — Prescription order confirmation (CVS Pharmacy) (UID 2936)

- **Date:** 2026-12-29 (Tue 11:03:20 -0600 / 17:03:20Z)
- **Sender:** "CVS Pharmacy" <CVSPharmacy@alerts.cvs.com>
- **To:** jackson.emileemae@gmail.com (Emilee's mailbox, forwarded emileesutliff@gmail.com -> ingest@ffilt.us -> reed@ffilt.us)
- **Subject:** Your CVS Order Confirmation
- **UID:** 2936 (INBOX)
- **message-id:** <d747cb8d-9653-47fb-b4e6-9f87869b4c0c@dfw1s10mta1804.xt.local> (tail d747cb8d)
- **Auth:** SPF pass, DKIM pass (d=alerts.cvs.com s=10dkim1; second sig d=s10.y.mc.salesforce.com), DMARC pass p=REJECT, ARC pass. `X-Delivery: Transactional`, Feedback-ID 100030864:2650905:13.111.143.86:sfmktgcld.
- **Summary:** Transactional order confirmation dated December 29, 2026 for Emilee ("Hello EMILEE — We've received your order and will begin processing it shortly."). Rx#***2392 — a new masked Rx, distinct from prior confirmations (UIDs 560/656 Rx#***8392; UID 2200 Rx#***8255; UID 2400 Rx#***2407). Pickup at CVS Pharmacy Store #6185, 1100 Hill Rd N, Pickerington, OH 43147. Payment method: payment due at checkout. CVS will call or text when the order is ready for pickup or delivery; no hard ready date/time or amount stated in the body. No `List-Unsubscribe` header; no unsubscribe action.
- **Action required:** no (informational receipt; the separate ready-for-pickup notice is the actionable one)

## 2026-12-29 — Prescription order confirmation (CVS Pharmacy) (UID 2937)

- **Date:** 2026-12-29 (Tue 11:03:45 -0600 / 17:03:45Z)
- **Sender:** "CVS Pharmacy" <CVSPharmacy@alerts.cvs.com>
- **To:** jackson.emileemae@gmail.com (Emilee's mailbox, forwarded emileesutliff@gmail.com -> ingest@ffilt.us -> reed@ffilt.us)
- **Subject:** Your CVS Order Confirmation
- **UID:** 2937 (INBOX)
- **message-id:** <ef726779-8678-47cf-b7d2-f16ffd0729ed@dfw1s10mta1804.xt.local> (tail ef726779)
- **Auth:** SPF pass, DKIM pass (d=alerts.cvs.com s=10dkim1; second sig d=s10.y.mc.salesforce.com), DMARC pass p=REJECT, ARC pass. `X-Delivery: Transactional`, Feedback-ID 100030864:2650905:13.111.143.86:sfmktgcld.
- **Summary:** Transactional order confirmation dated December 29, 2026 for Emilee ("Hello EMILEE — We've received your order and will begin processing it shortly."). Rx#***5420 — a new masked Rx, distinct from prior confirmations (UIDs 560/656 Rx#***8392; UID 2200 Rx#***8255; UID 2400 Rx#***2407; UID 2936 Rx#***2392). Pickup at CVS Pharmacy Store #6185, 1100 Hill Rd N, Pickerington, OH 43147. Payment method: payment due at checkout. CVS will call or text when the order is ready for pickup or delivery; no hard ready date/time or amount stated in the body. No `List-Unsubscribe` header; no unsubscribe action.
- **Action required:** no (informational receipt; the separate ready-for-pickup notice is the actionable one)
