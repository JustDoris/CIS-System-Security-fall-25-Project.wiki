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