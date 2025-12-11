Mission Statement
[This project implements a 'Purple Team' simulation to address the risks of internal network compromises and lateral movement. By integrating concepts from Module 1 (Threats & Attacks), Module 9 (Security Architecture), and Module 14 (Incident Response), we have designed an isolated security lab using Docker containers. Our team operates as both the attacker—executing active reconnaissance and SSH brute force attacks against a vulnerable gateway—and the defender, utilizing a Wazuh SIEM to detect, log, and analyze these threats in real-time. The objective is to demonstrate the complete lifecycle of a security incident, from initial network scanning to final detection and reporting.]

## Table of Contents:

## 1. Infrastructure
What did we build? (The Architecture)
- The Concept: We built a "SOC in a Box." Instead of needing 3 physical computers, we used Docker to simulate a corporate network inside a single laptop.

- The Components:
  - The Brain (Wazuh SIEM): This is the security center. It collects data, looks for hackers, and generates the alerts we see on the screen.
  - The Victim (Ubuntu Server): This represents an employee's server or a company website. It is the target we are going to attack.
  - The Spy (Wazuh Agent): A small piece of software we installed on the Victim. It acts like a security camera, watching files and network traffic and  sending reports back to the Brain.

- Why did we use Docker?
  - Efficiency: We spun up an entire Security Operations Center (SOC) in minutes rather than hours.
  - Isolation: If we accidentally destroy the "Victim" with malware, it doesn't hurt our real computers. We just delete the container and start a new one.

- The "Hardest Part" (Troubleshooting Story):
  - We encountered a challenge where the Victim container was too 'minimal'—it didn't even have the basic tools to run the security agent installer. We had to manually engineer the environment by installing Linux dependencies (lsb-release) and patching the configuration file in real-time using sed commands to force the Agent to talk to the Server. This taught us that automated tools often fail in stripped-down environments, and you need Linux command-line skills to fix them.

## 2. Architecture
<img width="777" height="972" alt="image" src="https://github.com/user-attachments/assets/73f05acb-d54e-4c02-9b46-9f12de80b2e0" />

We utilized Docker Containerization to simulate a corporate network. 
**The Network**:
All three components reside on a private 'Bridge Network' (subnet 172.17.0.0/16). This allows them to communicate while remaining isolated from the university network.

**The Data Flow:**
- The Attacker (Kali) sends malicious SSH traffic to the Victim (Ubuntu) on Port 22.
- The Victim generates system logs (auth.log).
- The Wazuh Agent on the victim immediately ships these logs over Port 1514 to the Wazuh Manager (SIEM) for analysis.

## 3. Implementation Guide

# Project Implementation Guide

This guide details the step-by-step process to replicate our "SOC in a Box" project. It assumes you are using a Windows machine with Docker Desktop installed.

## Prerequisites
* **OS:** Windows 10/11 (with WSL2 enabled).
* **Software:** [Docker Desktop](https://www.docker.com/products/docker-desktop) installed and running.
* **Resources:** At least 4GB of RAM allocated to Docker.

---

## Step 1: Deploy the Infrastructure (Wazuh SIEM)
We utilize the official Wazuh Docker deployment to create the Manager, Indexer, and Dashboard.

1. **Clone the Repository:**
   Open your terminal (PowerShell or CMD) and run:
   ```bash
   git clone [https://github.com/wazuh/wazuh-docker.git](https://github.com/wazuh/wazuh-docker.git) -b v4.7.0
2. **Start the Services:**
   Navigate to the single-node directory and start the containers:
   ```bash
   cd wazuh-docker/single-node
   docker-compose up -d
3. **Verify Deployment:**
   - Wait 3-5 minutes for the containers to initialize.
   - Open your browser and go to https://localhost.
   - Login: admin
   - Password: SecretPassword (default).
***
## Step 2: Configure the Victim (Ubuntu Gateway)
We create a custom Ubuntu container to act as the "Gateway" target. This requires manually installing the logging services that are stripped from the default Docker image.
1. **Launch the Container**
   ```bash
   docker run -d -t --name victim-ubuntu -p 2222:22 ubuntu:latest
2. **Install Required Services (SSH & Logs): Enter the container:**
   ```bash
   docker exec -it victim-ubuntu bash
   ```
   Run the installation script:
   ```bash
   apt-get update && apt-get install openssh-server curl rsyslog -y
3. **Start the Services: Crucial Step: Docker containers do not start background services automatically.**
   ```bash
   # Start the System Logger (Required for Wazuh to see SSH logs)
   rsyslogd

   # Start SSH
   service ssh start
4. **Install the Wazuh Agent:**
   - Go to your Wazuh Dashboard > Deploy new agent.
   - Select Linux > Debian/Ubuntu.
   - Server IP: Use the Docker Gateway IP (usually 172.17.0.1). Do not use localhost.
   - Run the provided command inside the victim container.
   - Start the agent: service wazuh-agent start.
***
## Step 3: Configure the Attacker (Kali Linux)
We use a lightweight Kali Linux container. Note that the "rolling" image comes empty, so we must provision tools.
1. **Launch the Container:**
   ```bash
   docker run -it --name kali-attacker kalilinux/kali-rolling /bin/bash
2. **Install Offensive Tools: Inside the Kali terminal, run:**
   ```bash
   apt-get update
   apt-get install nmap hydra openssh-client -y
3. **Prepare the Dictionary Attack: The rockyou.txt wordlist is compressed by default. Unzip it:**
   ```bash
   gzip -d /usr/share/wordlists/rockyou.txt.gz
***
## Step 4: Execution (Red Team Operations)
**Phase A: Active Reconnaissance**
From the Kali container, scan the network to identify the victim's IP address.
```bash
# Ping scan the Docker subnet
nmap -sn 172.17.0.0/16
```
Result: Identify the Victim IP (e.g., 172.17.0.2).

**Phase B: Brute Force Attack**
Launch Hydra to simulate a dictionary password attack against the SSH protocol.
```bash
hydra -l root -P /usr/share/wordlists/rockyou.txt ssh://172.17.0.2
```
***
## Step 5: Analysis (Blue Team Operations)
1. Navigate to the Wazuh Dashboard.
2. Click Refresh (Top Right).
3. Navigate to Security Events.
4. Observe the spike in alerts.
   - Alert ID 5710: Attempt to login to the system.
   - Alert ID 5716: SSHD authentication failed.
   - Technique: MITRE T1110 (Brute Force).
***
## 4. Security Controls:
In this project, we implemented a layered security approach ("Defense in Depth") using containerization and SIEM technologies. Below are the specific controls deployed:

### 1. Host-Based Intrusion Detection System (HIDS)
* **Implementation:** We deployed the **Wazuh Agent (v4.7.0)** on the Ubuntu Gateway (Victim).
* **Function:** The agent monitors the file system and system logs in real-time. It acts as our primary sensor, detecting anomalies and unauthorized access attempts locally before forwarding them to the central manager.

### 2. Centralized Log Management & SIEM
* **Implementation:** A **Wazuh Manager** node was deployed to aggregate logs from all endpoints.
* **Function:** This control provides a single pane of glass for security monitoring. It utilizes correlation rules to transform raw data (e.g., a single failed login) into actionable intelligence (e.g., "Brute Force Attack Detected - Rule ID 5716").

### 3. Network Segmentation & Isolation
* **Implementation:** We utilized **Docker Bridge Networking** (Subnet `172.17.0.0/16`) to isolate the lab environment.
* **Function:** This creates a virtual "sandbox" that separates the vulnerable victim machine and the attacker traffic from the host laptop and the university network, preventing accidental malware spread or network congestion.

### 4. System Logging & Auditing
* **Implementation:** We manually configured **rsyslog** on the victim container.
* **Function:** This ensures that authentication events (SSH logins, failures, and disconnects) are written to `/var/log/auth.log` for audit purposes. Without this control, the system would have no historical record of the attack.

---

# 5. Testing & Validation
This section provides evidence that the security controls are functioning as designed. We performed a full "Purple Team" exercise to validate the detection pipeline.

### Test Case 1: Network Visibility (Red Team)
* **Objective:** Confirm that the Attacker (Kali) can identify the Victim on the private network.
* **Method:** Executed an active network scan using `nmap`.
* **Result:** The scan successfully identified the target at `172.17.0.2` with Port 22 (SSH) open.
* **Evidence:**
    > <img width="933" height="378" alt="image" src="https://github.com/user-attachments/assets/53acb5e1-4cc0-44bb-90ce-ee0de7999495" />

### Test Case 2: Attack Execution (Red Team)
* **Objective:** Simulate a high-volume credential attack to test system resilience.
* **Method:** Executed a dictionary Brute Force attack using `hydra` against the SSH service.
* **Command Used:** `hydra -l root -P /usr/share/wordlists/rockyou.txt ssh://172.17.0.2`
* **Evidence:**
    > <img width="1933" height="334" alt="image" src="https://github.com/user-attachments/assets/ae7634dc-fca3-47d0-b55f-109dfed59235" />

### Test Case 3: Detection & Alerting (Blue Team)
* **Objective:** Verify that the SIEM correlates the attack traffic into high-severity alerts.
* **Method:** Monitored the Wazuh Dashboard during the attack window.
* **Result:** The system generated over 4,900 alerts in under 2 minutes. Specifically, **Rule ID 5716 (SSHD authentication failed)** and **Rule ID 5710 (Attempt to login to the system)** were triggered.
* **Evidence:**
    > <img width="1535" height="924" alt="image" src="https://github.com/user-attachments/assets/78276356-5ada-4e9d-a0bd-55e45bd72e77" />