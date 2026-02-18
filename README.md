# 🛡️ Incident Log Analysis Simulation (Kali Linux)

## 📌 Project Overview

This project demonstrates a beginner-friendly cybersecurity incident response simulation using Kali Linux.
The goal was to analyze a suspicious authentication log, identify Indicators of Compromise (IOCs), detect anomalies, and prepare a professional incident report following basic SOC analyst workflow.

---

## 🎯 Objectives

* Create and analyze a simulated suspicious log file
* Detect unauthorized login attempts and suspicious activity
* Identify Indicators of Compromise (IOCs)
* Document investigation findings
* Prepare a structured incident response report

---

## 🛠️ Tools Used

* Kali Linux Terminal
* Linux Commands (`cat`, `grep`, `wc`, `nano`)
* Basic Log Analysis Techniques

---

## 📂 Project Structure

```
incident_simulation/
│
├── logs/
│   └── suspicious_log.txt          # Original simulated log file
│
├── analysis/
│   ├── detected_anomalies.txt      # List of suspicious activities
│   └── findings_notes.txt          # Investigation reasoning and analysis
│
├── report/
│   └── incident_report.txt         # Final incident response report
│
├── screenshots/                    # Evidence screenshots of each step
│
└── README.md                       # Project documentation
```

---

## 🔎 Incident Summary

The log analysis revealed:

* Multiple failed login attempts from external IP **185.243.115.84**
* Successful login from the same IP after brute-force attempts
* Download of suspicious file **malware.exe**
* Creation of unauthorized account **backup_admin**
* Privilege escalation granting admin rights

This sequence suggests a **system compromise via brute-force attack followed by persistence setup**.

---

## 🚨 Indicators of Compromise (IOCs)

* Malicious IP: `185.243.115.84`
* Suspicious File: `malware.exe`
* Unauthorized Account: `backup_admin`

---

## 📖 Learning Outcomes

* Basic Linux command-line investigation workflow
* Understanding of brute-force attack patterns
* Log filtering using grep
* Incident documentation practices
* Beginner SOC analyst methodology

---

## ⚠️ Disclaimer

This project is a **safe educational simulation** created for learning cybersecurity fundamentals.
No real systems, networks, or malware were used.

---

## 👨‍💻 Author

**Ds**
Founder of CyberDome
IITM Student

---

## ⭐ If you found this useful

Consider starring the repository to support the project and future cybersecurity learning resources.
