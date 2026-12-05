---
title: Link (Stripe) payment account
tags: [email-triage, link-payments]
---

# Link (Stripe) payment account

Payment-wallet account mail from Stripe's "Link" one-click checkout (`notifications@link.com`). Transactional account notices (no unsubscribe) plus marketing monthly activity recaps (with in-body unsubscribe).

## 2026-11-11 - Link email verification requested at Uber Eats checkout (UID 712)
- date: 2026-11-11T19:56:02Z
- sender: Link <notifications@link.com> (to emileesutliff@gmail.com)
- subject: Verify your email
- summary: Stripe Link account email-verification for emileesutliff@gmail.com, triggered by "Thanks for using Link at Uber Eats" -- arrived ~5 min after the Uber Eats receipt (UID 711, Wendy's $38.51, Huntington card ...9145). Verification link app.link.com/verification-link (ref=link_verification_signup, Stripe evt em_5hwzb44amr2vkggwhw6t0wdymnuogy); account remains unverified. Footer offers remove-payment-info / delete-your-Link-account. Auth: SPF+DKIM+DMARC pass for link.com via Amazon SES (X-Stripe-EID present) -- genuine Stripe mail, not phishing. No List-Unsubscribe header (transactional).
- action-required: no (verification only matters if Emilee wants to keep the saved Link wallet; unverified Link accounts are otherwise inert)
- message-id: <010101a1cc2e8065-bc81db43-2a7c-4052-919a-e0f6a1842525-000000@us-west-2.amazonses.com>

## 2026-11-19 - Link email verification requested at Uber Eats checkout (UID 1164)
- date: 2026-11-19T04:29:10Z
- sender: Link <notifications@link.com> (to emileesutliff@gmail.com)
- subject: Verify your email
- summary: Repeat Stripe Link (Link at Uber Eats) email-verification request for emileesutliff@gmail.com ("Thanks for using Link at Uber Eats... please verify your email address"). Verification link app.link.com/verification-link (session_61VmkvUNYrK8I9Cli16RHqG1Ag8GenOcqlXK1oF6mADg, ref=link_verification_signup, Stripe evt em_ndkg5pqcla7ah3h8amwdxqpcbbtiff); account remains unverified. Footer offers remove-payment-info / delete-your-Link-account. Auth: SPF+DKIM+DMARC pass for link.com via Amazon SES (X-Stripe-EID present) -- genuine Stripe mail, not phishing. No List-Unsubscribe header (transactional). Repeat of prior UID 712 request (2026-11-11); no new Uber Eats receipt paired in this batch.
- action-required: no (verification only matters if Emilee wants to keep the saved Link wallet; unverified Link accounts are otherwise inert)
- message-id: <010101a1f210d02f-31e57e59-a4ce-486d-8161-49f6dd21e484-000000@us-west-2.amazonses.com>


## 2026-12-05 - Link: "Your November activity" monthly spending recap (UID 1922)
- date: 2026-12-05T10:34:28Z
- sender: Link <notifications@link.com> (to emileesutliff@gmail.com)
- subject: Your November activity
- summary: Stripe Link monthly activity recap for November 2026 — Uber Eats purchases (Nov 1 $54.97, Nov 2 $8.00, Nov 6 $38.27, Nov 11 $38.51 + $5.00, +10 more) with "View details" link to app.link.com/activity. Bulk marketing recap (in-body unsubscribe link; no List-Unsubscribe header). Auth: SPF+DKIM+DMARC pass via Amazon SES (X-Stripe-EID em_ulp9jusearimrrpi4zur5toyus8adn). To address emileesutliff@gmail.com does not contain "reed", so auto-unsubscribe not eligible; unsubscribe available via in-body link if desired. No action required.
- action-required: no
- message-id: <010001a245c50301-08a71897-082c-469c-ba84-f6b059764da8-000000@email.amazonses.com>
