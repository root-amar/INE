<div align="center">

# 🔴 eLearnSecurity Certified Professional Penetration Tester (eCPPT)

<p>
  <b>Practical penetration testing laboratories, pivoting workflows, client-side exploitation, and web security assessments for the INE eCPPT track.</b>
</p>

[![Platform - INE Security](https://img.shields.io/badge/Platform-INE%20Security-0078D4?style=for-the-badge&logo=target&logoColor=white)](https://ine.com/)
[![Track - eCPPT](https://img.shields.io/badge/Track-eCPPT%20(PTP)-red?style=for-the-badge&logo=shield&logoColor=white)](../README.md)
[![Labs Completed - 3 Labs](https://img.shields.io/badge/Labs%20Completed-3%20Labs-success?style=for-the-badge&logo=checkmarx&logoColor=white)](./README.md)
[![Flags Captured - 13 / 13](https://img.shields.io/badge/Flags%20Captured-13%20%2F%2013-brightgreen?style=for-the-badge&logo=adblock&logoColor=white)](./README.md)

</div>

---

## 🏆 Completed eCPPT Walkthroughs

| Date | Module / Area | Lab | Flags | Methodologies & Highlights | Walkthrough |
| :--- | :--- | :--- | :---: | :--- | :---: |
| 2026-12-02 | PowerShell for Pentesters | **PowerShell for Penetration Testers CTF 1** | 4 / 4 | Anonymous SMB (`Utilities`), `start-service.ps1` credential leak, Evil-WinRM, Metasploit `web_delivery` Meterpreter, SOCKS5/Proxychains pivot, writable IIS `wwwroot` (`cmdasp.aspx` RCE) | [Read Walkthrough](./powershell%20for%20pentester/README.md) |
| 2026-12-09 | Client-Side Attacks | **Client-Side Attacks CTF 1** | 4 / 4 | `nikto` `.env` exposure (`fintech.com`), `msfvenom` `hta-psh` (`shell.hta`) + `sendemail` phishing, `route add` + `portfwd -R`, Rejetto HFS 2.3m (`CVE-2024-23692`), PrintSpooler `getsystem` (`SYSTEM`) | [Read Walkthrough](./Client-Side%20Attacks/Client-Side%20Attacks%20CTF%201/README.md) |
| 2026-12-11 | Web Application Penetration Testing | **Web Application Penetration Testing CTF 1** | 5 / 5 | `nmap -sV -sC`, `/robots.txt`, `/sitemap.xml`, arbitrary local file read (`/view_file?file=secret.txt`, `/etc/passwd`), `gobuster` directory discovery (`/special`) | [Read Walkthrough](./Web%20Application%20Penetration%20Testing/README.md) |

---

## 📁 Directory Structure

```text
eCPPT/
├── README.md
├── powershell for pentester/
│   └── README.md
├── Client-Side Attacks/
│   └── Client-Side Attacks CTF 1/
│       └── README.md
└── Web Application Penetration Testing/
    └── README.md
```

---

[⬅️ Back to Main INE Portfolio](../README.md)
