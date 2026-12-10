---
layout: default
title: Connection Security
---
# 🌐 Connection Security

**Focus:** Networking, protocols, firewalls, and wireless security.

## Artifacts

### Secured Web and File Services on Windows Server and Linux

**Course:** NET-2220 - Server Management
**Semester:** Fall 2026
**Knowledge Area:** Connection Security
**Crosscutting Concepts:** Confidentiality, Availability, Risk, Responsible AI
**Skills Demonstrated:** Linux (firewalld) and Windows host firewall administration, AWS security group scoping, defense-in-depth testing (cloud + host layers), web service deployment (nginx/IIS), SMB share permissioning, read-only health-check scripting, service-outage diagnosis.

#### Overview
A web service on each platform (nginx on Linux, IIS on Windows) locked down with two independent, layered controls, an AWS security group and the host's own firewall, proven by actually toggling each layer and confirming the service goes unreachable and then reachable again.

#### What I Did
Deployed and tested a simple web page on both the Linux and Windows servers, then restricted access so only my own current IP address could reach HTTP on either box, at both the cloud (AWS security group) and host (firewalld / Windows Firewall) layers. Removed any rule left open to everyone. Proved the host-firewall layer on its own by removing the `http` service from firewalld's running configuration. The exact same external request that previously succeeded then timed out, and restoring it worked again. Attached, formatted, and mounted a dedicated data volume on each server, and confirmed it survives a remount, not just that it mounted once. Wrote a read-only health-check script per platform that reports real service, storage, and port status instead of a fixed PASS/FAIL. When the web service stopped mid-testing, diagnosed it from the service status and system log, ruling out a configuration error since the log showed a clean prior start, then restarted it and re-confirmed the page loaded again.

#### Evidence
![](images/image1.png)
![](images/image2.png)
![](images/image3.png)

#### AI Use & Verification
Asked an AI assistant to help draft the two read-only health-check scripts from a plain description of what each should check (service status, free disk space, listening ports). Deliberately non destructive tasks. Reviewed every line before running either script, ran them against the real servers, and compared the output to what I already knew was true (which services were running, which volume existed) before trusting the result. Every security test and pass/fail result in this artifact came from commands I ran myself.

#### What I Learned
That "it's blocked" is a claim worth proving twice. A security group rule and a host firewall rule are two separate, independently-failing controls, and testing only one is exactly how a misconfiguration goes unnoticed. A clean shutdown in a log, not a crash, not a config error, is itself useful diagnostic evidence. It tells you what isn't the cause before you go looking further.

#### Cybersecurity Connection
This is defense in depth. An attacker who gets past one layer, say a too-broad security group left open by mistake, still has to get past the host firewall and the service's own access controls. Testing each layer independently, rather than trusting that "the page loads" means every layer is correctly configured, is exactly how a misconfigured single layer gets caught before it becomes an incident.

#### Professional Connection
This is routine work for a systems or cloud administrator: deploying a service, scoping its network exposure at every layer that offers one, and proving, not just assuming, that a security control actually does what it's supposed to when it's challenged.
