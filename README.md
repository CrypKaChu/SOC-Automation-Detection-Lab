# SOC Home Lab: Detection Engineering & Automation

This project documents the end-to-end deployment of a virtualised Security Operations Centre (SOC) home lab. The environment is designed to simulate real-world adversarial attacks against segmented targets to validate detection logic and SOAR automation workflows.

## 🚀 Project Roadmap
To follow the build process or replicate the lab, navigate through the following modules:

1. **[01. Setup & Architecture](./01_Setup_Architecture/)**: Network segmentation, Proxmox configuration, and core service deployment (Wazuh/Suricata).
2. **02. Custom Detection Rules**: (Coming Soon) SIEM rule tuning and custom Suricata signatures.
3. **03. n8n Automation Workflows**: (Coming Soon) Implementing Active Response and alert enrichment.
4. **04. Attack Scenarios & Logs**: (Coming Soon) Documented adversarial simulations and their corresponding telemetry.

## 🛠️ Core Stack
* **Hypervisor**: Proxmox VE 8.x
* **SIEM**: Wazuh
* **IDS**: Suricata
* **Automation**: n8n
* **Targets**: Windows 10, OWASP Juice Shop
* **Attacker**: Kali Linux