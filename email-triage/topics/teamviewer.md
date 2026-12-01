---
title: TeamViewer
tags: [email-triage, marketing, promo]
---

# TeamViewer

Marketing/newsletter sender: `newsletter@mails.teamviewer.com` (TeamViewer Germany GmbH). Sale/promo blasts (Black Friday discounts, free-user upgrade offers). Classified **promo/marketing** — `List-Id`, `Feedback-ID: xpro-...:MAILING`, `List-Unsubscribe` + `List-Unsubscribe-Post: List-Unsubscribe=One-Click`.

Auto-unsubscribe applies (To contains reed). One-click URLs point to `www.teamviewer.com`; POST returns HTTP 200 but a generic page with an "Unsubscribe from our marketing emails" email+Submit form rather than an acceptance ack — not confirmed via one-click; manual submit of that form likely required. Mail continues despite prior 200 attempts (propagation lag / non-final ack).

No ledger entry, no calendar note (promotional, no action/bill/event facts).

## Entries

- 2026-11-24 — "Black Friday is here. 30% off your real work setup" (UID 1407) — 30% off first subscription year of eligible Business/Premium/Corporate licenses, offer ends 2026-12-04 23:59 CET. Action required: no. One-click POST returned 200 but unsubscribe form page (not confirmed) → see [[unsubscribes]].
- 2026-12-01 — "Last chance: 30% off ends December 4" (UID 1720) — Black Friday 30% off promo reminder, offer ends 2026-12-04. Action required: no. One-click POST (RFC 8058) returned 301→200 landing on generic unsubscribe form page (not confirmed); manual form submission required → see [[unsubscribes]].
