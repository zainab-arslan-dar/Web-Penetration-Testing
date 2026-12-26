# Wireless Network Vulnerability Assessment & Penetration Testing

**CST3535 – Computer Security and Ethical Hacking**  
**Middlesex University Dubai | December 2026**

## Overview

This project investigates wireless network security vulnerabilities through a combination of academic research, practical penetration testing and security assessment. It evaluates the effectiveness of WPA2-Personal (PSK) and WPA3-Personal (SAE) security protocols by conducting controlled wireless reconnaissance, deauthentication testing, handshake capture and offline password auditing.

Using Kali Linux and a dedicated wireless testing environment, the assessment examines protocol-level weaknesses, authentication security, network exposure and defensive mechanisms. It also compares wireless penetration-testing tools and evaluates security improvements through post-hardening validation.

## Objectives

- Identify common IEEE 802.11 wireless security vulnerabilities, including handshake weaknesses and unauthenticated deauthentication attacks.
- Assess WPA2 and WPA3 authentication mechanisms through controlled penetration-testing experiments.
- Perform wireless reconnaissance, packet capture and network enumeration.
- Evaluate password strength through offline dictionary-based auditing.
- Compare wireless auditing tools and their effectiveness across different security protocols.
- Implement and assess defensive measures to strengthen wireless network security.

## Technologies & Tools

| Category | Tools & Technologies |
|---|---|
| Operating System | Kali Linux |
| Virtualisation | VMware Workstation |
| Wireless Hardware | Qualcomm Atheros AR9271 USB Adapter |
| Wireless Reconnaissance | Aircrack-ng Suite, Airmon-ng, Airodump-ng |
| Active Testing | Aireplay-ng, MDK4 |
| Password Auditing | Aircrack-ng, John the Ripper, Hashcat |
| Hash Conversion | hcxpcapngtool, wpapcap2john |
| Network Analysis | Wireshark, TShark, Kismet |
| Network Enumeration | Nmap |
| Network Configuration | iwconfig, iw, nmcli, netsh |

## Test Environment

The practical assessment was conducted using two wireless access points with different security configurations.

| Configuration | WPA2 Network | WPA3 Network |
|---|---|---|
| SSID | AbdulAhad | KB5G |
| Security | WPA2-Personal | WPA3-Personal |
| Authentication | PSK | SAE |
| Encryption | CCMP | CCMP |
| Channel | 6 | 11 |
| Wireless Band | 2.4 GHz | 2.4 GHz |

**Environment:**
- Kali Linux running in VMware Workstation.
- Qualcomm Atheros AR9271 wireless adapter.
- Dedicated WPA2 and WPA3 test access points.
- Controlled client devices and deliberately created test credentials.

## Implementation & Methodology

### 1. Wireless Reconnaissance

- Configured the wireless adapter for monitor-mode operation using `airmon-ng`.
- Used `airodump-ng` to identify access points, BSSIDs, channels, encryption protocols and connected clients.
- Performed network discovery and port enumeration using Nmap.
- Verified wireless configurations and network connectivity using Linux and Windows networking utilities.

### 2. Deauthentication Testing

- Conducted controlled IEEE 802.11 deauthentication testing using `aireplay-ng`.
- Examined client disconnection and reconnection behaviour.
- Investigated the relationship between management frame protection and resistance to deauthentication attacks.
- Analysed captured wireless traffic to verify transmitted management frames.

### 3. WPA2 vs WPA3 Credential Assessment

- Captured wireless authentication traffic using `airodump-ng`.
- Evaluated deliberately created test passwords through offline dictionary-based attacks.
- Compared Aircrack-ng, John the Ripper and Hashcat.
- Converted packet captures into compatible hash formats using `hcxpcapngtool` and `wpapcap2john`.
- Used Wireshark to inspect EAPOL exchanges and validate handshake capture results.

### 4. Network Security Assessment

- Identified exposed network services and accessible management interfaces using Nmap.
- Examined router configurations, firewall settings and wireless security controls.
- Evaluated the effectiveness of WPA3-SAE, Protected Management Frames (PMF), WPS configuration and network hardening.

### 5. Defensive Measures & Validation

Investigated and assessed security improvements, including:

- Strong, high-entropy wireless passphrases.
- Protected Management Frames (PMF).
- WPA3-SAE authentication.
- Disabling Wi-Fi Protected Setup (WPS).
- Firewall configuration and secure router management.
- Network segmentation and restricted management access.
- Wireless monitoring and logging.

Post-hardening testing was performed to assess whether previously successful credential recovery attempts remained effective.

## Key Findings & Results

| Assessment | WPA2-Personal | WPA3-Personal |
|---|---|---|
| Authentication | PSK | SAE |
| Handshake Capture | Successful | No usable WPA2-style EAPOL handshake obtained |
| Offline Dictionary Attack | Successful against test credentials | Unsuccessful |
| Deauthentication | Client disconnection observed | No crackable handshake obtained |
| Management Security | Less restrictive configuration | More restrictive management access |
| Overall Assessment | More susceptible to tested attacks | Stronger resistance to tested attacks |

**Password Auditing Results:**
- Successfully recovered deliberately configured WPA2 test credentials using Aircrack-ng, John the Ripper and Hashcat.
- Tested multiple passwords, including weak and more complex passphrases.
- Confirmed that the WPA3-SAE captures did not contain usable handshake data for traditional WPA2-style offline dictionary attacks.
- Cross-validated password auditing results across three independent tools.
- Post-hardening tests resulted in zero recovered credentials from the captured WPA2 handshakes.

**Overall Outcome:** The experiments demonstrated the stronger resistance of WPA3-SAE against traditional handshake-based offline dictionary attacks. They also highlighted the importance of strong passphrases, management frame protection and secure router configuration.

## Security Concepts Explored

- IEEE 802.11 Wireless Security
- WPA2-PSK and WPA3-SAE
- Four-Way Handshake Analysis
- Protected Management Frames (IEEE 802.11w)
- Deauthentication Attacks
- Offline Dictionary Attacks
- Wireless Reconnaissance
- Packet Capture and Protocol Analysis
- Network Enumeration and Service Discovery
- Password Hash Conversion and Auditing
- Network Hardening and Security Validation

## Ethical Considerations

All practical testing was conducted within an authorised, controlled laboratory environment for educational purposes. Deliberately created test credentials and designated access points were used throughout the assessment.

No university infrastructure, public wireless networks or unauthorised third-party systems were targeted.

---

### Project Team
- Zainab Arslan Dar
- Suha Faizan
- Raghad Barmem
- Sheikha Aboobakar
- Rabia Bint Abdul Ahad

---

*Academic project completed as part of the Computer Security and Ethical Hacking module at Middlesex University Dubai.*
