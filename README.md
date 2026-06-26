# Enterprise Enumeration Validation

## Executive Summary

Enterprise security assessments begin with understanding the environment. Before privilege escalation, credential attacks, or lateral movement can occur, an adversary must first identify live hosts, exposed services, authentication protocols, and critical infrastructure that make up the organization's attack surface.

This project documents a comprehensive enterprise enumeration assessment conducted against a Windows Server 2019 Active Directory environment. Using industry-standard offensive security tools, the assessment validated service availability, identified authentication mechanisms, enumerated Active Directory infrastructure, and established the operational baseline required for subsequent attack simulation and defensive validation.

Rather than exploiting vulnerabilities, the objective was to emulate the reconnaissance phase performed by modern threat actors while simultaneously producing actionable intelligence for defenders. Every service discovered, protocol validated, and authentication mechanism identified contributes to a deeper understanding of enterprise visibility and attack surface management.

This assessment demonstrates how systematic enumeration provides the foundation for Red Team operations, Detection Engineering, Purple Team exercises, and proactive enterprise defense.

---

# Business Objective

The objective of this assessment was to validate enterprise infrastructure visibility by identifying exposed network services, authentication protocols, directory services, and Windows administrative interfaces operating within the Active Directory environment.

The assessment focused on:

* Discovering exposed network services.
* Validating Active Directory infrastructure.
* Enumerating authentication protocols.
* Identifying administrative interfaces.
* Mapping enterprise attack surface.
* Producing actionable intelligence for future adversary simulations.

---

# Why Enumeration Matters

Every successful enterprise compromise begins with reconnaissance.

Threat actors rarely attack blindly. Instead, they enumerate exposed services, identify authentication protocols, discover directory services, and map trust relationships before attempting privilege escalation or credential theft.

By performing controlled enumeration activities, organizations can:

* Understand their exposed attack surface.
* Validate service configurations.
* Identify unnecessary exposure.
* Improve security monitoring.
* Strengthen network segmentation.
* Establish defensive baselines.

Enumeration transforms unknown infrastructure into measurable security intelligence.

---

# Enterprise Lab Environment

**Infrastructure**

* Windows Server 2019 Domain Controller
* Windows 10 Enterprise Workstation
* Kali Linux
* pfSense Firewall
* Splunk Enterprise
* Sysmon
* Wireshark

**Domain**

```text
LAB.LOCAL
```

---

# Assessment Methodology

The assessment followed a structured enterprise reconnaissance methodology commonly adopted during Red Team engagements.

### Phase 1 — Host Discovery

The target infrastructure was validated to confirm host availability and establish communication paths across the enterprise network.

Objectives included:

* Host reachability.
* Network latency.
* Infrastructure validation.

---

### Phase 2 — Service Enumeration

Enterprise services were enumerated to identify exposed applications, authentication endpoints, and administrative interfaces.

Validated services included:

* DNS
* Kerberos
* LDAP
* SMB
* Microsoft RPC
* WinRM
* Global Catalog
* HTTP API

This phase established the complete enterprise service inventory.

---

### Phase 3 — Active Directory Validation

Directory services were analyzed to confirm Active Directory functionality and enterprise identity infrastructure.

Validation included:

* LDAP connectivity.
* Kerberos authentication services.
* Global Catalog availability.
* Domain naming information.

---

### Phase 4 — Network Traffic Validation

Enumeration traffic was captured and analyzed to verify protocol behavior at the packet level.

Protocols successfully validated included:

* DNS
* Kerberos
* LDAP
* SMB2
* TCP
* ICMP
* DCE/RPC

Packet analysis confirmed that network activity generated during enumeration could be observed and later correlated with SIEM telemetry.

---

# Tools Utilized

The following tools were used to perform enterprise reconnaissance and validation:

* **Nmap** – Network discovery, service enumeration, operating system identification, and version detection.
* **Wireshark** – Packet capture and protocol validation for authentication and directory services.
* **PowerShell** – Windows administrative validation and Active Directory interaction.
* **Splunk Enterprise** – Telemetry collection, event validation, and security monitoring.
* **pfSense** – Enterprise firewall and traffic visibility.
* **Sysmon** – Enhanced Windows event generation for endpoint visibility.

---

# Services Successfully Identified

The assessment validated the following enterprise services:

* DNS (53/TCP)
* Kerberos (88/TCP)
* Microsoft RPC (135/TCP)
* NetBIOS (139/TCP)
* LDAP (389/TCP)
* SMB (445/TCP)
* Kerberos Password Change (464/TCP)
* RPC over HTTP (593/TCP)
* LDAPS (636/TCP)
* Global Catalog (3268/TCP)
* Global Catalog SSL (3269/TCP)
* HTTP API (5357/TCP)
* WinRM (5985/TCP)

---

# MITRE ATT&CK Mapping

| Technique | Description                  |
| --------- | ---------------------------- |
| T1046     | Network Service Discovery    |
| T1018     | Remote System Discovery      |
| T1082     | System Information Discovery |
| T1087     | Account Discovery            |
| T1482     | Domain Trust Discovery       |

---

# Business Impact

Enterprise enumeration provides defenders with the same visibility that attackers seek during the early stages of an intrusion.

By understanding exposed services and authentication mechanisms, organizations can:

* Reduce unnecessary service exposure.
* Improve asset inventory accuracy.
* Strengthen network hardening.
* Enhance detection engineering.
* Validate monitoring capabilities.
* Support Zero Trust initiatives.

Enumeration findings become the baseline for vulnerability management, threat hunting, and Purple Team operations.

---

# Skills Demonstrated

* Enterprise Reconnaissance
* Network Enumeration
* Active Directory Discovery
* Service Enumeration
* Protocol Analysis
* Windows Administration
* Packet Analysis
* Detection Validation
* MITRE ATT&CK Mapping
* Purple Team Operations

---

# Screenshots Included

* Nmap Service Discovery
* Operating System Detection
* LDAP Enumeration
* Kerberos Validation
* DNS Service Discovery
* SMB Enumeration
* Wireshark Protocol Analysis
* Protocol Hierarchy Statistics
* Enterprise Network Baseline

---

# Key Takeaways

Enumeration is more than identifying open ports—it is the process of building an operational understanding of enterprise infrastructure. By validating services, authentication protocols, and network communications, defenders gain the same visibility that adversaries rely upon to plan attacks.

This assessment establishes the technical foundation for the subsequent phases of the Enterprise Security Evolution project, where enumeration transitions into vulnerability assessment, identity attacks, Kerberoasting, lateral movement, and Detection Engineering validation.

---

> **Enterprise Security Evolution** is a multi-domain cybersecurity engineering portfolio documenting the design, execution, validation, and detection of enterprise attack simulations across Active Directory, Detection Engineering, Purple Team Operations, Cloud Security, Threat Hunting, Digital Forensics, and Security Automation. Each domain builds on the previous one to reflect how modern enterprise security teams defend real-world environments.

---

# Tech Stack

<p align="left">

<img src="https://img.shields.io/badge/Linux-Kali-557C94?style=for-the-badge&logo=kalilinux&logoColor=white"/>

<img src="https://img.shields.io/badge/Nmap-Network%20Discovery-214478?style=for-the-badge&logo=nmap&logoColor=white"/>

<img src="https://img.shields.io/badge/LDAP-Enumeration-blue?style=for-the-badge"/>

<img src="https://img.shields.io/badge/Kerberos-Authentication-orange?style=for-the-badge"/>

<img src="https://img.shields.io/badge/SMB-Enterprise%20File%20Services-green?style=for-the-badge"/>

<img src="https://img.shields.io/badge/DNS-Enterprise%20Infrastructure-blueviolet?style=for-the-badge"/>

<img src="https://img.shields.io/badge/Wireshark-Network%20Analysis-1679A7?style=for-the-badge&logo=wireshark&logoColor=white"/>

<img src="https://img.shields.io/badge/Splunk-SIEM-000000?style=for-the-badge&logo=splunk&logoColor=65A637"/>

<img src="https://img.shields.io/badge/Windows%20Server-2019-0078D6?style=for-the-badge&logo=windows&logoColor=white"/>

<img src="https://img.shields.io/badge/Active%20Directory-Lab-0A66C2?style=for-the-badge"/>

</p>

---

# GitHub Analytics

<p align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=solomonhenry-afk&show_icons=true&theme=tokyonight"/>

<img height="170" src="https://github-readme-streak-stats.herokuapp.com/?user=solomonhenry-afk&theme=tokyonight"/>

</p>

<p align="center">

<img src="https://github-readme-activity-graph.vercel.app/graph?username=solomonhenry-afk&theme=tokyo-night"/>

</p>

---

# Author

## BASSEY SOLOMON HENRY

**Cybersecurity Engineer | SOC Analyst | Detection Engineer | Purple Team | Active Directory Security | Enterprise Defense**

Passionate about building enterprise-scale security laboratories that simulate real-world attack paths, detection engineering workflows, Purple Team operations, and enterprise security validation aligned with modern SOC practices.

---

## Connect With Me

💼 **LinkedIn**  
https://www.linkedin.com/in/bassey-solomon-henry/

🌐 **GitHub**  
https://github.com/solomonhenry-afk/Bassey-Solomon-Henry

📧 **Email**  
solomon_henry111@outlook.com

---

> **"Security is not measured by preventing every attack. It is measured by understanding systems deeply enough to detect, investigate, and continuously improve against evolving threats."**

— **Solomon Henry**
