---
layout: default
title: System Security
---
# 🖥️ System Security

**Focus:** Operating systems, virtualization, hardening, and logging.

## Artifacts

### Role-Based Access Baseline on Windows Server and Linux (AWS EC2)

**Course:** NET-2220 - Server Management
**Semester:** Fall 2026
**Knowledge Area:** System Security
**Crosscutting Concepts:** Confidentiality, Risk, Responsible AI
**Skills Demonstrated:** Linux and Windows local account/group administration, NTFS and POSIX permission design, least-privilege access control, account lifecycle management (disabling/retiring an account), identity-specific access testing, AWS EC2/IAM fundamentals.

#### Overview
A matched identity-and-access baseline built on paired Linux and Windows Server EC2 instances, enforcing the same least-privilege role model (Reader / Operator / disabled Retired account) on both operating systems and proving it with ten identity-specific access tests.

#### What I Did
Built two role groups and three test accounts on each OS (Amazon Linux 2023 and Windows Server 2022), then set folder ownership/ACLs so a Reader can read a "Published" folder but not write to it or see a separate "Working" folder, while an operator (who is also a reader) can create and modify files in Working — and neither role is an administrator. A third account was deliberately disabled and expired to represent an off-boarded user. I then signed in as each test identity in turn (never as the built-in administrator account) and ran ten access tests covering every cell of that matrix on both platforms, capturing the actual identity, hostname, and timestamp with every result. I also deliberately broke one working permission (removed a user from its role group), diagnosed the cause from the resulting error and the folder's ownership, applied the smallest possible fix, and confirmed the same test passed again afterward.

#### Evidence
(pentium166.github.io/images/image1.png)
(pentium166.github.io/images/image2.png)
(pentium166.github.io/images/image3.png)

#### AI Use & Verification
I used an AI assistant to draft a single read-only audit command that checked, in one pass, whether all three test accounts' group memberships and both folders' ownership/permissions matched the intended access matrix, before I ran the ten identity-specific tests by hand. I verified it by comparing its output directly against the actual `id`/`icacls` results on both live servers — it matched on the first run, so nothing needed correcting. I did not let AI write or fabricate any test result, explanation, or evidence capture; every pass/fail result in this artifact came from a command I ran myself as the actual test identity.

#### What I Learned
That "least privilege" is enforceable with very few primitives. One group per role, one folder per sensitivity level, and that the two most common failure modes (a user in the wrong group, or a stale/forgotten account) are both one-line, auditable fixes once you know to check group membership and account status rather than assuming a permission bit is wrong.

#### Cybersecurity Connection
This is the role-based access control (RBAC) model attackers specifically try to defeat through privilege escalation and dormant-account abuse. Disabling and expiring an unused account (rather than just "not using" it) closes a real attack surface: a stale, still-enabled account is a standing credential-stuffing and lateral-movement target.

#### Professional Connection
System administrators, help-desk/identity teams, and junior security analysts all build and audit access baselines like this one. It's the same skill used when onboarding/off-boarding employees, segmenting shared drives, or responding to an auditor's access-review request.
