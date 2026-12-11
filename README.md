<div align="center">

# 🛡️ INE Cybersecurity Certifications & eJPT Labs Portfolio

<p>
  <b>Hands-on penetration testing laboratories, CTF walkthroughs, and vulnerability assessments across INE (eLearnSecurity) certification tracks.</b>
</p>

[![Platform - INE Security](https://img.shields.io/badge/Platform-INE%20Security-0078D4?style=for-the-badge&logo=target&logoColor=white)](https://ine.com/)
[![Certification - eJPT v2](https://img.shields.io/badge/Certification-eJPT%20v2%20(PTS)-FF6F00?style=for-the-badge&logo=hackthebox&logoColor=white)](./eJPT/README.md)
[![Certification - eCPPT](https://img.shields.io/badge/Certification-eCPPT%20(PTP)-red?style=for-the-badge&logo=shield&logoColor=white)](./eCPPT/README.md)
[![Certification - eWPT](https://img.shields.io/badge/Certification-eWPT-blueviolet?style=for-the-badge&logo=target&logoColor=white)](./eWPT/README.md)
[![Labs Completed - 20 Labs](https://img.shields.io/badge/Labs%20Completed-20%20Labs%20(100%25)-success?style=for-the-badge&logo=checkmarx&logoColor=white)](./README.md)
[![Flags Captured - 90 / 90](https://img.shields.io/badge/Flags%20Captured-90%20%2F%2090-brightgreen?style=for-the-badge&logo=adblock&logoColor=white)](./README.md)
[![Methodology - MITRE ATT&CK](https://img.shields.io/badge/Framework-MITRE%20ATT%26CK%20%7C%20CVSS%20v3.1-red?style=for-the-badge&logo=shield&logoColor=white)](https://attack.mitre.org/)

</div>

---

## 📌 Executive Summary

Welcome to my central cybersecurity repository documenting practical lab solutions, CTF challenges, and offensive security assessments across **INE (eLearnSecurity)** certification paths.

This portfolio serves as a technical showcase for practical competencies in:
- **Network Reconnaissance & Host Fingerprinting** (Nmap, DIRB, Feroxbuster)
- **Vulnerability Assessment & Configuration Auditing** (VCS leaks, phpMyAdmin, OpenSSL/SSH banners)
- **Service Exploitation & Protocol Chaining** (vsftpd, Samba SMB, MySQL, FlatCore CMS, WordPress, MSSQL)
- **Enterprise Defense & Remediation** (MITRE ATT&CK® mapping, CVSS v3.1 scoring, defensive hardening)

> 📖 **Looking for an in-depth breakdown?** Read the [**Full Project Overview & Technical Architecture (`OVERVIEW.md`)**](./OVERVIEW.md) for curriculum metrics, master flag matrices, tool ecosystems, and defensive blueprints.

<details>
<summary><b>🔍 GitHub Repository SEO Metadata & Discovery Tags (Click to expand)</b></summary>
<br>

To ensure maximum discoverability by technical recruiters and penetration testing teams, this repository targets the following taxonomy:

- **Repository Description:**
  > *Complete hands-on lab solutions, technical walkthroughs, and vulnerability assessments for the INE Penetration Testing Student (PTS) and eLearnSecurity Junior Penetration Tester (eJPT v2) certification path.*

- **Recommended GitHub Topics:**
  `ejpt` • `ejptv2` • `ine-security` • `penetration-testing-student` • `ethical-hacking` • `ctf-walkthrough` • `vulnerability-assessment` • `mitre-attack` • `cvss-v3` • `network-reconnaissance` • `cybersecurity-portfolio` • `infosec` • `offensive-security`
</details>

<br>

---

## 🧭 Certification Tracks & Portfolio Directory

The repository is organized into modular directories representing distinct certification tracks:

| Certification Track | Platform / Learning Path | Status | Labs Completed | Flags Captured | Primary Focus | Directory Link |
| :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| **eJPT** | **Penetration Testing Student (PTS)** | 🟢 **Active** | **15 Labs** | **64 / 64** | Assessment methodologies, network recon, vulnerability analysis, host & network attacks, service exploitation | [📂 `eJPT/` Hub](./eJPT/README.md) |
| **eCPPT** | **Penetration Testing Professional (PTP)** | 🟢 **Active** | **3 Labs** | **13 / 13** | PowerShell & WinRM, SOCKS5 pivoting, HTA phishing, Rejetto HFS RCE, web file disclosure | [📂 `eCPPT/` Hub](./eCPPT/README.md) |
| **eWPT** | **Web Application Penetration Testing (WAPT)** | 🟢 **Active** | **2 Labs** | **13 / 13** | Web architectures, OWASP Top 10, SQLi, API testing, HTTP verbs, backup analysis | [📂 `eWPT/` Hub](./eWPT/README.md) |
| **eCIR** | **Certified Incident Responder (CIR)** | 🟡 *Planned* | — | — | Threat detection, live host triage, memory analysis, log forensics, incident containment | `eCIR/` *(Upcoming)* |

<br>

---

## 🗂️ Repository Architecture

All coursework and technical write-ups are organized under their respective certification track directories:

```text
INE/
├── README.md                                  # Root Portfolio Hub & Certification Index
├── OVERVIEW.md                                # Comprehensive Project Architecture & Deep Dive
├── new-lab.ps1                                # Automated Lab Scaffolding Script
├── .gitignore                                 # Git ignore patterns
│
└── eJPT/                                      # eLearnSecurity Junior Penetration Tester Track
    ├── README.md                              # Dedicated eJPT Tracker & Curriculum Roadmap
    ├── template.md                            # Standardized Lab Walkthrough Template
    │
    ├── Assessment Methodologies/              # Section 2: Assessment Methodologies
    │   ├── Information Gathering CTF 1/       # Lab 1: Web & App Recon (5/5 Flags)
    │   ├── Information Gathering CTF 2/       # Lab 2: Service Fingerprinting (4/4 Flags)
    │   ├── Information Gathering CTF 3/       # Lab 3: Samba & Protocol Chaining (4/4 Flags)
    │   └── Information Gathering CTF 4/       # Lab 4: Vulnerability Assessment (4/4 Flags)
    │
    ├── Host & Network Penetration Testing/    # Section 4: System & Network Attacks
    │   ├── README.md                          # Section Index & Syllabus
    │   ├── System-Host Based Attacks CTF 1/   # Lab 1: WebDAV, SMB & RDP (4/4 Flags)
    │   ├── Exploitation CTF 1/                # Lab 2: Web RCE, Hydra SSH & Duplicator LFI (4/4 Flags)
    │   ├── Exploitation CTF 2/                # Lab 3: SMB Spray, Pass-the-Hash & FTP ASPX (4/4 Flags)
    │   ├── Exploitation CTF 3/                # Lab 4: ProFTPD mod_copy RCE, Samba Webshell & SUID find (4/4 Flags)
    │   ├── System-Host Based Attacks CTF 2/   # Lab 4: Shellshock RCE, libssh Auth Bypass & SUID PrivEsc (4/4 Flags)
    │   ├── The Metasploit Framework CTF 1/    # Lab 5: MSSQL CLR RCE, Token Impersonation & SYSTEM (4/4 Flags)
    │   ├── The Metasploit Framework CTF 2/    # Lab 6: RSYNC Misconfig, Roxy-WI RCE & Cron Forensics (4/4 Flags)
    │   ├── Network Based Attacks CTF 1/       # Lab 7: Source Port Bypass, SNMP & SSH SOCKS (6/6 Flags)
    │   ├── Post-Exploitation CTF 1/           # Lab 8: Linux Recon, libssh & Writable /etc/shadow (5/5 Flags)
    │   └── Post-Exploitation CTF 2/           # Lab 9: Windows OpenSSH, SAM Cracking & PrintSpoofer (4/4 Flags)
    ├── Web Application Penetration Testing/   # Section 5: Web Attacks & HTTP
    │   ├── README.md                          # Section Index & Syllabus
    │   └── Web Application Penetration Testing CTF 1/ # Lab 1: LFI, Directory Fuzzing, Hydra & SQLi (4/4 Flags)
    ├── Active Directory Exploitation/         # Advanced Enterprise AD
    ├── Metasploit & Post Exploitation/        # Metasploit Framework & Payloads
    └── Exploit Development/                   # Buffer Overflows & Shellcoding
│
└── eWPT/                                      # eLearnSecurity Web Application Penetration Tester Track
    ├── README.md                              # Dedicated eWPT Tracker & Course Roadmap
    └── Web Application Pentesting Foundations/ # Foundations Module
        ├── README.md                          # Foundations Module Index
        └── Introduction to Web Application Security Testing/ # Lab 1: Recon, Backup Leak, API & SQLi (5/5 Flags)
│
└── eCPPT/                                     # eLearnSecurity Certified Professional Penetration Tester Track
    ├── README.md                              # Dedicated eCPPT Tracker & Walkthrough Index
    ├── powershell for pentester/              # PowerShell for Penetration Testers CTF 1 (4/4 Flags)
    ├── Client-Side Attacks/                   # Client-Side Attacks CTF 1 (4/4 Flags)
    └── Web Application Penetration Testing/   # Web Application Penetration Testing CTF 1 (5/5 Flags)
```

<br>

---

## 🎯 Active Track Spotlight: eLearnSecurity Junior Penetration Tester (eJPT)

**Current Status:** Active & In Progress  
**Dedicated Track Hub:** [👉 Explore Full eJPT Curriculum, Labs & Roadmap](./eJPT/README.md)  
**Standardized Write-up Template:** [📝 Walkthrough Template](./eJPT/template.md)

### 🏆 Completed Labs & Technical Walkthroughs

| Date | Course / Module | Challenge / Lab | Difficulty | Flags | Methodologies & Highlights | Walkthrough Link |
| :--- | :--- | :--- | :---: | :---: | :--- | :---: |
| 2026-10-14 | Assessment Methodologies: Information Gathering | Skill Check Lab 1 | Easy / Medium | 5 / 5 | Crawler rules (`robots.txt`), CMS generator fingerprinting, DIRB wordlist fuzzing (`big.txt`), `.bak` config extraction, HTTrack mirroring | [Read Walkthrough](./eJPT/Assessment%20Methodologies/Information%20Gathering%20CTF%201/README.md) |
| 2026-10-14 | Assessment Methodologies: Information Gathering | Skill Check Lab 2 | Easy / Medium | 4 / 4 | Custom HTTP banner leakage (`FLAG1_...`), robots.txt navigation, anonymous vsftpd access, MySQL database credential dumping | [Read Walkthrough](./eJPT/Assessment%20Methodologies/Information%20Gathering%20CTF%202/README.md) |
| 2026-10-15 | Assessment Methodologies: Information Gathering | Skill Check Lab 3 | Intermediate | 4 / 4 | Full TCP scanning (`-p-`), custom SMB share bash fuzzing (`share.sh`), Metasploit MSRPC SID lookup, Hydra password cracking, OpenSSH banner auditing | [Read Walkthrough](./eJPT/Assessment%20Methodologies/Information%20Gathering%20CTF%203/README.md) |
| 2026-10-16 | Assessment Methodologies: Vulnerability Assessment | Skill Check Lab 1 (CTF 4) | Easy / Medium | 4 / 4 | Exposed `.git/` repository indexing, unauthenticated phpMyAdmin root database dump (`mysql.secret_info`), `phpinfo.php` diagnostic analysis, `/passwords/` extraction | [Read Walkthrough](./eJPT/Assessment%20Methodologies/Information%20Gathering%20CTF%204/README.md) |
| 2026-10-18 | Host & Network Penetration Testing: System/Host Based Attacks | Skill Check Lab 1 (CTF 1) | Easy / Medium | 4 / 4 | HTTP Basic Auth cracking (`bob`), WebDAV ASP webshell upload & execution, SMB brute-forcing (`administrator:pineapple`), Metasploit PsExec Meterpreter session, FreeRDP desktop access | [Read Walkthrough](./eJPT/Host%20&%20Network%20Penetration%20Testing/System-Host%20Based%20Attacks%20CTF%201/README.md) |
| 2026-10-28 | Host & Network Penetration Testing: Exploitation | Skill Check Lab 1 (CTF 1) | Easy / Medium | 4 / 4 | FlatCore CMS 2.0.7 Authenticated RCE (`50262.py`), OpenSSH brute-force (`iamaweakuser:angel`), WordPress Duplicator 1.3.26 Arbitrary File Read (CVE-2020-11738), Passwordless SSH access (`iamacrazyfreeuser`) | [Read Walkthrough](./eJPT/Host%20&%20Network%20Penetration%20Testing/Exploitation%20CTF%201/README.md) |
| 2026-10-30 | Web Application Penetration Testing: Introduction to Web & HTTP | Skill Check Lab 1 (CTF 1) | Easy / Medium | 4 / 4 | Local File Inclusion / Path Traversal (`view_file?file=/flag.txt`), Gobuster directory fuzzing (`/secured/`), THC-Hydra HTTP POST login brute-force (`guest:butterfly1`), SQL Injection authentication bypass (`admin' OR 1=1-- -`) | [Read Walkthrough](./eJPT/Web%20Application%20Penetration%20Testing/Web%20Application%20Penetration%20Testing%20CTF%201/README.md) |
| 2026-11-02 | Host & Network Penetration Testing: The Metasploit Framework (MSF) | Skill Check Lab 1 (CTF 1) | Easy / Medium | 4 / 4 | Metasploit PostgreSQL DB integration, MSSQL CLR payload RCE (`mssql_clr_payload`), token privilege auditing (`SeImpersonatePrivilege`), PrintSpooler `getsystem` elevation, recursive System32 discovery | [Read Walkthrough](./eJPT/Host%20&%20Network%20Penetration%20Testing/The%20Metasploit%20Framework%20CTF1/README.md) |
| 2026-11-02 | Host & Network Penetration Testing: System/Host Based Attacks | Skill Check Lab 2 (CTF 2) | Easy / Medium | 4 / 4 | Apache mod_cgi Shellshock RCE (`CVE-2014-6271`), libssh authentication bypass (`CVE-2018-10933`), Metasploit payload delivery, SUID binary relative path execution hijacking (`welcome` &rarr; `greetings`), root elevation | [Read Walkthrough](./eJPT/Host%20&%20Network%20Penetration%20Testing/System-Host%20Based%20Attacks%20CTF%202/README.md) |
| 2026-11-03 | Host & Network Penetration Testing: The Metasploit Framework (MSF) | Skill Check Lab 2 (CTF 2) | Easy / Medium | 4 / 4 | Unauthenticated RSYNC service enumeration & sensitive backup sync, Roxy-WI unauthenticated RCE (CVE-2022-31137), Meterpreter interactive command shell, /etc/cron.d scheduled task forensics | [Read Walkthrough](./eJPT/Host%20&%20Network%20Penetration%20Testing/The%20Metasploit%20Framework%20CTF%202/README.md) |
| 2026-11-18 | Host & Network Penetration Testing: Network Based Attacks | Skill Check Lab 1 (CTF 1) | Easy / Medium | 6 / 6 | Source port filter bypass (`Ncat -p 53`), SNMP community brute-force (`mngt`), SMB anonymous share enumeration, Hydra password attack (`svc_backup:chocolate`), SSH dynamic SOCKS pivoting (`-D 1080`), Proxychains internal file server compromise (`db_admin:Sql!Backup2024`) | [Read Walkthrough](./eJPT/Host%20&%20Network%20Penetration%20Testing/Network%20Based%20Attacks%20CTF%201/README.md) |
| 2026-11-18 | Host & Network Penetration Testing: Post-Exploitation | Skill Check Lab 1 (CTF 1) | Easy / Medium | 5 / 5 | libssh Authentication Bypass (CVE-2018-10933), Linux local host enumeration (`/etc/passwd`, `/etc/group`, `/etc/cron.d`), world-writable `/etc/shadow` privilege escalation, OpenSSL custom password hash injection, root account compromise | [Read Walkthrough](./eJPT/Host%20&%20Network%20Penetration%20Testing/Post-Exploitation%20CTF%201/README.md) |
| 2026-11-18 | Host & Network Penetration Testing: Post-Exploitation | Skill Check Lab 2 (CTF 2) | Easy / Medium | 4 / 4 | Windows OpenSSH Hydra password attack (`alice:princess1`), SAM registry / hashdump extraction, John the Ripper NTLM cracking (`david:orange`), SeImpersonatePrivilege exploitation via PrintSpoofer64, NT AUTHORITY\SYSTEM elevation | [Read Walkthrough](./eJPT/Host%20&%20Network%20Penetration%20Testing/Post-Exploitation%20CTF%202/README.md) |
| 2026-11-19 | Host & Network Penetration Testing: Exploitation | Skill Check Lab 2 (CTF 2) | Easy / Medium | 4 / 4 | SMB dictionary attack (`tom`), NTLM hash dump harvesting & pass-the-hash (`nancy`), credential reuse on Microsoft FTP (`david:omnitrix_9901`), IIS webroot mapping, msfvenom ASPX webshell delivery, 64-bit Meterpreter reverse shell, C:\flag4.txt root compromise | [Read Walkthrough](./eJPT/Host%20&%20Network%20Penetration%20Testing/Exploitation%20CTF%202/README.md) |
| 2026-11-26 | Host & Network Penetration Testing: Exploitation | Skill Check Lab 3 (CTF 3) | Easy / Medium | 4 / 4 | ProFTPD 1.3.5 `mod_copy` RCE (`CVE-2015-3306`), local `127.0.0.1:8888` service (`letmein`), anonymous writable Samba `site-uploads` PHP webshell RCE, Python3 reverse shell, SUID `/usr/bin/find` root escalation | [Read Walkthrough](./eJPT/Host%20&%20Network%20Penetration%20Testing/Exploitation%20CTF%203/README.md) |

<br>

---

## 🔴 Active Track Spotlight: eLearnSecurity Certified Professional Penetration Tester (eCPPT)

**Current Status:** Active & In Progress  
**Dedicated Track Hub:** [👉 Explore Full eCPPT Walkthroughs & Index](./eCPPT/README.md)

### 🏆 Completed eCPPT Walkthroughs

| Date | Module / Area | Challenge / Lab | Difficulty | Flags | Methodologies & Highlights | Walkthrough Link |
| :--- | :--- | :--- | :---: | :---: | :--- | :---: |
| 2026-12-02 | PowerShell for Pentesters | PowerShell for Penetration Testers CTF 1 | Medium | 4 / 4 | Anonymous SMB (`Utilities`), `start-service.ps1` credential leak, Evil-WinRM, Metasploit `web_delivery` Meterpreter, SOCKS5/Proxychains pivot, writable IIS `wwwroot` (`cmdasp.aspx` RCE) | [Read Walkthrough](./eCPPT/powershell%20for%20pentester/README.md) |
| 2026-12-09 | Client-Side Attacks | Client-Side Attacks CTF 1 | Medium | 4 / 4 | `nikto` `.env` exposure (`fintech.com`), `msfvenom` `hta-psh` (`shell.hta`) + `sendemail` phishing, `route add` + `portfwd -R`, Rejetto HFS 2.3m (`CVE-2024-23692`), PrintSpooler `getsystem` (`SYSTEM`) | [Read Walkthrough](./eCPPT/Client-Side%20Attacks/Client-Side%20Attacks%20CTF%201/README.md) |
| 2026-12-11 | Web Application Penetration Testing | Web Application Penetration Testing CTF 1 | Easy | 5 / 5 | `nmap -sV -sC`, `/robots.txt`, `/sitemap.xml`, arbitrary local file read (`/view_file?file=secret.txt`, `/etc/passwd`), `gobuster` directory discovery (`/special`) | [Read Walkthrough](./eCPPT/Web%20Application%20Penetration%20Testing/README.md) |

<br>

---

## 🛡️ Documentation & Assessment Standards

Every technical write-up in this portfolio adheres to rigorous documentation standards:
- **Scope & Mission Objectives:** Clear identification of targets, network scope, and authorization boundaries.
- **MITRE ATT&CK® Mapping:** Threat actor tactics and techniques mapped to every reconnaissance and exploitation step.
- **CVSS v3.1 Severity Scoring:** Quantitative vulnerability assessments to communicate real-world business risk.
- **Reproducible Methodology:** Verifiable terminal commands, syntax breakdowns, and defensive remediation insights.
- **Evidence & Verification:** Embedded visual proof including full terminal output, hashes, and tool outputs.
- **Remediation & Hardening:** Practical defensive guidance for system administrators and developers to patch identified weaknesses.

<br>

---

## ⚖️ Disclaimer & Code of Ethics
All security tests, vulnerability assessments, tools, and scripts documented in this repository were conducted strictly in authorized, isolated lab environments provided by **INE** for educational and certification training purposes. These techniques must never be applied against unauthorized targets or systems without explicit prior written consent.
