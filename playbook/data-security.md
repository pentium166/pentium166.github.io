---
layout: default
title: Data Security
---
# 🔐 Data Security

**Focus:** Encryption, backups, access control, and privacy.

## Artifacts

### Hybrid Backup and Verified Recovery to Amazon S3

**Course:** NET-2220 - Server Management
**Semester:** Fall 2026
**Knowledge Area:** Data Security
**Crosscutting Concepts:** Availability, Integrity, Risk, Responsible AI
**Skills Demonstrated:** AWS S3 backup and restore, IAM instance roles (no stored access keys), hash-based integrity verification, hybrid cloud/on-premises backup, service-outage diagnosis from logs, CloudWatch monitoring, read-only automation scripting, incident runbook writing.

#### Overview
A full backup and recovery cycle across three sources, two cloud servers and one on-premises Linux environment, all landing in one S3 bucket and all verified by comparing a hash before and after restore, not just by confirming a copy exists.

#### What I Did
Backed up both EC2 servers and a local on-premises Linux environment (WSL Debian, since the original laptop VM from a previous course was no longer available) into one S3 bucket, using each EC2 instance's own IAM role instead of stored access keys. Restored every one of the three sources to a new location and confirmed the restored file's hash matched the original exactly, proving the data came back intact, not just that a file with the same name existed. Deliberately caused one restore to fail (a local permission error, not an IAM error) and diagnosed, fixed, and retested it. Reproduced one real fault on each platform from log evidence, an nginx configuration typo on Linux and a disabled web service on Windows, in both cases reading the actual log output first to identify the cause before changing anything, then fixing the smallest thing and retesting. Read CloudWatch CPU and network graphs and tied a visible spike to the actual backup activity that caused it. Extended the Milestone 2 health scripts into backup-and-check scripts that perform a real backup, check real service and storage state, and report PASS or FAIL with a named reason, tested in both directions. Wrote a recovery runbook for each platform aimed at an administrator who has never seen these servers before.

#### Evidence
![](image6.png)
![](image7.png)

#### AI Use & Verification
Asked an AI assistant to extend the existing health scripts into backup-and-check scripts from a plain description of what each should do: back up to S3 under a dated prefix, check the web service, check free space, and exit 0 for PASS or 1 for FAIL. Reviewed before running either script. Tested both the PASS and the FAIL path on each platform by deliberately stopping the web service and confirming the script correctly named it as the failure reason, then restarted the service and confirmed PASS again. Every diagnosis, hash comparison, and pass/fail result in this artifact came from commands I ran myself against the real servers.

#### What I Learned
"Backed up" and "recoverable" are not the same claim. A backup that has never been restored and hash-verified is an assumption, not a fact. The one deliberately failed restore also taught me to tell an OS permission error apart from an IAM or role error before trying to fix either one, since the wrong fix for one does nothing for the other.

#### Cybersecurity Connection
This is the Availability and Integrity legs of the CIA triad in direct practice. A backup protects availability only if it is both actually restorable and verified byte-for-byte, which is exactly what hash comparison proves and a backup job's success message alone does not. Using the instance role instead of stored access keys also removes a common credential-theft target, since there is no long-lived key sitting on either server to steal.

#### Professional Connection
Backup and recovery verification, incident diagnosis from logs, and handoff-ready runbooks are core responsibilities for systems administrators, SRE and cloud operations roles, and the first thing an incident responder or auditor checks after any data-loss event: not whether a backup job ran, but whether anyone has ever proven it can be restored.
