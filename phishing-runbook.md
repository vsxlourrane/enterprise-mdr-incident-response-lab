# Phishing Incident Response Runbook

Author: Lourrane Xavier  
Role: Junior MDR Analyst  

---

# Objective

This runbook provides a standardized procedure for detecting, analyzing, and responding to phishing incidents.

---

# Definition

Phishing is a cyber attack that uses fraudulent emails, messages, or websites to trick users into revealing sensitive information or executing malicious actions.

---

# Detection Sources

Phishing incidents may be detected from:

• SIEM alerts (Microsoft Sentinel / Splunk)

• Email security tools

• User reports

• Suspicious login alerts

• Antivirus alerts

---

# Common Indicators of Compromise (IOCs)

• Suspicious sender email address

• Unknown attachments

• Malicious links

• Login attempts from unusual IP addresses

• Multiple failed login attempts

• Impossible travel login alerts

---

# Initial Triage Procedure

Step 1:

Identify the affected user

---

Step 2:

Collect phishing email evidence

Information to collect:

• Sender email

• Subject line

• Attachment name

• URL links

• Timestamp

---

Step 3:

Check if the user clicked the link

Verify:

• Login logs

• Event ID 4624

• Event ID 4625

---

Step 4:

Check for suspicious IP addresses

Use SIEM query:

Example:

Splunk:

index=wineventlog user="username"

---

# Investigation Procedure

Determine:

• Was the email malicious?

• Did the user click the link?

• Were credentials entered?

• Was there unauthorized login?

---

# Incident Classification

Severity Levels:

Low → Phishing email received but not opened

Medium → Link clicked but no login detected

High → Credentials entered

Critical → Unauthorized access confirmed

---

# Containment Actions

Immediately:

• Disable affected account

• Reset password

• Block malicious IP

• Block malicious domain

• Remove phishing email from inboxes

---

# Eradication Actions

• Run antivirus scan

• Remove malicious files

• Check persistence mechanisms

---

# Recovery Actions

• Re-enable account safely

• Enable MFA

• Monitor for suspicious activity

---

# Escalation Procedure

Escalate to:

Level 2 MDR Analyst

If:

• Unauthorized login detected

• Malware infection confirmed

• Data breach suspected

---

# Lessons Learned

After incident resolution:

• Provide user awareness training

• Improve email filtering

• Improve detection rules

---

# MITRE ATT&CK Mapping

Technique:

T1566

Technique Name:

Phishing

---

# Documentation Requirements

Record:

• Incident summary

• Timeline

• Evidence

• Actions taken

---

# Skills Demonstrated

• Incident Response

• SIEM Analysis

• Threat Investigation

• MDR Operations

• Cybersecurity Monitoring