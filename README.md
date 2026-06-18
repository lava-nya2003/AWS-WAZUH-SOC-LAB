# Cloud-Native SIEM Deployment: Building a Standalone Wazuh SOC Lab on AWS

## 📌 Project Overview
This repository documents the architecture, implementation, and verification of an enterprise-grade Security Operations Center (SOC) home lab deployed in a cloud environment. The core objectives of this deployment were to implement a standalone **Wazuh SIEM Engine** on an AWS cloud instance, establish secure log ingestion pipelines, and actively simulate advanced adversary behavior to validate live detection capabilities.

### 🛠️ Core Technology Stack
*   **Cloud Infrastructure:** Amazon Web Services (AWS) EC2
*   **Operating System:** Ubuntu Server 
*   **SIEM Platform:** Wazuh Core Manager & Web Dashboard
*   **Data Collection Pipeline:** Elastic Filebeat Log Shipper
*   **Security Framework Alignment:** MITRE ATT&CK Matrix

---

## 🏗️ Phase 1: Infrastructure Deployment & Elastic Cloud Scaling
The environment was provisioned using an Ubuntu Server image on AWS EC2. During the massive unpack and indexing stage of the database architecture, the system hit storage threshold limitations, which risked causing system deadlocks. 

<img width="1912" height="810" alt="Screenshot 2026-06-18 125509" src="https://github.com/user-attachments/assets/aa716bed-f2bc-411f-854d-8bc5ebbb0628" />
(AWS EC2 Security Group configurations specifying the required inbound firewall rules for SIEM traffic)



Instead of tearing down the instance, I performed a **live infrastructure modification** within the AWS EBS console—dynamically scaling the storage allocation on-the-fly from an 8 GiB layout up to a **20 GiB gp3 volume** with optimized throughput without terminating the instance or incurring data state corruption.

### 💽 Linux Filesystem Expansion Verification

After increasing the volume block size in the AWS console, I executed partition manipulation tools within the terminal to extend the root partition mapping (`/dev/root`) live, instantly expanding the available filesystem allocation from 6.7G up to 19G without requiring a system reboot.

<img width="1191" height="347" alt="Screenshot 2026-06-18 162817" src="https://github.com/user-attachments/assets/3f07e3a5-02dd-45cc-b1b3-9ee7bf2a7562" />


(Terminal output demonstrating the successful use of growpart and resize2fs to expand the root filesystem live from 93% utilization down to a stable 34%)

<img width="1917" height="821" alt="Screenshot 2026-06-18 124832" src="https://github.com/user-attachments/assets/1421c1fb-9588-4a77-9047-6a699646ef9e" />





 Finalized 20 GiB gp3 storage expansion verification inside the AWS EBS management interface.

 
## 🛑 Phase 2: Ingestion Pipeline Remediation & Syntax Verification

During the initial deployment of the SIEM components, the installation process abruptly halted due to a critical system-level fault. The automated scripts failed to unpack the required database elements because the local filesystem had reached 100% capacity before the volume modification was completed.

<img width="1221" height="731" alt="Screenshot 2026-06-18 131206" src="https://github.com/user-attachments/assets/188dc553-b3a3-4889-9e4d-7098fa76bb37" />

<img width="1911" height="778" alt="Screenshot 2026-06-18 131250" src="https://github.com/user-attachments/assets/269aa53b-fdb2-495e-84ac-aa80a84901c2" />





(Terminal error showing the dpkg package manager failing to extract and configure dependencies due to an out-of-storage error.)





Upon navigating to the initial web portal setup, a critical integration blockage was detected at the storage database index layer.



## Web console initialization failure due to missing database schemas 
### 🔍 Root Cause Analysis & Fix:
1. **Pipeline Instability:** Traced system logs and diagnosed that the Filebeat shipper module was experiencing crashes (`status=1/FAILURE`) on startup due to unparsed deployment scripts.

<img width="1896" height="911" alt="filebeat error" src="https://github.com/user-attachments/assets/77e5903e-a7ab-4186-8518-a279a3e31ec4" />


<img width="1877" height="693" alt="filebeat active" src="https://github.com/user-attachments/assets/b6aa143f-465a-4058-beb5-3c9fbab2206c" />

(Terminal diagnostic confirming Filebeat status is active and securely communicating with the Wazuh manager indexing pipeline.)


 
2. **Configuration Remapping:** Directly audited and debugged `/etc/filebeat/filebeat.yml` to remove broken environment placeholders, resolve stray syntax characters, and secure local authentication loopbacks.
3. **Index Ingestion:** Successfully applied secure local TLS certificates (`root-ca.pem`, `filebeat.pem`) and manually forced database schema mapping via `sudo filebeat setup --index-management` to achieve a stable `active (running)` state.


 Diagnostic verification showing Filebeat successfully connected and authenticating with the backend database.

 ### 🔄 System-Wide Service Verification
After resolving the configuration file syntax, I manually audited the core backend daemons to ensure the entire SIEM stack was stable and communicating locally.


<img width="1883" height="257" alt="wazuh indexer active" src="https://github.com/user-attachments/assets/49aa556d-b8d5-45d3-b5d6-ac168e4657d3" />

<img width="1891" height="675" alt="wazuh manager active" src="https://github.com/user-attachments/assets/de3f992a-e16c-4c94-9e13-f41ec10bccd6" />

(Core backend check verifying that wazuh-indexer and wazuh-manager services are actively running without errors.)


## ⚡ Phase 3: Live Threat Simulation & MITRE ATT&CK Mapping

To rigorously validate that the SIEM engine was dynamically correlating data streams into actionable intelligence, I executed multi-stage adversary simulations directly on the target instance via an SSH tunnel:

### 1. Brute-Force Authentication (MITRE T1110)
Simulated an active external credential-guessing attempt by intentionally introducing invalid local loopback SSH login tasks:
 ssh invalid_hacker_user@127.0.0. 

<img width="1887" height="707" alt="ssh invalid_hacker_user" src="https://github.com/user-attachments/assets/545934d0-9a85-4654-b21a-11e75562e406" />

<img width="1901" height="862" alt="Screenshot 2026-06-18 133300" src="https://github.com/user-attachments/assets/8eac1605-e6dc-4565-b47a-d062035036af" />

 

## 2. Malicious Persistence & Account Creation (MITRE T1136.001)
Simulated an adversary attempting to drop a persistence backdoor user account on the Linux system:
 sudo useradd -m attacker_backdoor
 
 <img width="1472" height="852" alt="sudo useradd -m attacker_backdoor" src="https://github.com/user-attachments/assets/5c3f6984-c100-47fa-af55-90808f7c4341" />


 <img width="1916" height="836" alt="Screenshot 2026-06-18 143951" src="https://github.com/user-attachments/assets/143267d0-4560-4510-aae8-c3076157a7a7" />



## 3. Reconnaissance & System Discovery (MITRE T1082)
Chained enumeration commands together to replicate host profiling scripts:
 whoami && id && cat /etc/passwd


## ⚡ Phase 4: Operational Outcomes & Analytics

The Wazuh Manager successfully intercepted all malicious telemetry streams, processed the raw syslogs, and correlated the events against pre-defined rulesets in real-time.

<img width="1907" height="853" alt="Screenshot 2026-06-18 160629" src="https://github.com/user-attachments/assets/c838b217-44fe-493c-8529-d828ca2988e1" />



(The live, active Wazuh Web Dashboard displaying real-time monitoring and security event telemetry)



## 📈 Key Operational Highlights
--> Real-time Aggregation: Instantly captured and isolated the 3 deliberate password guessing attempts.

--> Framework Visibility: Automatically mapped host events straight to specific MITRE ATT&CK categorizations including SSH, Password Guessing, and Valid Accounts.

--> Infrastructure Status: Validated that the root volume was securely settled at a sustainable 41.5% disk usage, confirming the success of the initial EBS storage remediation.

## 🎓 Professional Takeaways
--> SIEM Management: Practical experience troubleshooting log shipping pipelines, database template loading, and server-manager authentication maps.

--> Cloud Operations: Gained competence handling dynamic cloud storage volume allocation changes and filesystem resizes on running AWS compute nodes.

--> Defensive Security: Deepened familiarity with matching raw Linux system log outputs (/var/log/auth.log) to enterprise risk maps like the MITRE ATT&CK framework.
