# Windows-Security-Logs-and-Linux-Auth-Log


## Overview
This repository documents a four-part hands-on lab series focused on analyzing host and network logs across Windows and Linux environments. The exercises build practical skills for both **IT Support troubleshooting** (diagnosing failed logins, account lockouts, and blocked connections) and **Security Operations** (detecting brute-force attempts, privilege misuse, and network scans).

> **Note:** All exercises in this repository were completed in a self-built lab environment for hands-on training and documentation.

---

## Lab Modules

| Project | Topic | Core Focus |
| :--- | :--- | :--- |
| **[Project 1](./Project-1)** | Introduction to Log Analysis | Log structures, timestamps, event severity, and systematic triage methodology |
| **[Project 2](./Project-2)** | Windows Security Logs | Analyzing Windows Event Viewer logs (logon successes/failures, account events, privilege usage) |
| **[Project 3](./Project-3)** | Linux Auth Log | Investigating `/var/log/auth.log` for SSH logins, failed authentication attempts, and `sudo` activity |
| **[Project 4](./Project-4)** | Network Attack Detection with UFW | Interpreting Uncomplicated Firewall (UFW) logs to identify blocked traffic and network scanning patterns |

---

## Project Breakdown

### Project 1: Introduction to Log Analysis
* Fundamentals of how operating systems and services record activity.
* Reading raw log entries (timestamps, hostnames, services, source IPs, and status codes).
* Establishing a structured approach to separate normal baseline noise from anomalies.

### Project 2: Log Analysis Basics – Windows Security Logs
* Navigating **Windows Event Viewer** (`Security` log channel) to filter and correlate events.
* Identifying key authentication and account activity (e.g., successful vs. failed logons, logon types, and privilege assignments).
* Practical application for diagnosing user login failures and suspicious endpoint access.

### Project 3: Log Analysis Basics – Linux Auth Log
* Reviewing authentication records stored in `/var/log/auth.log` using Linux CLI tools (`grep`, `less`, `tail`, `awk`).
* Tracking valid and failed SSH authentication attempts, invalid usernames, and `sudo` privilege elevation events.
* Identifying brute-force login patterns from external or unauthorized source IPs.

### Project 4: Log Analysis Basics – Network-Based Attack Detection Using UFW
* Understanding **UFW (Uncomplicated Firewall)** log formatting (`SRC`, `DST`, `PROTO`, `SPT`, `DPT`, `[UFW BLOCK]`).
* Analyzing blocked inbound connection attempts to spot port scans and unauthorized service probing.
* Translating firewall log findings into actionable host-level troubleshooting and hardening steps.

---

## Tools & Skills Practiced
* **Windows:** Event Viewer, Windows Security Event Logs
* **Linux:** `/var/log/auth.log`, UFW Firewall Logs, CLI text filtering (`grep`, `awk`, `tail`)
* **Core Skills:** Authentication troubleshooting, baseline vs. anomaly analysis, brute-force & scan identification, technical documentation

---

## Author
**Sachin Patil** – IT Support & M365 Administration | Microsoft SC-200 & CompTIA Security+  
[GitHub Profile](https://github.com/sachinpatil-soc)
