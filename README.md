# SOC Honeypot & SIEM Integration Lab

## Project Overview
This project demonstrates the design and implementation of an end-to-end security monitoring and automated incident response pipeline. By deploying a honeypot, I established a controlled environment to detect, visualize, and automatically respond to unauthorized access attempts in real-time.

## Architecture
The lab utilizes a multi-platform architecture to simulate professional SOC workflows:
**OpenCanary (Ubuntu VM) -> Universal Forwarder -> Splunk SIEM (Windows Host) -> SMTP Alerting**

*   **OpenCanary:** Acts as a low-interaction honeypot on an Ubuntu VM to capture network probes and brute-force attempts.
*   **Splunk Universal Forwarder:** Configured to tail honeypot logs and securely forward data to the SIEM.
*   **Splunk SIEM:** Centralizes log indexing and provides real-time security dashboards.
*   **Automated Response:** Configured SMTP integration for real-time security alerts (SOAR workflow).

## Key Skills
*   **Log Management:** Configuring and maintaining Universal Forwarders for secure log ingestion.
*   **SPL (Splunk Processing Language):** Building search queries for threat detection and visualization.
*   **Linux System Administration:** File permissions, service management, and attack simulation via shell.
*   **Network Security:** Monitoring TCP/IP traffic and identifying malicious scanning patterns.
*   **Incident Response:** Configuring SMTP/TLS for automated security notifications.

## Lab Visualization & Evidence

### 1. SIEM Dashboard
![Dashboard](dashboard.png)
*Centralized monitoring dashboard providing visibility into attack frequency, service targeting, and threat distribution.*

### 2. Automated Alerting
![Alert](alert.jpg)
*Real-time security notification received via SMTP, demonstrating automated incident response.*

### 3. Data Ingestion Verification
![DataFlow](stats.png)
*Validation of log pipeline integrity confirming successful data flow from the honeypot to the SIEM.*

## Attack Simulation & Testing
To validate the detection pipeline, I simulated common attack vectors directly from the Ubuntu VM terminal:

![Attack](attack.jpg)

**SSH Brute Force Simulation:**
```bash
echo '{"logdata": {"msg": {"logdata": "SSH"}}, "src_host": "1.2.3.4"}' >> /var/tmp/opencanary.log