# Metasploitable 2 – Vulnerable Machine Lab

## Overview

This project documents my practical cybersecurity lab using **Metasploitable 2**, an intentionally vulnerable Linux virtual machine designed for learning and practicing penetration testing techniques.

The lab provides a controlled environment for exploring common security vulnerabilities, identifying weaknesses, and understanding how attackers may exploit misconfigured systems.

## Objectives

- Understand the fundamentals of penetration testing.
- Perform network reconnaissance and port scanning.
- Identify running services and potential vulnerabilities.
- Practice vulnerability assessment.
- Explore exploitation techniques using Metasploit Framework.
- Understand Linux system security weaknesses.
- Learn basic post-exploitation concepts.
- Develop practical ethical hacking skills.

## Lab Environment

| Component | Description |
|---|---|
| Target Machine | Metasploitable 2 |
| Target OS | Ubuntu-based Linux |
| Attacking Machine | Kali Linux |
| Virtualization | VirtualBox / VMware |
| Penetration Testing Tool | Metasploit Framework |
| Network Scanning | Nmap |
| Network Configuration | Host-only / Isolated Network |

## Tools Used

- **Kali Linux:** Penetration testing operating system.
- **Metasploitable 2:** Intentionally vulnerable target machine.
- **Nmap:** Network discovery and port scanning.
- **Metasploit Framework:** Vulnerability exploitation and testing.
- **Netcat:** Network communication and service testing.
- **Wireshark:** Network traffic analysis.

## Lab Setup

1. Install VirtualBox or VMware.
2. Download the Metasploitable 2 virtual machine.
3. Import the virtual machine into your hypervisor.
4. Set up Kali Linux as the attacking machine.
5. Configure both machines on an isolated host-only network.
6. Start both virtual machines.
7. Identify the target machine's IP address.
8. Begin network reconnaissance and vulnerability assessment.

## Practical Exercises

### 1. Network Reconnaissance
- Identify the target machine's IP address.
- Perform network discovery.
- Scan open ports.
- Identify running services and their versions.

### 2. Vulnerability Assessment
- Enumerate exposed services.
- Investigate outdated software.
- Identify weak configurations.
- Document potential security vulnerabilities.

### 3. Exploitation
- Use Metasploit Framework to investigate known vulnerabilities.
- Practice exploitation in the isolated lab.
- Understand the impact of successful exploitation.

### 4. Post-Exploitation
- Examine system information.
- Understand user privileges.
- Investigate security misconfigurations.
- Document findings and possible remediation measures.

## Learning Outcomes

Through this project, I aim to develop practical skills in:

- Network reconnaissance and enumeration.
- Vulnerability identification.
- Penetration testing methodologies.
- Linux security assessment.
- Metasploit Framework usage.
- Security documentation and reporting.
- Vulnerability remediation.

## Security Notice

Metasploitable 2 is intentionally vulnerable and should only be used in an authorized, isolated testing environment.

**Never expose this virtual machine to a public network or use the techniques demonstrated against systems without explicit permission.**

## Disclaimer

This project is strictly for educational purposes, cybersecurity research, and ethical hacking practice. All testing is conducted within a controlled lab environment.

## Author

**Cybersecurity / Ethical Hacking Lab Project**

