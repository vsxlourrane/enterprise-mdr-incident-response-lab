# Splunk SPL Queries — MDR Investigation

Author: Lourrane Xavier  
Role: Junior MDR Analyst  

---

# Objective

This document contains Splunk SPL queries used during incident triage and investigation.

Scenario:

Suspicious RDP login detected.

---

# 1 — Detect Successful Logins

index=wineventlog EventCode=4624

| table _time, host, user, src_ip, Logon_Type

| sort -_time

---

# Explanation:

EventCode 4624 = Successful login

Used to identify when login occurred.

---

# 2 — Detect Failed Login Attempts

index=wineventlog EventCode=4625

| stats count by src_ip, user

| sort -count

---

# Explanation:

Multiple failed attempts may indicate brute force attack.

---

# 3 — Detect RDP Logins

index=wineventlog EventCode=4624 Logon_Type=10

| table _time, host, user, src_ip

---

# Explanation:

Logon_Type 10 = Remote Desktop

Critical for detecting remote access.

---

# 4 — Detect Privileged Logins

index=wineventlog EventCode=4672

| table _time, user, host

---

# Explanation:

EventCode 4672 = Admin privileges assigned

High risk activity.

---

# 5 — Detect Suspicious IP Activity

index=wineventlog

| stats count by src_ip

| sort -count

---

# Explanation:

Helps identify most active IPs.

---

# Investigation Example

Suspicious IP detected:

185.243.115.84

Query used:

index=wineventlog src_ip=185.243.115.84

---

# Result

Multiple failed logins followed by successful login.

Incident escalated.

---

# Skills Demonstrated

• SIEM Investigation

• Incident Triage

• Threat Hunting

• Log Analysis

• MDR Workflow