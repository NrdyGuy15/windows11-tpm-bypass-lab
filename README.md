# Windows 11 TPM Bypass Installation

## Overview
This project documents installing Windows 11 on hardware that does not meet the default TPM requirement. The purpose was to gain hands-on experience with OS deployment, troubleshooting compatibility restrictions, and validating system functionality after installation.

## Environment
Host Machine:
- CPU: Intel(R) Core(TM) i7-6700 CPU @ 3.40GHz (3.40 GHz)
- RAM: 32.0 GB
- Storage: 952GB

Operating Systems:
- Original OS: Windows 10
- Upgraded OS: Windows 11

## Virtualization Environment
Platform
- Host OS: Windows 11
- Virtualization Software: VirtualBox

Virtual Machines
Kali Linux
- Purpose: Primary penetration testing machine used for scanning, enumeration, and exploitation.
- Tools: Nmap, Metasploit, Burp Suite, Wireshark, Gobuster, Feroxbuster, SecLists

Metasploitable 2
- Purpose: Intentionally vulnerable Linux machine used for practicing exploitation techniques.

Windows 10
- Purpose: Target system used to practice Windows-based attacks such as privilege escalation and credential harvesting.

pfSense Firewall
- Purpose: Simulate enterprise-style network routing and segmentation for attack scenarios.

Future Lab Expansion
- SIEM platform (Wazuh or Splunk)
- Docker security testing environment
- Active Directory domain lab

## Problem
Windows 11 requires TPM 2.0 for installation. The system used in this lab did not meet that requirement.

## Solution
The TPM requirement was bypassed during the installation process to allow Windows 11 to install on unsupported hardware.

## Post-Install Validation
- Verified system boot
- Verified internet connectivity
- Checked device drivers
- Ran Windows Update
- Confirmed system stability

## Skills Demonstrated
- Windows OS deployment
- Installation troubleshooting
- System compatibility analysis
- Documentation of technical process
