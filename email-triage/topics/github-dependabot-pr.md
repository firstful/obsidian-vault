---
title: GitHub Dependabot PR notifications
created: 2026-11-18
tags: [email-triage, github, dependabot]
---

# GitHub Dependabot PR notifications

Transactional GitHub notifications for Dependabot pull-request activity (comments, state changes, review state) on repos where the household account is subscribed. Distinct from [[github-security]] (vulnerability digests/PAT/OAuth security mail) and the CI-failure topics (`personal-blog`, `gitea-mirror`, `intel-web`). These are dev-process facts, not marketing and not vulnerabilities — no concrete household action unless a real code change/review is requested.

## 2026-11-18 — Dependabot bot comment on TypeScript bump PR (UID 1147)

- date: 2026-11-18T21:06:36Z (Wed, 18 Nov 2026 13:06:36 -0800)
- sender: "dependabot[bot]" <notifications@github.com>
- to: firstful/quartz <quartz@noreply.github.com>
- subject: Re: [firstful/quartz] chore(deps-dev): bump typescript from 5.9.3 to 7.0.2 in the typescript group (PR #1)
- uid: 1147 (INBOX)
- message_id: <firstful/quartz/pull/1/c6991634342@github.com>
- summary: Dependabot left a canned comment on PR [[firstful/quartz#1]] (dev-dependency bump: typescript 5.9.3 → 7.0.2). The comment states the PR was built from a group rule, that closing it will not ignore these versions in future PRs, and points to `ignore` rules in dependabot.yml if the dependency should be excluded. Trigger was a PR open/close state change (`X-GitHub-Reason: state_change`), not a request for action. Link: https://github.com/firstful/quartz/pull/1#issuecomment-6991634342
- action-required: no (informational bot comment; no review, approval, or code action requested)
- notes: Transactional GitHub mail (`X-GitHub-Reason: state_change`, `Precedence: list`). Carries an RFC 8058 one-click `List-Unsubscribe` + mailto header, but this is a dev notification, not marketing; To address is `quartz@noreply.github.com` (no "reed") so the auto-unsubscribe gate does not apply — intentionally NOT unsubscribed. Note the TS 5.9.3 → 7.0.2 bump is a major-version dev-dependency change in a repo Reed appears to maintain; no ledger/calendar bill or event implied.

## 2026-11-18 — Dependabot bot comment on ci-dependencies group PR #2 (UID 1146)

- date: 2026-11-18T21:06:33Z (Wed, 18 Nov 2026 13:06:33 -0800)
- sender: "dependabot[bot]" <notifications@github.com>
- to: firstful/quartz <quartz@noreply.github.com>
- subject: Re: [firstful/quartz] chore(deps): bump the ci-dependencies group with 6 updates (PR #2)
- uid: 1146 (INBOX)
- message_id: <firstful/quartz/pull/2/c6991633749@github.com>
- summary: Dependabot left a canned comment on PR [[firstful/quartz#2]] (chore(deps): bump the `ci-dependencies` group with 6 updates). Same canned group-rule text as the [[github-dependabot-pr|PR #1 TypeScript bump]] comment 3 seconds earlier — PR was built from a group rule, closing it will not ignore these versions, configure `ignore` rules in dependabot.yml to exclude them. Trigger was a PR state change (`X-GitHub-Reason: state_change`), not a request for action. No build/CI failure, no vulnerability/CVE, no review/approval request. Link: https://github.com/firstful/quartz/pull/2#issuecomment-6991633749
- action-required: no (informational bot comment; no review, approval, or code action requested)
- notes: Transactional GitHub mail (`X-GitHub-Reason: state_change`, `Precedence: list`). Carries RFC 8058 one-click `List-Unsubscribe` + mailto header, but this is a dev notification, not marketing; To is `quartz@noreply.github.com` (no "reed") so the auto-unsubscribe gate does not apply — intentionally NOT unsubscribed. Sibling to UID 1147 (PR #1) — same repo/sender/class seconds apart, distinct PR (PR #2, ci-dependencies 6-update group), so a separate entry. No concrete household date/event → no `calendar/` note.

## 2026-11-18 — Dependabot bot comment on production-dependencies group bump PR (UID 1148)

- date: 2026-11-18T21:06:34Z (Wed, 18 Nov 2026 13:06:34 -0800)
- sender: "dependabot[bot]" <notifications@github.com>
- to: firstful/quartz <quartz@noreply.github.com>
- subject: Re: [firstful/quartz] chore(deps): bump the production-dependencies group with 11 updates (PR #3)
- uid: 1148 (INBOX)
- message_id: <firstful/quartz/pull/3/c6991634117@github.com>
- summary: Dependabot left a canned comment on PR [[firstful/quartz#3]] (production-dependencies group bump, 11 updates). The comment states the PR was built from a group rule, that closing it will not ignore these versions in future PRs, and points to `ignore` rules in dependabot.yml if a dependency should be excluded. Trigger was a PR open/close state change (`X-GitHub-Reason: state_change`), not a request for action. No CI failure, CVE, review request, or deadline in the body. Link: https://github.com/firstful/quartz/pull/3#issuecomment-6991634117
- action-required: no (informational bot comment; no review, approval, merge, or code action requested)
- notes: Transactional GitHub mail (`X-GitHub-Reason: state_change`, `Precedence: list`). Distinct delivery from sibling UIDs 1147 (PR #1 typescript bump) and 1146 (PR #2 ci-dependencies bump) — different PR/message-id. Carries an RFC 8058 one-click `List-Unsubscribe` + mailto header, but this is a dev notification, not marketing; To address is `quartz@noreply.github.com` (no "reed") so the auto-unsubscribe gate does not apply — intentionally NOT unsubscribed. Auth passes (DKIM d=github.com, DMARC/SPF/ARC) via Gmail forward to reed@ffilt.us. No ledger/calendar bill or event implied.

## 2026-11-25 — Dependabot bot comment on ci-dependencies group PR #4 (UID 1471)

- date: 2026-11-25T09:15:18Z (Wed, 25 Nov 2026 01:15:18 -0800)
- sender: "dependabot[bot]" <notifications@github.com>
- to: firstful/quartz <quartz@noreply.github.com>
- subject: Re: [firstful/quartz] chore(deps): bump the ci-dependencies group with 6 updates (PR #4)
- uid: 1471 (INBOX)
- message_id: <firstful/quartz/pull/4/c7158074076@github.com>
- summary: Dependabot left a canned comment on PR [[firstful/quartz#4]] (chore(deps): bump the `ci-dependencies` group with 6 updates). Same canned group-rule text as the sibling PR #2/#3 comments — the PR was built from a group rule, closing it will not ignore these versions in future PRs, and `ignore` rules in dependabot.yml can exclude them. Trigger was a PR state change (`X-GitHub-Reason: state_change`; `X-GitHub-PullRequestStatus: closed`), not a request for action. No CI failure, CVE/vulnerability, review or approval request, or deadline in the body. Link: https://github.com/firstful/quartz/pull/4#issuecomment-7158074076
- action-required: no (informational bot comment; no review, approval, merge, or code action requested)
- notes: Transactional GitHub mail (`X-GitHub-Reason: state_change`, `Precedence: list`). Distinct delivery from sibling UIDs 1146 (PR #2) and 1148 (PR #3) — different PR/message-id. Carries an RFC 8058 one-click `List-Unsubscribe` (HTTPS one-click + mailto) + `List-Unsubscribe-Post: List-Unsubscribe=One-Click`, but this is a dev notification, not marketing; To address is `quartz@noreply.github.com` (no "reed") so the auto-unsubscribe gate does not apply — intentionally NOT unsubscribed. Auth passes (DKIM d=github.com, DMARC/SPF/ARC) via Gmail forward to reed@ffilt.us. No concrete household date/event → no `calendar/` note.

## 2026-11-25 — Dependabot bot comment on typescript-group bump PR #6 (UID 1472)

- date: 2026-11-25T09:15:22Z (Wed, 25 Nov 2026 01:15:22 -0800)
- sender: "dependabot[bot]" <notifications@github.com>
- to: firstful/quartz <quartz@noreply.github.com>
- subject: Re: [firstful/quartz] chore(deps-dev): bump typescript from 5.9.3 to 7.0.2 in the typescript group (PR #6)
- uid: 1472 (INBOX)
- message_id: <firstful/quartz/pull/6/c7158076242@github.com>
- summary: Dependabot left a canned comment on PR [[firstful/quartz#6]] (dev-dependency bump: typescript 5.9.3 → 7.0.2, typescript group). The comment states the PR was built from a group rule, that closing it will not ignore these versions in future PRs, and points to `ignore` rules in dependabot.yml if the dependency should be excluded. Trigger was a PR open/close state change (`X-GitHub-Reason: state_change`, `X-GitHub-PullRequestStatus: closed`), not a request for action. No CI failure, CVE, review request, or deadline in the body. Link: https://github.com/firstful/quartz/pull/6#issuecomment-7158076242
- action-required: no (informational bot comment; no review, approval, merge, or code action requested)
- notes: Transactional GitHub mail (`X-GitHub-Reason: state_change`, `Precedence: list`). Carries an RFC 8058 one-click `List-Unsubscribe` + mailto header, but this is a dev notification, not marketing; To address is `quartz@noreply.github.com` (no "reed") so the auto-unsubscribe gate does not apply — intentionally NOT unsubscribed. Auth passes (DKIM d=github.com, DMARC/SPF/ARC) via Gmail forward to reed@ffilt.us. Sibling of UID 1147 (PR #1, same bump) but distinct PR/message-id. No concrete household date/event → no `calendar/` note; no bill/purchase/money note. PR status closed per headers.

## 2026-12-04 — Dependabot bot comment on typescript-group bump PR #10 (UID 1865)

- date: 2026-12-04T08:10:21Z (Fri, 04 Dec 2026 00:10:21 -0800)
- sender: "dependabot[bot]" <notifications@github.com>
- to: firstful/quartz <quartz@noreply.github.com>
- subject: Re: [firstful/quartz] chore(deps-dev): bump typescript from 5.9.3 to 7.0.2 in the typescript group (PR #10)
- uid: 1865 (INBOX)
- message_id: <firstful/quartz/pull/10/c7405577876@github.com>
- summary: Dependabot left a canned comment on PR [[firstful/quartz#10]] (dev-dependency bump: typescript 5.9.3 → 7.0.2, typescript group). The comment states the PR was built from a group rule, that closing it will not ignore these versions in future PRs, and points to `ignore` rules in dependabot.yml if the dependency should be excluded. Trigger was a PR open/close state change (`X-GitHub-Reason: state_change`, `X-GitHub-PullRequestStatus: closed`), not a request for action. No CI failure, CVE, review request, or deadline in the body. Link: https://github.com/firstful/quartz/pull/10#issuecomment-7405577876
- action-required: no (informational bot comment; no review, approval, merge, or code action requested)
- notes: Transactional GitHub mail (`X-GitHub-Reason: state_change`, `Precedence: list`). Carries an RFC 8058 one-click `List-Unsubscribe` (HTTPS one-click + mailto) + `List-Unsubscribe-Post: List-Unsubscribe=One-Click`, but this is a dev notification, not marketing; To address is `quartz@noreply.github.com` (no "reed") so the auto-unsubscribe gate does not apply — intentionally NOT unsubscribed. Auth passes (DKIM d=github.com, DMARC/SPF/ARC) via Gmail forward to reed@ffilt.us. Sibling of UID 1472 (PR #6, same bump) but distinct PR/message-id. No concrete household date/event → no `calendar/` note; no bill/purchase/money note. PR status closed per headers.

## 2026-12-16 — Dependabot bot comment on quartz-ecosystem group PR #17 (UID 2477)

- date: 2026-12-16T21:22:15Z (Wed, 16 Dec 2026 13:22:15 -0800)
- sender: "dependabot[bot]" <notifications@github.com>
- to: firstful/quartz <quartz@noreply.github.com>
- subject: Re: [firstful/quartz] chore(deps): bump the quartz-ecosystem group with 31 updates (PR #17)
- uid: 2477 (INBOX)
- message_id: <firstful/quartz/pull/17/c7786196679@github.com>
- summary: Dependabot left a canned comment on PR [[firstful/quartz#17]] (quartz-ecosystem group bump, 31 updates). The comment states the PR was built from a group rule, that closing it will not ignore these versions in future pull requests, and points to `ignore` rules in dependabot.yml if a dependency should be excluded. Trigger was a PR open/close state change (`X-GitHub-Reason: state_change`; `X-GitHub-PullRequestStatus: closed`), not a request for action. No CI failure, CVE, review request, or deadline in the body. Link: https://github.com/firstful/quartz/pull/17#issuecomment-7786196679
- action-required: no (informational bot comment; no review, approval, merge, or code action requested)
- notes: Transactional GitHub mail (`X-GitHub-Reason: state_change`, `Precedence: list`). Continuation of the established firstful/quartz Dependabot series (prior UIDs 1147/1146/1148, 1471, 1472, 1865) but a distinct PR/message-id. Carries an RFC 8058 one-click `List-Unsubscribe` (HTTPS one-click + mailto) + `List-Unsubscribe-Post: List-Unsubscribe=One-Click`, but this is a dev notification, not marketing; To address is `quartz@noreply.github.com` (no "reed") so the auto-unsubscribe gate does not apply — intentionally NOT unsubscribed. Cc: Reed Sutliff <sutliff.reed@gmail.com> + state_change@noreply.github.com; `X-GitHub-Recipient: reedsutliff`. Auth passes (DKIM d=github.com, DMARC/SPF/ARC) via Gmail forward to reed@ffilt.us. No concrete household date/event → no `calendar/` note; no bill/purchase/money note.

## 2026-12-16 — Dependabot bot comment on ci-dependencies group PR #16 (UID 2476)

- date: 2026-12-16T21:22:14Z (Wed, 16 Dec 2026 13:22:14 -0800)
- sender: "dependabot[bot]" <notifications@github.com>
- to: firstful/quartz <quartz@noreply.github.com>
- subject: Re: [firstful/quartz] chore(deps): bump the ci-dependencies group with 5 updates (PR #16)
- uid: 2476 (INBOX)
- message_id: <firstful/quartz/pull/16/c7786195917@github.com>
- summary: Dependabot left a canned comment on PR [[firstful/quartz#16]] (ci-dependencies group bump, 5 updates). The comment states the PR was built from a group rule, that closing it will not ignore these versions in future PRs, and points to `ignore` rules in dependabot.yml if the dependencies should be excluded. Trigger was a PR open/close state change (`X-GitHub-Reason: state_change`, `X-GitHub-PullRequestStatus: closed`), not a request for action. No CI failure, CVE, review request, or deadline in the body. Link: https://github.com/firstful/quartz/pull/16#issuecomment-7786195917
- action-required: no (informational bot comment; no review, approval, merge, or code action requested)
- notes: Transactional GitHub mail (`X-GitHub-Reason: state_change`, `Precedence: list`). Carries an RFC 8058 one-click `List-Unsubscribe` (HTTPS one-click + mailto) + `List-Unsubscribe-Post: List-Unsubscribe=One-Click`, but this is a dev notification, not marketing; To address is `quartz@noreply.github.com` (no "reed") so the auto-unsubscribe gate does not apply — intentionally NOT unsubscribed. Sibling of the earlier ci-dependencies group PRs (UID 1146 PR #2, UID 1471 PR #4) but a distinct PR/message-id. No concrete household date/event → no `calendar/` note; no bill/purchase/money note. PR status closed per headers.

## 2026-12-16 — Dependabot bot comment on typescript-group bump PR #18 (UID 2478)

- date: 2026-12-16T21:22:16Z (Wed, 16 Dec 2026 13:22:16 -0800)
- sender: "dependabot[bot]" <notifications@github.com>
- to: firstful/quartz <quartz@noreply.github.com>
- subject: Re: [firstful/quartz] chore(deps-dev): bump typescript from 5.9.3 to 7.0.2 in the typescript group (PR #18)
- uid: 2478 (INBOX)
- message_id: <firstful/quartz/pull/18/c7786196850@github.com>
- summary: Dependabot left a canned comment on PR [[firstful/quartz#18]] (dev-dependency bump: typescript 5.9.3 → 7.0.2, typescript group). The comment states the PR was built from a group rule, that closing it will not ignore these versions in future PRs, and points to `ignore` rules in dependabot.yml if the dependency should be excluded. Trigger was a PR open/close state change (`X-GitHub-Reason: state_change`, `X-GitHub-PullRequestStatus: closed`), not a request for action. No CI failure, CVE, review request, or deadline in the body. Link: https://github.com/firstful/quartz/pull/18#issuecomment-7786196850
- action-required: no (informational bot comment; no review, approval, merge, or code action requested)
- notes: Transactional GitHub mail (`X-GitHub-Reason: state_change`, `Precedence: list`), Cc Reed Sutliff <sutliff.reed@gmail.com> + state_change@noreply.github.com. Carries an RFC 8058 one-click `List-Unsubscribe` (HTTPS one-click + mailto) + `List-Unsubscribe-Post: List-Unsubscribe=One-Click`, but this is a dev notification, not marketing; To address is `quartz@noreply.github.com` (no "reed") so the auto-unsubscribe gate does not apply — intentionally NOT unsubscribed. Auth passes (DKIM d=github.com, DMARC/SPF/ARC) via Gmail forward to reed@ffilt.us. Sibling of UID 1865 (PR #10, same bump) and UID 1472 (PR #6) but distinct PR/message-id. No concrete household date/event → no `calendar/` note; no bill/purchase/money note. PR status closed per headers.

## 2026-12-23 — Dependabot bot comment on ci-dependencies group PR #20 (UID 2712)

- date: 2026-12-23T14:09:36Z (Wed, 23 Dec 2026 06:09:36 -0800)
- sender: "dependabot[bot]" <notifications@github.com>
- to: firstful/quartz <quartz@noreply.github.com>
- subject: Re: [firstful/quartz] chore(deps): bump the ci-dependencies group with 6 updates (PR #20)
- uid: 2712 (INBOX)
- message_id: <firstful/quartz/pull/20/c7995663688@github.com>
- summary: Dependabot left a canned comment on PR [[firstful/quartz#20]] (chore(deps): bump the `ci-dependencies` group with 6 updates). The comment states the PR was built from a group rule, that closing it will not ignore these versions in future pull requests, and points to `ignore` rules in dependabot.yml if the dependencies should be excluded. Trigger was a PR open/close state change (`X-GitHub-Reason: state_change`; `X-GitHub-PullRequestStatus: closed`), not a request for action. No CI failure, CVE/vulnerability, review or approval request, or deadline in the body. Link: https://github.com/firstful/quartz/pull/20#issuecomment-7995663688
- action-required: no (informational bot comment; no review, approval, merge, or code action requested)
- notes: Transactional GitHub mail (`X-GitHub-Reason: state_change`, `Precedence: list`), Cc Reed Sutliff <sutliff.reed@gmail.com> + state_change@noreply.github.com; `X-GitHub-Recipient: reedsutliff`. Carries an RFC 8058 one-click `List-Unsubscribe` (HTTPS one-click + mailto) + `List-Unsubscribe-Post: List-Unsubscribe=One-Click`, but this is a dev notification, not marketing; To address is `quartz@noreply.github.com` (no "reed") so the auto-unsubscribe gate does not apply — intentionally NOT unsubscribed. Auth passes (DKIM d=github.com s=pf2026, DMARC policy=quarantine, SPF, ARC) via Gmail forward to reed@ffilt.us. Continuation of the established firstful/quartz Dependabot series (UIDs 1147/1146/1148, 1471, 1472, 1865, 2476/2477/2478) but a distinct PR/message-id. No concrete household date/event → no `calendar/` note; no bill/purchase/money note.

## 2026-12-23 — Dependabot bot comment on quartz-ecosystem group PR #21 (UID 2711)

- date: 2026-12-23T14:09:37Z (Wed, 23 Dec 2026 06:09:37 -0800)
- sender: "dependabot[bot]" <notifications@github.com>
- to: firstful/quartz <quartz@noreply.github.com>
- subject: Re: [firstful/quartz] chore(deps): bump the quartz-ecosystem group with 31 updates (PR #21)
- uid: 2711 (INBOX)
- message_id: <firstful/quartz/pull/21/c7995664268@github.com>
- summary: Dependabot left a canned comment on PR [[firstful/quartz#21]] (quartz-ecosystem group bump, 31 updates). The comment states the PR was built from a group rule, that closing it will not ignore these versions in future PRs, and points to `ignore` rules in dependabot.yml if the dependency should be excluded. Trigger was a PR open/close state change (`X-GitHub-Reason: state_change`, `X-GitHub-PullRequestStatus: closed`), not a request for action. No CI failure, CVE, review request, or deadline in the body. Link: https://github.com/firstful/quartz/pull/21#issuecomment-7995664268
- action-required: no (informational bot comment; no review, approval, merge, or code action requested)
- notes: Transactional GitHub mail (`X-GitHub-Reason: state_change`, `Precedence: list`), Cc Reed Sutliff <sutliff.reed@gmail.com> + state_change@noreply.github.com. Carries an RFC 8058 one-click `List-Unsubscribe` (HTTPS one-click + mailto) + `List-Unsubscribe-Post: List-Unsubscribe=One-Click`, but this is a dev notification, not marketing; To address is `quartz@noreply.github.com` (no "reed") so the auto-unsubscribe gate does not apply — intentionally NOT unsubscribed. Auth passes (DKIM d=github.com, DMARC/SPF/ARC) via Gmail forward to reed@ffilt.us. Sibling of UID 2477 (PR #17, same group) but distinct PR/message-id. No concrete household date/event → no `calendar/` note; no bill/purchase/money note. PR status closed per headers.

## 2026-12-23 — Dependabot bot comment on typescript-group bump PR #22 (UID 2710)

- date: 2026-12-23T14:09:37Z (Wed, 23 Dec 2026 06:09:37 -0800)
- sender: "dependabot[bot]" <notifications@github.com>
- to: firstful/quartz <quartz@noreply.github.com>
- subject: Re: [firstful/quartz] chore(deps-dev): bump typescript from 5.9.3 to 7.1.2 in the typescript group (PR #22)
- uid: 2710 (INBOX)
- message_id: <firstful/quartz/pull/22/c7995664659@github.com>
- summary: Dependabot left a canned comment on PR [[firstful/quartz#22]] (dev-dependency bump: typescript 5.9.3 → 7.1.2, typescript group). The comment states the PR was built from a group rule, that closing it will not ignore these versions in future PRs, and points to `ignore` rules in dependabot.yml if the dependency should be excluded. Trigger was a PR open/close state change (`X-GitHub-Reason: state_change`, `X-GitHub-PullRequestStatus: closed`), not a request for action. No CI failure, CVE, review request, or deadline in the body. Link: https://github.com/firstful/quartz/pull/22#issuecomment-7996564659
- action-required: no (informational bot comment; no review, approval, merge, or code action requested)
- notes: Transactional GitHub mail (`X-GitHub-Reason: state_change`, `Precedence: list`), Cc Reed Sutliff <sutliff.reed@gmail.com> + State change@noreply.github.com. Labels: dependencies; javascript. Carries an RFC 8058 one-click `List-Unsubscribe` (HTTPS one-click + mailto) + `List-Unsubscribe-Post: List-Unsubscribe=One-Click`, but this is a dev notification, not marketing; To address is `quartz@noreply.github.com` (no "reed") so the auto-unsubscribe gate does not apply — intentionally NOT unsubscribed. Auth passes (DKIM d=github.com, DMARC/SPF/ARC) via Gmail forward to reed@ffilt.us. Sibling of UID 2478 (PR #18, same typescript group) and UID 1865 (PR #10) but distinct PR/message-id. No concrete household date/event → no `calendar/` note; no bill/purchase/money note. PR status closed per headers.

## 2026-12-30 — Dependabot bot comment on ci-dependencies group PR #24 (UID 2974)

- date: 2026-12-30T19:55:55Z (Wed, 30 Dec 2026 11:55:55 -0800)
- sender: "dependabot[bot]" <notifications@github.com>
- to: firstful/quartz <quartz@noreply.github.com>
- subject: Re: [firstful/quartz] chore(deps): bump the ci-dependencies group with 6 updates (PR #24)
- uid: 2974 (INBOX)
- message_id: <firstful/quartz/pull/24/c8232870040@github.com>
- summary: Dependabot left a canned comment on PR [[firstful/quartz#24]] (chore(deps): bump the `ci-dependencies` group with 6 updates). The comment states the PR was built from a group rule, that closing it will not ignore these versions in future pull requests, and points to `ignore` rules in dependabot.yml if the dependencies should be excluded. Trigger was a PR open/close state change (`X-GitHub-Reason: state_change`; `X-GitHub-PullRequestStatus: closed`), not a request for action. No CI failure, CVE/vulnerability, review or approval request, or deadline in the body. Link: https://github.com/firstful/quartz/pull/24#issuecomment-8232870040
- action-required: no (informational bot comment; no review, approval, merge, or code action requested)
- notes: Transactional GitHub mail (`X-GitHub-Reason: state_change`, `Precedence: list`, `List-Id: firstful/quartz <quartz.firstful.github.com>`), Cc Reed Sutliff <sutliff.reed@gmail.com> + State change <state_change@noreply.github.com>. Carries an RFC 8058 one-click `List-Unsubscribe` (HTTPS one-click + mailto) + `List-Unsubscribe-Post: List-Unsubscribe=One-Click`, but this is a dev notification, not marketing; envelope To address is `quartz@noreply.github.com` (no "reed") so the auto-unsubscribe gate does not apply — intentionally NOT unsubscribed. Delivered via Gmail forward to reed@ffilt.us (Return-Path sutliff.reed+caf_=ingest=ffilt.us@gmail.com). Continuation of the established firstful/quartz ci-dependencies series (UID 2476 PR #16, UID 2712 PR #20) but a distinct PR/message-id. No concrete household date/event → no `calendar/` note; no bill/purchase/money note. PR status closed per headers.

## 2026-12-30 — Dependabot bot comment on typescript-group bump PR #26 (UID 2976)

- date: 2026-12-30T19:55:57Z
- sender: "dependabot[bot]" <notifications@github.com>
- to: firstful/quartz <quartz@noreply.github.com>
- subject: Re: [firstful/quartz] chore(deps-dev): bump typescript from 5.9.3 to 7.1.2 in the typescript group (PR #26)
- uid: 2976 (INBOX)
- message_id: <firstful/quartz/pull/26/c8232870931@github.com>
- summary: Dependabot left a canned comment on PR [[firstful/quartz#26]] (dev-dependency bump: typescript 5.9.3 → 7.1.2, typescript group). The comment states the PR was built from a group rule, that closing it will not ignore these versions in future PRs, and points to `ignore` rules in dependabot.yml if the dependencies should be excluded. Trigger was a PR open/close state change (`X-GitHub-Reason: state_change`, `X-GitHub-PullRequestStatus: closed`), not a request for action. No CI failure, CVE, review request, or deadline in the body. Link: https://github.com/firstful/quartz/pull/26#issuecomment-8232870931
- action-required: no (informational bot comment; no review, approval, merge, or code action requested)
- notes: Transactional GitHub mail (`X-GitHub-Reason: state_change`, `Precedence: list`), Cc Reed Sutliff <sutliff.reed@gmail.com> + State change@noreply.github.com; `X-GitHub-Recipient: reedsutliff`. Carries an RFC 8058 one-click `List-Unsubscribe` (HTTPS one-click + mailto) + `List-Unsubscribe-Post: List-Unsubscribe=One-Click`, but this is a dev notification, not marketing; To address is `quartz@noreply.github.com` (no "reed") so the auto-unsubscribe gate does not apply — intentionally NOT unsubscribed. Auth: DKIM d=github.com, DMARC/SPF/ARC pass, via Gmail forward to reed@ffilt.us. Continuation of the firstful/quartz Dependabot series — same typescript group as UID 2710 (PR #22, also 5.9.3 → 7.1.2, closed) and UID 2478 (PR #18); PR #26 is a fresh PR with distinct message-id. No concrete household date/event → no `calendar/` note; no bill/purchase/money note.

## 2026-12-30 — Dependabot bot comment on quartz-ecosystem group PR #25 (UID 2975)

- date: 2026-12-30T19:55:57Z
- sender: "dependabot[bot]" <notifications@github.com>
- to: firstful/quartz <quartz@noreply.github.com>
- subject: Re: [firstful/quartz] chore(deps): bump the quartz-ecosystem group with 31 updates (PR #25)
- uid: 2975 (INBOX)
- message_id: <firstful/quartz/pull/25/c8232870767@github.com>
- summary: Dependabot left a canned comment on PR [[firstful/quartz#25]] (group bump: quartz-ecosystem, 31 updates). The comment states the PR was built from a group rule, that closing it will not ignore these versions in future PRs, and points to `ignore` rules in dependabot.yml if the dependencies should be excluded. Trigger was a PR open/close state change (`X-GitHub-Reason: state_change`, `X-GitHub-PullRequestStatus: closed`), not a request for action. No CI failure, CVE, review request, or deadline in the body. Link: https://github.com/firstful/quartz/pull/25#issuecomment-8232870767
- action-required: no (informational bot comment; no review, approval, merge, or code action requested)
- notes: Transactional GitHub mail (`X-GitHub-Reason: state_change`, `Precedence: list`), Cc Reed Sutliff <sutliff.reed@gmail.com> + State change@noreply.github.com. Carries mailto + HTTPS one-click `List-Unsubscribe` headers, but this is a dev notification, not marketing; To address is `quartz@noreply.github.com` (no "reed") so the auto-unsubscribe gate does not apply — intentionally NOT unsubscribed. Auth: DKIM d=github.com, DMARC/SPF pass, via Gmail forward to reed@ffilt.us. Continuation of the firstful/quartz Dependabot series — same quartz-ecosystem group as UID 2711 (PR #21, closed) and UID 2477 (PR #17); sibling PRs #24 (UID 2974) and #26 (UID 2976) from the same 2026-12-30 close burst are ledgered separately. No concrete household date/event → no `calendar/` note; no bill/purchase/money note.
