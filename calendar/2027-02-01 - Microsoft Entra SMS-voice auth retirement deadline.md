---
title: "Microsoft Entra SMS/voice auth retirement deadline"
date: 2027-02-01
type: reminder
status: upcoming
recurrence: none
created: 2026-12-11
tags: [calendar, security, microsoft]
source: "[[email-triage/topics/security-alerts#2026-12-11 — Microsoft Entra ID: SMS/voice auth retirement reminder (UID 2190)]]"
---

# Microsoft Entra SMS/voice auth retirement deadline

## Details

- Microsoft is retiring Microsoft-provided SMS and voice authentication in Microsoft Entra ID starting 2027-02-01 (reminder email 2026-12-11; originally announced 2026-07-13).
- Applies only if a Microsoft Entra ID tenant Reed administers/uses relies on Microsoft-provided SMS or voice MFA. Customer-managed telecom (CYOT via Microsoft Security Store) is not affected; BYOT is an option if CYOT doesn't fit.
- Before rollout begins: identify affected users (especially those with SMS/voice as the only method), migrate them to passkeys or another supported method, or configure CYOT/BYOT, and notify users.
- If no such tenant/use applies, mark cancelled/no-op.
- Source: [[email-triage/topics/security-alerts#2026-12-11 — Microsoft Entra ID: SMS/voice auth retirement reminder (UID 2190)|Email triage UID 2190]]
- Migration guidance: https://aka.ms/passkeybydefault
- Retirement behavior: https://learn.microsoft.com/en-us/entra/identity/authentication/concept-sms-voice-retirement-experience
