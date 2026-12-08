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
