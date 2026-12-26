# ClickFix Incident Investigation

> **Organization:** NextGen Financial Solutions  
> **Primary Threat:** ClickFix Overlay & Custom Infostealer (`VodkaStealer`)  
> **Data Source:** Splunk Endpoint & Network Logs  

---

## Executive Summary

NextGen Financial Solutions' Security Operations Center (SOC) flagged anomalous **PowerShell** activity on an employee workstation during routine monitoring. Initial triage traced the activity back to a legitimate external website compromised with a **ClickFix overlay**—a fake CAPTCHA verification prompt that silently copies a malicious command to the visitor's clipboard and instructs them to paste it into the **Windows Run** dialog.

Before the incident response team could contain the threat, the attacker achieved the following:
* Escalated privileges within the environment
* Moved laterally across the corporate network
* Deployed a custom infostealer dubbed **`VodkaStealer`** across multiple endpoints

Evidence indicates that sensitive data—including **browser credentials**, **cryptocurrency wallet files**, and **internal documents**—was collected, staged, and exfiltrated to an external server.

---



## Investigation Objectives

### 1. Initial Access & Execution
* [ ] Establish the initial access vector and execution mechanism.
* [ ] Identify the initially compromised workstation and user.
* [ ] Reconstruct malicious process execution and payload delivery.

### 2. Privilege Escalation & Lateral Movement
* [ ] Determine how elevated privileges were obtained.
* [ ] Identify lateral movement across the corporate network.

### 3. Malware Deployment & Impact
* [ ] Establish the scope of `VodkaStealer` deployment.
* [ ] Identify compromised systems and user accounts.

### 4. Collection & Exfiltration
* [ ] Investigate sensitive data collection and staging.
* [ ] Determine the extent of data exfiltration.

### 5. Threat Intelligence & Remediation
* [ ] Extract actionable indicators of compromise (IoCs).
* [ ] Develop detection and remediation recommendations.
