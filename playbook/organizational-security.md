---
layout: default
title: Organizational Security
---
# 🏢 Organizational Security

**Focus:** Governance, risk management, compliance, and incident response.

## Artifacts

### Operational Handoff of an Integrated Windows and Linux Environment

**Course:** NET-2220 - Server Management  
**Semester:** Fall 2026  
**Knowledge Area:** Organizational Security  
**Crosscutting Concepts:** Systems Thinking, Risk, Availability, Responsible AI  
**Skills Demonstrated:** Full-environment retesting, least-privilege access verification, firewall allow/deny/restore testing, backup restore with hash verification, failure diagnosis from logs and event IDs, operational runbooks, handoff documentation, AI oversight.

#### Overview
A handoff package for a two-server environment (one Linux, one Windows), backed by a complete retest of access, services, network controls, recovery and automated checks. It lets another administrator operate and recover the servers without having built them.

#### Summary for Non-Technical Readers
Two small cloud servers each publish a team web page and hold team files. Only approved accounts can open the files, some can only read them, and a departed-user test account cannot sign in. Copies of the files are kept in separate cloud storage and can be brought back unchanged. A simple check reports pass or fail and says why. Someone still has to run that check, and restored files need their access limits applied again.

#### What I Did
- Retested ten access cases across both servers, plus web and file-share access.
- Blocked and restored web access at each server's firewall while keeping remote administration open.
- Restored files from cloud storage on both servers and matched SHA-256 hashes.
- Ran the backup-and-check script on each server for a pass, a deliberate failure with the web service stopped, and recovery.
- Found that restored files were readable by accounts that were denied the originals, on both servers. Cloud object storage kept the contents but not the permissions. Restricted the restore folders, retested, and updated the recovery runbooks.
- Diagnosed two locked test accounts from Windows security events (4625 and 4740): a wrong password had been retried until the lockout threshold was reached. Reset the test passwords and unlocked them, leaving the lockout policy in place.
- Wrote the handoff: environment summary, access matrix, services and ports, backup and restore, monitoring, limitations and next steps, and a manager summary.

#### Evidence
![A read-only test account reading the published file and being denied the working folder](/playbook/image8.png)
![Matching SHA-256 hashes for an original file and its restored copy](/playbook/image9.png)
![The backup-and-check script reporting FAIL with the web service stopped](/playbook/image10.png)

#### AI Use & Verification
I used Claude, an AI assistant. It ran the Linux retests over SSH, wrote the Windows retest script that I ran on the server, found the restore-permission gap by following my recovery steps, and drafted the handoff and this write-up. Results were checked against real command output: permission errors, HTTP responses, matching hashes and Windows event codes. One AI mistake mattered: the first Windows script kept retrying a rejected password and helped lock two test accounts. It was changed to check the password once before testing. No classmate was available for peer review; an AI walkthrough of the recovery steps was used instead and is not a substitute for a human reviewer.

#### What I Learned
A restore is not finished when the hashes match. Permissions are part of the data's protection, and a recovery procedure has to put them back. A retest also has to be safe to get wrong: automation that repeats a failed sign-in can cause the outage it was meant to detect.

#### Cybersecurity Connection
World-readable restore copies are a way around least privilege that an insider or intruder could use without breaking any permission on the original files. Account lockout slows password guessing, and the same events that record an attack explained an administrative mistake.

#### Professional Connection
Systems administrators, cloud operations staff, incident responders and auditors depend on handoffs like this: what is running, who has access, how to tell it is broken, and a recovery procedure that has actually been tried.
