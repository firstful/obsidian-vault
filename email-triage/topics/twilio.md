---
title: Twilio / SendGrid / Segment Platform Notices
tags: [email-triage, twilio, sendgrid, segment, security, pqc]
---

# Twilio / SendGrid / Segment Platform Notices

## 2026-12-26 — Preparing your connections for post-quantum security (UID 2836)

- **UID:** 2836 (INBOX)
- **Date:** 2026-12-26 07:18:48 UTC
- **From:** Twilio Notifications <twilio-notifications@twilio.com>
- **To:** sutliff.reed@gmail.com
- **Subject:** Preparing your connections for post-quantum security
- **Message-ID:** `<3q7tRHY3S3a9dMrX-cHf6w@geopod-ismtpd-40>`
- **Summary:** Twilio security notice (category: "Security and Fraud Alerts" per email) about industry move to post-quantum cryptography (PQC) for Twilio, SendGrid, and Segment connections. States PQ key exchange already live on Twilio REST API (api.twilio.com) and Twilio Console; Twilio aims to cover all public API endpoints by end of Q1 2027. SDKs to support TLS 1.3 with ML-KEM key exchange and prefer it over classical in Q1 2027. For webhooks/connections Twilio opens to your servers, Twilio will offer post-quantum groups and use them when endpoint supports them; otherwise connections keep working as today. Notes a small set of endpoints will have certificates rotated before 2027-03-15 (March 15, 2027) when Chrome stops trusting chains that include the affected intermediate. Recommends keeping software current (OS/runtimes/libs/Twilio SDKs), ensuring clients negotiate TLS 1.3 with X25519MLKEM768 (examples given: OpenSSL 3.5+, Go 1.24+, current Chrome/Firefox), and enabling TLS 1.3 with X25519MLKEM768 on webhook endpoints/load balancers/CDNs.
- **Action required:** yes (review whether any Twilio/SendGrid/Segment APIs, SDKs, or webhook endpoints are in use; plan TLS 1.3/PQC readiness before Q1 2027 rollout/cert rotation milestones if applicable).
- **Unsubscribe:** no mechanism (no List-Unsubscribe header observed); security/servicing notice, not marketing. No unsubscribe attempted.
