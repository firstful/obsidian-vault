---
title: Plaid
tags: [email-triage, plaid, billing]
---

# Plaid

Payment/billing notices from Plaid (accounts-receivable@plaid.com / billing@plaid.com via NetSuite). Related to Plaid API/service invoices.

## 2026-12-10 — Thank you for your payment to Plaid (UID 2115)

- **Date:** 2026-12-10T00:18:29Z
- **UID:** 2115 (INBOX) · message-id: <i4sqbhu74jqg7athj1khdfvn0nknyof058hc57nrnpkd882eo300ynjw0sqzhkrw@netsuite.com>
- **Sender:** Accounts Receivable (accounts-receivable@plaid.com) <system@sent-via.netsuite.com>
- **To:** reedsut@gmail.com
- **Subject:** Thank you for your payment to Plaid
- **Classification:** relevant (transactional payment confirmation / receipt; not marketing). No List-Unsubscribe header observed.
- **Summary:** NetSuite-generated payment confirmation from Plaid Accounts Receivable acknowledging receipt of payment to Plaid. PDF receipt attached (Payment_888106798.pdf). Full body not fetched (email-sync API returned metadata only; subject/sender/attachment sufficient for triage). Likely related to prior Plaid autopay failure notices for invoice S-384YX9Z2EV-2610 (Nov 2026).
- **Action required:** no (payment confirmation; review PDF in inbox if amount/invoice details needed)
- **Related notes:** [[billing]]
- **ledger-note:** no unsubscribe (transactional; not promo/marketing).

## 2026-12-21 — [Important] Upcoming Plaid OAuth transitions: Q1 2027 Update (UID 2638)

- **Date:** 2026-12-21T20:35:45Z
- **UID:** 2638 (INBOX) · message-id: <944445706.11041.1797885345586@marketo-platform--email-sender-prod-batch-cluster-98667764j7vjm>
- **Sender:** The Plaid Team (developers@plaid.com) · Marketo
- **To:** reedsut@gmail.com
- **Subject:** [Important] Upcoming Plaid OAuth transitions: Q1 2027 Update
- **Classification:** relevant (developer-platform service/API migration notice; action required only if Reed still uses these data partners). Marketing footer present but content is a service announcement.
- **Summary:** Plaid API OAuth migration update for data partners: Wealthfront In Progress (new connections go live November 2026), First Horizon Bank Planned Q1 2027, M&T Bank Planned 2027+, Royal Bank of Canada (RBC) Planned 2027+. No additional requirements beyond the Addendum to Master Services Agreement. New connections (Items) migrate first; existing Items follow via Update Mode. Live status available in the Plaid Dashboard under Activity > Status > Migrations.
- **Action required:** yes (light) — no action until the migrations go live; if Reed connects accounts at those institutions via Plaid, verify OAuth flow works and watch the Dashboard migration status. Nothing to pay or sign now.
- **Related notes:** [[plaid]]
- **ledger-note:** not unsubscribed (service announcement about the Plaid API, not bulk promo; List-Unsubscribe is a marketing-page link only).
