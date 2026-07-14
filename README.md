TryHackMe Write-up: Introduction to Defensive Security

Platform: TryHackMe
Room: Introduction to Defensive Security
Category: Blue Team | Security Operations Center (SOC) | Defensive Security
Difficulty: Beginner
Status: ✅ Completed

Overview

This room introduced the core principles of Defensive Security, focusing on how organizations protect their systems from cyber threats through prevention, detection, analysis, and incident response.

The practical exercise simulated the responsibilities of a Security Operations Center (SOC) Analyst, where I investigated security alerts, identified malicious activity, validated threat intelligence, escalated the incident, and implemented a firewall rule to block an attacker.

Learning Objectives

Upon completing this room, I gained practical understanding of:

Defensive Security concepts
Blue Team responsibilities
Security Operations Center (SOC) workflow
Threat Intelligence
Digital Forensics and Incident Response (DFIR)
Malware Analysis fundamentals
Security Information and Event Management (SIEM)
Alert investigation
IP reputation analysis
Incident escalation
Firewall rule implementation
Defensive Security Concepts Covered
Preventing Attacks

Preventive security controls reduce the likelihood of successful attacks by implementing:

User security awareness training
Asset management
System updates and patching
Firewalls
Intrusion Prevention Systems (IPS)
Detecting Attacks

Detection mechanisms help identify malicious activity through:

Security logging
Network monitoring
SIEM platforms
Threat Intelligence
SOC monitoring
Security Operations Center (SOC)

The room explained how a SOC continuously monitors an organization's infrastructure to detect and respond to cyber threats.

SOC responsibilities include:

Monitoring security alerts
Investigating suspicious activity
Identifying vulnerabilities
Detecting unauthorized access
Responding to security incidents
Threat Intelligence

Threat Intelligence involves collecting and analyzing information about attackers to better defend an organization.

Key activities include:

Collecting security data
Processing logs
Analyzing attacker behavior
Understanding Tactics, Techniques and Procedures (TTPs)
Predicting future attacks
Digital Forensics & Incident Response (DFIR)

The room introduced the DFIR lifecycle.

Digital Forensics

Evidence sources include:

File systems
Memory
System logs
Network logs
Incident Response Process
Preparation
Detection & Analysis
Containment
Eradication
Recovery
Post-Incident Review
Malware Analysis

The room introduced common malware categories:

Virus
Trojan Horse
Ransomware

Analysis approaches:

Static Analysis
Dynamic Analysis
Practical Scenario
Scenario

I assumed the role of a SOC Analyst responsible for protecting a financial institution.

The organization uses a Security Information and Event Management (SIEM) platform that aggregates security logs and generates alerts requiring investigation.

My objective was to determine whether any alerts represented genuine malicious activity and respond appropriately.

Task 1 — Review SIEM Dashboard
Objective

Review incoming SIEM alerts and determine whether suspicious activity exists.

Actions Performed
Opened the SIEM dashboard.
Reviewed recent security events.
Distinguished informational events from suspicious events.
Identified repeated SSH authentication activity originating from the same external IP address.
Important Alerts
Time	Event
Successful SSH authentication	143.110.250.149
Unauthorized SSH connection attempt	143.110.250.149
User John Doe successful login	Normal activity
Multiple failed logins by John Doe	Benign (likely forgotten password)
Password expired event	Informational
Purpose

To learn how SOC analysts differentiate between normal user behavior and indicators of compromise.

Result

Successfully identified the suspicious IP address:

143.110.250.149
Screenshot

Insert Screenshot Here

SIEM Dashboard showing suspicious alerts.

Task 2 — Investigate IP Reputation
Objective

Determine whether the identified IP address is malicious using threat intelligence.

Actions Performed
Submitted the IP address to the provided IP reputation tool.
Reviewed threat intelligence information.
Findings
Property	Value
IP Address	143.110.250.149
Reputation	Malicious
Confidence	100%
ISP	China Mobile Communications Corporation
Country	China
City	Zhenjiang, Jiangsu
Purpose

To verify whether the observed network activity represents a legitimate threat before escalating the incident.

Result

The IP was confirmed as malicious with 100% confidence.

Screenshot

Insert Screenshot Here

IP reputation lookup confirming the malicious IP.

Task 3 — Escalate the Incident
Objective

Escalate the confirmed security incident to the appropriate authority.

Actions Performed

Reviewed available staff members:

Dominick Nash — Sales Executive
Nadia Watson — Security Consultant
Carolyn Stone — Information Security Architect
Will Griffin — SOC Team Lead

Selected:

Will Griffin (SOC Team Lead)

Purpose

To demonstrate the importance of following an organization's incident response chain of command.

Result

Incident successfully escalated to the SOC Team Lead.

Screenshot

Insert Screenshot Here

SOC escalation screen.

Task 4 — Block the Malicious IP
Objective

Prevent additional unauthorized access attempts.

Actions Performed
Opened the firewall management interface.
Added the malicious IP address to the firewall block list.

Blocked IP:

143.110.250.149
Purpose

To contain the incident and prevent further communication from the malicious host.

Result

The firewall successfully blocked the attacker.

Screenshot

Insert Screenshot Here

Firewall block list after adding the malicious IP.

Challenge Completion

After successfully blocking the malicious IP, the room returned the completion flag.

THM{THREAT-BLOCKED}
Screenshot

Insert Screenshot Here

Challenge completion screen displaying the flag.

Skills Demonstrated
Defensive Security
Blue Team Operations
SOC Monitoring
SIEM Investigation
Security Alert Analysis
Threat Intelligence
IP Reputation Analysis
Incident Escalation
Firewall Management
Incident Response
Security Documentation
Critical Thinking
Key Takeaways

This room reinforced several essential concepts used daily by SOC analysts.

1. Not Every Alert Is an Attack

A security alert should never be treated as malicious without investigation. Context and evidence are critical before taking action.

2. Threat Intelligence Supports Better Decisions

IP reputation services help validate whether suspicious activity is associated with known malicious infrastructure.

3. Proper Escalation Matters

Security incidents should follow established reporting procedures to ensure the appropriate personnel coordinate the response.

4. Containment Is a Critical Phase

Blocking malicious IP addresses at the firewall helps prevent attackers from maintaining or regaining access.

5. Documentation Is Essential

Every stage of the investigation—from alert review through containment—should be documented to support incident reporting and future investigations.

Outcome

Successfully completed the TryHackMe Introduction to Defensive Security room by:

Investigating SIEM alerts
Identifying malicious activity
Performing threat intelligence analysis
Escalating the incident correctly
Blocking the attacker via firewall
Completing the simulated SOC incident response workflow
Technologies & Concepts Used
Category	Tools / Concepts
SIEM	Security Information and Event Management
Threat Intelligence	IP Reputation Analysis
Defensive Security	Blue Team Operations
Incident Response	Detection, Escalation, Containment
Network Security	Firewall Rules
SOC	Alert Monitoring & Investigation
About This Project

This repository documents my hands-on cybersecurity labs completed through TryHackMe as part of my Blue Team learning journey. Each write-up demonstrates practical investigation techniques, incident response workflows, and security analysis skills while maintaining professional documentation standards suitable for recruiters and hiring managers.
