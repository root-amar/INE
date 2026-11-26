<div align="center">
  <a href="../README.md">⬅️ <b>Back to Main Repository</b></a>
</div>

<br>

<div align="center">

# 🎯 INE Labs — Penetration Testing Student (eJPT) Portfolio

<p>
  <b>Practical hands-on lab solutions, CTF walk-throughs, and vulnerability assessment notes for the eLearnSecurity Junior Penetration Tester certification.</b>
</p>

[![Learning Path](https://img.shields.io/badge/Learning%20Path-Penetration%20Testing%20Student%20(PTS)-0078D4?style=for-the-badge&logo=target&logoColor=white)](https://ine.com/)
[![Certification](https://img.shields.io/badge/Certification-eJPT%20v2-orange?style=for-the-badge&logo=hackthebox&logoColor=white)](https://elearnsecurity.com/)
[![Labs Status](https://img.shields.io/badge/Completed-15%20Labs%20(100%25)-success?style=for-the-badge&logo=checkmarx&logoColor=white)](./README.md)
[![Flag Score](https://img.shields.io/badge/Flags%20Captured-64%20%2F%2064-brightgreen?style=for-the-badge&logo=adblock&logoColor=white)](./README.md)
[![Standards](https://img.shields.io/badge/Standards-MITRE%20ATT%26CK%20%7C%20CVSS%20v3.1-red?style=for-the-badge&logo=shield&logoColor=white)](https://attack.mitre.org/)

</div>

---

## 📊 Training Track & Progress Scorecard

| Metric | Details |
| :--- | :--- |
| **Training Platform** | **INE** (Interactive Network Experts) |
| **Learning Path** | **Penetration Testing Student (PTS)** |
| **Target Certification** | **eJPT** (Junior Penetration Tester Certification) |
| **Active Sections** | **Section 2: Assessment Methodologies**, **Section 4: Host & Network Penetration Testing**, **Section 5: Web Application Penetration Testing** |
| **Active Courses** | **Information Gathering**, **Vulnerability Assessment**, **System/Host Based Attacks**, **Network Based Attacks**, **Exploitation**, **The Metasploit Framework**, **Post-Exploitation**, **Introduction to Web & HTTP** |
| **Skill Checks Completed** | **15 Labs** (100% flag capture rate) |
| **Total Flags Captured** | **64 / 64** (5 in AM Lab 1, 4 in AM Lab 2, 4 in AM Lab 3, 4 in AM Lab 4, 4 in HN Lab 1, 4 in HN Lab 2, 4 in HN Lab 3, 4 in HN Lab 4, 4 in HN Lab 5, 6 in HN Lab 6, 5 in HN Lab 7, 4 in HN Lab 8, 4 in HN Lab 9, 4 in HN Lab 10, 4 in WA Lab 1) |
| **Documentation Standards** | **MITRE ATT&CK® Enterprise** mapping, **CVSS v3.1** risk scoring, reproducible commands |

<br>

---

## 🏆 Completed Labs & Skill Checks

| Date | Section / Course | Challenge / Lab | Difficulty | Flags Captured | Key Methodologies & Techniques | Walkthrough |
| :--- | :--- | :--- | :---: | :---: | :--- | :---: |
| 2026-10-14 | Assessment Methodologies: Information Gathering | Skill Check Lab 1 | Easy / Medium | 5 / 5 | Robots.txt inspection, HTML meta generator analysis, DIRB wordlist fuzzing (`big.txt`), `.bak` backup file extraction (`wp-config.bak`), HTTrack site mirroring | [Walkthrough](./Assessment%20Methodologies/Information%20Gathering%20CTF%201/README.md) |
| 2026-10-14 | Assessment Methodologies: Information Gathering | Skill Check Lab 2 | Easy / Medium | 4 / 4 | HTTP server banner disclosure, hidden paths via robots.txt, vsftpd anonymous access & credential extraction, MySQL database enumeration | [Walkthrough](./Assessment%20Methodologies/Information%20Gathering%20CTF%202/README.md) |
| 2026-10-15 | Assessment Methodologies: Information Gathering | Skill Check Lab 3 | Intermediate | 4 / 4 | Full TCP port scanning (`-p-`), custom Samba share fuzzing (`pubfiles`), Metasploit SID lookup (`smb_lookupsid`), SMB dictionary attack (`josh:purple`), vsftpd banner analysis & Hydra cracking (`alice:pretty`), OpenSSH pre-login warning banner inspection | [Walkthrough](./Assessment%20Methodologies/Information%20Gathering%20CTF%203/README.md) |
| 2026-10-16 | Assessment Methodologies: Vulnerability Assessment | Skill Check Lab 1 (CTF 4) | Easy / Medium | 4 / 4 | Nmap service enumeration, exposed `.git/` directory indexing, unauthenticated phpMyAdmin root access (`mysql.secret_info`), diagnostic disclosure via `phpinfo.php`, and `/passwords/` directory browsing | [Walkthrough](./Assessment%20Methodologies/Information%20Gathering%20CTF%204/README.md) |
| 2026-10-18 | Host & Network Penetration Testing: System/Host Based Attacks | Skill Check Lab 1 (CTF 1) | Easy / Medium | 4 / 4 | HTTP Basic Auth cracking (`bob`), WebDAV ASP webshell upload & execution, SMB brute-forcing (`administrator:pineapple`), Metasploit PsExec Meterpreter session, FreeRDP desktop access | [Walkthrough](./Host%20&%20Network%20Penetration%20Testing/System-Host%20Based%20Attacks%20CTF%201/README.md) |
| 2026-10-28 | Host & Network Penetration Testing: Exploitation | Skill Check Lab 1 (CTF 1) | Easy / Medium | 4 / 4 | FlatCore CMS 2.0.7 Authenticated RCE (`50262.py`), OpenSSH brute-force (`iamaweakuser:angel`), WordPress Duplicator 1.3.26 Arbitrary File Read (CVE-2020-11738), Passwordless SSH access (`iamacrazyfreeuser`) | [Walkthrough](./Host%20&%20Network%20Penetration%20Testing/Exploitation%20CTF%201/README.md) |
| 2026-11-02 | Host & Network Penetration Testing: System/Host Based Attacks | Skill Check Lab 2 (CTF 2) | Easy / Medium | 4 / 4 | Apache mod_cgi Shellshock RCE (`CVE-2014-6271`), libssh authentication bypass (`CVE-2018-10933`), Metasploit payload delivery, SUID binary relative path execution hijacking (`welcome` &rarr; `greetings`), root elevation | [Walkthrough](./Host%20&%20Network%20Penetration%20Testing/System-Host%20Based%20Attacks%20CTF%202/README.md) |
| 2026-10-30 | Web Application Penetration Testing: Introduction to Web & HTTP | Skill Check Lab 1 (CTF 1) | Easy / Medium | 4 / 4 | Local File Inclusion / Path Traversal (`view_file?file=/flag.txt`), Gobuster directory fuzzing (`/secured/`), THC-Hydra HTTP POST login brute-force (`guest:butterfly1`), SQL Injection authentication bypass (`admin' OR 1=1-- -`) | [Walkthrough](./Web%20Application%20Penetration%20Testing/Web%20Application%20Penetration%20Testing%20CTF%201/README.md) |
| 2026-11-02 | Host & Network Penetration Testing: The Metasploit Framework (MSF) | Skill Check Lab 1 (CTF 1) | Easy / Medium | 4 / 4 | Metasploit PostgreSQL DB integration, MSSQL CLR payload RCE (`mssql_clr_payload`), token privilege auditing (`SeImpersonatePrivilege`), PrintSpooler `getsystem` elevation, recursive System32 discovery | [Walkthrough](./Host%20&%20Network%20Penetration%20Testing/The%20Metasploit%20Framework%20CTF1/README.md) |
| 2026-11-03 | Host & Network Penetration Testing: The Metasploit Framework (MSF) | Skill Check Lab 2 (CTF 2) | Easy / Medium | 4 / 4 | Unauthenticated RSYNC service enumeration & sensitive backup sync, Roxy-WI unauthenticated RCE (CVE-2022-31137), Meterpreter interactive command shell, /etc/cron.d scheduled task forensics | [Walkthrough](./Host%20&%20Network%20Penetration%20Testing/The%20Metasploit%20Framework%20CTF%202/README.md) |
| 2026-11-18 | Host & Network Penetration Testing: Network Based Attacks | Skill Check Lab 1 (CTF 1) | Easy / Medium | 6 / 6 | Source port filter bypass (`Ncat -p 53`), SNMP community brute-force (`mngt`), SMB anonymous share enumeration, Hydra password attack (`svc_backup:chocolate`), SSH dynamic SOCKS pivoting (`-D 1080`), Proxychains internal file server compromise (`db_admin:Sql!Backup2024`) | [Walkthrough](./Host%20&%20Network%20Penetration%20Testing/Network%20Based%20Attacks%20CTF%201/README.md) |
| 2026-11-18 | Host & Network Penetration Testing: Post-Exploitation | Skill Check Lab 1 (CTF 1) | Easy / Medium | 5 / 5 | libssh Authentication Bypass (CVE-2018-10933), Linux local host enumeration (`/etc/passwd`, `/etc/group`, `/etc/cron.d`), world-writable `/etc/shadow` privilege escalation, OpenSSL custom password hash injection, root account compromise | [Walkthrough](./Host%20&%20Network%20Penetration%20Testing/Post-Exploitation%20CTF%201/README.md) |
| 2026-11-18 | Host & Network Penetration Testing: Post-Exploitation | Skill Check Lab 2 (CTF 2) | Easy / Medium | 4 / 4 | Windows OpenSSH Hydra password attack (`alice:princess1`), SAM registry / hashdump extraction, John the Ripper NTLM cracking (`david:orange`), SeImpersonatePrivilege exploitation via PrintSpoofer64, NT AUTHORITY\SYSTEM elevation | [Walkthrough](./Host%20&%20Network%20Penetration%20Testing/Post-Exploitation%20CTF%202/README.md) |
| 2026-11-19 | Host & Network Penetration Testing: Exploitation | Skill Check Lab 2 (CTF 2) | Easy / Medium | 4 / 4 | SMB dictionary attack (`tom`), NTLM hash dump harvesting & pass-the-hash (`nancy`), credential reuse on Microsoft FTP (`david:omnitrix_9901`), IIS webroot mapping, msfvenom ASPX webshell delivery, 64-bit Meterpreter reverse shell, C:\flag4.txt root compromise | [Walkthrough](./Host%20&%20Network%20Penetration%20Testing/Exploitation%20CTF%202/README.md) |
| 2026-11-26 | Host & Network Penetration Testing: Exploitation | Skill Check Lab 3 (CTF 3) | Easy / Medium | 4 / 4 | ProFTPD 1.3.5 `mod_copy` RCE (`CVE-2015-3306`), loopback TCP daemon `127.0.0.1:8888` (`letmein`), anonymous writable SMB `site-uploads` PHP webshell RCE, Python3 reverse shell (`www-data`), SUID `/usr/bin/find` root escalation | [Walkthrough](./Host%20&%20Network%20Penetration%20Testing/Exploitation%20CTF%203/README.md) |

<br>

---

## 🔬 Course Breakdown: Assessment Methodologies

### 🎯 Course: Information Gathering

#### Skill Check Lab 1: Web & Application Reconnaissance
- **Scope:** `http://target.ine.local` (`192.42.203.3`)
- **Key Techniques:** Passive and active information gathering, inspecting crawler rules in `robots.txt`, analyzing CMS version leakage in `<meta name="generator">`, detecting exposed configuration backups with DIRB and custom extension flags (`.bak`, `.tar.gz`), and performing full offline site mirroring with HTTrack.
- **Flags Captured:** 5 of 5 (`FLAG1` to `FLAG5`).
- **Full Write-up:** [Read Walkthrough](./Assessment%20Methodologies/Information%20Gathering%20CTF%201/README.md)

#### Skill Check Lab 2: Network Service Fingerprinting & Database Auditing
- **Scope:** `http://target.ine.local` (`192.198.222.3`)
- **Key Techniques:** Full service version fingerprinting with Nmap, identifying custom HTTP response headers (`Server: FLAG1_...`), navigating disallowed crawler endpoints in `robots.txt`, exploiting anonymous vsftpd access to retrieve database credentials, and connecting remotely to MySQL to dump the secret records table.
- **Flags Captured:** 4 of 4 (`FLAG1` to `FLAG4` MD5 hashes).
- **Full Write-up:** [Read Walkthrough](./Assessment%20Methodologies/Information%20Gathering%20CTF%202/README.md)

#### Skill Check Lab 3: Samba Fuzzing, MSRPC SID Lookup & Protocol Chaining
- **Scope:** `target.ine.local` (`192.126.190.3`)
- **Key Techniques:** Executing full TCP range scans (`-p-`) to discover non-standard services (vsftpd on port 5554), writing a custom bash wordlist script (`share.sh`) to locate the anonymous `pubfiles` SMB share, utilizing Metasploit's MSRPC SID lookup (`smb_lookupsid`) to extract valid local usernames, dictionary cracking SMB passwords (`josh:purple`), parsing vsftpd pre-login reminders to target weak accounts with Hydra (`alice:pretty`), and capturing legal warning banners over OpenSSH (`/etc/issue.net`).
- **Flags Captured:** 4 of 4 (`FLAG1` to `FLAG4` MD5 hashes).
- **Full Write-up:** [Read Walkthrough](./Assessment%20Methodologies/Information%20Gathering%20CTF%203/README.md)

### 🎯 Course: Vulnerability Assessment

#### Skill Check Lab 1 (CTF 4): Web Misconfigurations, Exposed VCS & Unauthenticated Consoles
- **Scope:** `target.ine.local` (`192.220.66.3`)
- **Key Techniques:** Identifying exposed `.git/` repository with enabled directory browsing to extract secret files, accessing unauthenticated phpMyAdmin consoles running as `root@localhost` to extract sensitive database rows (`secret_info`), leveraging DIRB to uncover `phpinfo.php` diagnostic pages disclosing internal server variables, and discovering exposed credential storage in `/passwords/`.
- **Flags Captured:** 4 of 4 (`FLAG1` to `FLAG4` MD5 hashes).
- **Full Write-up:** [Read Walkthrough](./Assessment%20Methodologies/Information%20Gathering%20CTF%204/README.md)

<br>

---

## 🔬 Course Breakdown: Host & Network Penetration Testing

### 🎯 Course: System/Host Based Attacks

#### Skill Check Lab 1: WebDAV Exploitation, SMB Credential Attacks & Remote Desktop Access
- **Scope:** `target1.ine.local` (`10.5.17.248`), `target2.ine.local` (`10.5.16.171`)
- **Key Techniques:** Automated HTTP Basic Auth cracking with THC-Hydra (`bob`), WebDAV method and execution verification using DAVTest, interactive WebDAV file management via Cadaver, uploading an ASP webshell for remote command execution on IIS 10.0, SMB dictionary attack against Windows Server (`administrator:pineapple`), Metasploit PsExec service injection for Meterpreter access, and FreeRDP graphical administrative session.
- **Flags Captured:** 4 of 4 (`FLAG1` to `FLAG4` MD5 hashes).
- **Full Write-up:** [Read Walkthrough](./Host%20&%20Network%20Penetration%20Testing/System-Host%20Based%20Attacks%20CTF%201/README.md)

#### Skill Check Lab 2: Apache CGI Shellshock, libssh Authentication Bypass & SUID Hijacking
- **Scope:** `target1.ine.local` (`192.123.62.3`), `target2.ine.local` (`192.123.62.4`)
- **Key Techniques:** Nmap network discovery and NSE Shellshock detection, DIRB directory enumeration discovering `/browser.cgi`, exploiting Apache mod_cgi Shellshock (`CVE-2014-6271`) via Metasploit to obtain initial shell access on Target 1, recovering root and hidden webroot flags, exploiting libssh Server Authentication Bypass (`CVE-2018-10933`) via Metasploit on Target 2, upgrading to interactive PTY shell (`user`), reverse-engineering custom SUID binary `/home/user/welcome`, and hijacking relative command execution (`greetings`) to escalate to root (`#`).
- **Flags Captured:** 4 of 4 (`FLAG1` to `FLAG4` MD5 hashes).
- **Full Write-up:** [Read Walkthrough](./Host%20&%20Network%20Penetration%20Testing/System-Host%20Based%20Attacks%20CTF%202/README.md)

<br>

### 🎯 Course: Exploitation

#### Skill Check Lab 1 (CTF 1): Web Application RCE, OpenSSH Brute-Force & WordPress Arbitrary File Read
- **Scope:** `target1.ine.local` (`192.225.24.3`), `target2.ine.local` (`192.116.99.4`)
- **Key Techniques:** FlatCore CMS 2.0.7 ACP authentication (`admin:password1`), authenticated arbitrary file upload exploit (`50262.py` / CVE-2021-39608) yielding interactive web shell (`www-data`), `/etc/passwd` enumeration, THC-Hydra dictionary attack cracking SSH credentials (`iamaweakuser:angel`), WordPress plugin enumeration discovering Duplicator 1.3.26, Metasploit arbitrary file read module (`auxiliary/scanner/http/wp_duplicator_file_read` / CVE-2020-11738) extracting `/flag3.txt` and `/etc/passwd`, and passwordless SSH compromise of account `iamacrazyfreeuser`.
- **Flags Captured:** 4 of 4 (`FLAG1` to `FLAG4` MD5 hashes).
- **Full Write-up:** [Read Walkthrough](./Host%20&%20Network%20Penetration%20Testing/Exploitation%20CTF%201/README.md)

#### Skill Check Lab 2 (CTF 2): SMB Password Spraying, NTLM Pass-the-Hash & FTP IIS Webshell Execution
- **Scope:** `target.ine.local` (`WIN-M878Q9NE9S6` / `10.5.20.142` / `10.5.19.95`)
- **Key Techniques:** Nmap service discovery identifying Windows Server 2012 R2 running Microsoft FTP Service (21/tcp), IIS 8.5 (80/tcp), and SMB (445/tcp), online SMB dictionary attack using Metasploit `auxiliary/scanner/smb/smb_login` with `unix_passwords.txt` cracking user `tom`, extracting Flag 1 and unencrypted NTLM hash dump `leaked-hashes.txt` from the `HRDocuments` share, spraying hashes against user `nancy` to uncover valid NTLM credentials (`aad3b435b51404eeaad3b435b51404ee:b3ddea4b4b957f3e037af75cfe5317ad`), connecting to `ITResources` via `smbclient` with `--pw-nt-hash` to recover Flag 2 and a plaintext credential hint (`david:omnitrix_9901`), authenticating to Microsoft FTP Service to discover FTP root mapped directly to IIS webroot (`C:\inetpub\wwwroot`), downloading Flag 3, generating 64-bit Windows Meterpreter reverse TCP ASPX payload (`msfvenom`), staging `payload.aspx` via FTP, triggering execution with `curl`, catching reverse shell via `multi/handler`, and recovering `C:\flag4.txt`.
- **Flags Captured:** 4 of 4 (`FLAG1` to `FLAG4` MD5 hashes).
- **Full Write-up:** [Read Walkthrough](./Host%20&%20Network%20Penetration%20Testing/Exploitation%20CTF%202/README.md)

#### Skill Check Lab 3 (CTF 3): ProFTPD `mod_copy` RCE, Anonymous Samba Webshell & SUID `/usr/bin/find` Root PrivEsc
- **Scope:** `target1.ine.local` (`192.115.255.3` / `192.56.253.3`), `target2.ine.local` (`192.56.253.4`)
- **Key Techniques:** Full TCP scanning identifying ProFTPD 1.3.5 (`21/tcp`) and Apache HTTP 2.4.41 (`80/tcp`) on Target 1, exploiting ProFTPD `mod_copy` RCE (`CVE-2015-3306`) via Metasploit (`exploit/unix/ftp/proftpd_modcopy_exec`) to drop and trigger PHP payload in `/var/www/html`, extracting Flag 1 and secret passphrase `letmein` from `/flag1.txt`, querying loopback TCP service `127.0.0.1:8888` via Netcat to recover Flag 2, enumerating Target 2 Samba `smbd 4.6.2` exposing writable anonymous share `site-uploads` mapped to Apache webroot, uploading `shell.php` (`<?php system($_GET['cmd']); ?>`), invoking Python3 PTY reverse shell (`www-data`), extracting `/flag3.txt`, enumerating SUID binaries (`find / -perm -4000`), escalating to `root` via `/usr/bin/find` (`find . -exec /bin/sh -p \; -quit`), and capturing `/root/flag4.txt`.
- **Flags Captured:** 4 of 4 (`FLAG1` to `FLAG4` MD5 hashes).
- **Full Write-up:** [Read Walkthrough](./Host%20&%20Network%20Penetration%20Testing/Exploitation%20CTF%203/README.md)

<br>

### 🎯 Course: The Metasploit Framework (MSF)

#### Skill Check Lab 1 (CTF 1): MSSQL CLR RCE, Token Impersonation & SYSTEM Escalation
- **Scope:** `target.ine.local` (`10.5.26.81` / `10.5.16.19`)
- **Key Techniques:** Nmap service discovery identifying MSSQL Server 2012 SP3 (`WIN-5BQ220KH4SO`), initializing PostgreSQL backend with `msfconsole`, exploiting Microsoft SQL Server via Common Language Runtime assembly injection (`exploit/windows/mssql/mssql_clr_payload`), establishing 64-bit Meterpreter reverse shell, retrieving Flag 1 (`C:\flag1.txt`), exfiltrating Flag 2 (`C:\Windows\System32\config\flag2.txt`), recursive discovery locating Flag 3 hint (`C:\Windows\System32\drivers\etc\EscaltePrivilageToGetThisFlag.txt`), auditing token rights (`SeImpersonatePrivilege`), escalating to `NT AUTHORITY\SYSTEM` via `getsystem` (PrintSpooler named pipe impersonation), and extracting Flag 4 from the Administrator Desktop.
- **Flags Captured:** 4 of 4 (`FLAG1` to `FLAG4` MD5 hashes).
- **Full Write-up:** [Read Walkthrough](./Host%20&%20Network%20Penetration%20Testing/The%20Metasploit%20Framework%20CTF1/README.md)

#### Skill Check Lab 2 (CTF 2): RSYNC Backup Misconfiguration, Roxy-WI RCE & Cron Task Forensics
- **Scope:** `target1.ine.local` (`192.211.160.3`), `target2.ine.local` (`192.211.160.4`)
- **Key Techniques:** Nmap service fingerprinting identifying non-standard RSYNC daemon on port 873/tcp and Roxy-WI web console on ports 80/443/tcp, RSYNC anonymous share extraction (`backupwscohen`) recovering Flag 1 banner and Flag 2 inside `pii_data.xlsx`, weaponizing Metasploit unauthenticated command injection module (`exploit/linux/http/roxy_wi_exec` / CVE-2022-31137), establishing Python Meterpreter session as `www-data`, retrieving Flag 3 (`/flag.txt`), and analyzing `/etc/cron.d/www-data-cron` scheduled execution to capture Flag 4.
- **Flags Captured:** 4 of 4 (`FLAG1` to `FLAG4` MD5 hashes).
- **Full Write-up:** [Read Walkthrough](./Host%20&%20Network%20Penetration%20Testing/The%20Metasploit%20Framework%20CTF%202/README.md)

<br>

### 🎯 Course: Network-Based Attacks

#### Skill Check Lab 1 (CTF 1): Source Port Evasion, SNMP Community Brute-Force & SSH SOCKS Pivoting
- **Scope:** `target1.ine.local` (`10.5.20.178`), `target2.ine.local` (`10.5.20.179`)
- **Key Techniques:** Bypassing stateful firewall / iptables rules via source port 53 (`ncat -p 53`), SNMP community string brute-force with `onesixtyone` recovering `mngt`, anonymous SMB share enumeration, THC-Hydra password attacks against Linux SSH (`svc_backup:chocolate`), establishing dynamic SSH SOCKS pivoting (`-D 1080`), and routing Proxychains through to the isolated internal target (`10.5.20.179`) to extract SQL backup credentials (`db_admin:Sql!Backup2024`).
- **Flags Captured:** 6 of 6 (`FLAG1` to `FLAG6` MD5 hashes).
- **Full Write-up:** [Read Walkthrough](./Host%20&%20Network%20Penetration%20Testing/Network%20Based%20Attacks%20CTF%201/README.md)

<br>

### 🎯 Course: Post-Exploitation

#### Skill Check Lab 1 (CTF 1): Linux Local Enumeration, libssh Auth Bypass & World-Writable /etc/shadow
- **Scope:** `target1.ine.local` (`192.120.249.4`), `target2.ine.local` (`192.120.249.3`)
- **Key Techniques:** Exploiting libssh Server Authentication Bypass (`CVE-2018-10933`) via Metasploit module `auxiliary/scanner/ssh/libssh_auth_bypass` to compromise Target 1, deep local enumeration across `/etc/passwd`, `/etc/group`, `/etc/cron.d/`, and `/etc/hosts`, extracting plaintext lateral credentials (`john:Pass@john123`) from `/home/user/credentials.txt`, authenticating to Target 2, identifying misconfigured world-writable permissions on `/etc/shadow`, generating custom SHA-512 root password hash via `openssl passwd -1 -salt abc password`, replacing the root hash in `/etc/shadow`, elevating to root (`su root`), and extracting the final flag.
- **Flags Captured:** 5 of 5 (`FLAG1` to `FLAG5` MD5 hashes).
- **Full Write-up:** [Read Walkthrough](./Host%20&%20Network%20Penetration%20Testing/Post-Exploitation%20CTF%201/README.md)

#### Skill Check Lab 2 (CTF 2): Windows OpenSSH Brute-Force, SAM Hash Cracking & PrintSpoofer SYSTEM PrivEsc
- **Scope:** `target.ine.local` (`WIN-GQ7PTVEC6HL` / `10.5.22.199`)
- **Key Techniques:** Nmap service discovery identifying Windows Server 2012 R2 running OpenSSH for Windows (22/tcp), MSRPC (135/tcp), SMB (445/tcp), and RDP (3389/tcp), conducting targeted SSH dictionary attack using THC-Hydra with `unix_passwords.txt` recovering `alice:princess1`, extracting Flag 1 from Alice's profile, retrieving SAM registry backup hashes from `C:\Users\alice\hashdump.txt`, cracking David's NTLM hash with John the Ripper (`rockyou.txt`) yielding `david:orange`, logging in as David to capture Flag 2, auditing user token rights to identify enabled `SeImpersonatePrivilege`, transferring `PrintSpoofer64.exe` via SCP, weaponizing named pipe impersonation to spawn an interactive shell as `NT AUTHORITY\SYSTEM`, extracting Flag 3 from `C:\Windows\System32\config\flag3.txt`, and navigating the hidden folder structure to extract Flag 4 from `C:\Users\Administrator\flag\flag4.txt`.
- **Flags Captured:** 4 of 4 (`FLAG1` to `FLAG4` MD5 hashes).
- **Full Write-up:** [Read Walkthrough](./Host%20&%20Network%20Penetration%20Testing/Post-Exploitation%20CTF%202/README.md)

<br>

---

## 🔬 Course Breakdown: Web Application Penetration Testing

### 🎯 Course: Introduction to the Web & HTTP Protocol

#### Skill Check Lab 1 (CTF 1): LFI / Path Traversal, Directory Fuzzing, Credential Attacks & SQLi Auth Bypass
- **Scope:** `http://target.ine.local` (`192.162.243.3`)
- **Key Techniques:** Nmap service fingerprinting identifying Gunicorn WSGI HTTP server, Local File Inclusion (LFI) via `/view_file?file=/flag.txt` extracting Flag 1 from the filesystem root, Gobuster directory brute-forcing with `common.txt` revealing hidden `/secured/` endpoint listing sensitive JSON artifacts (`flag.txt`), THC-Hydra dictionary attack on HTTP POST login form cracking credentials (`guest:butterfly1`) to extract Flag 3 from user profile, and SQL injection authentication bypass (`admin' OR 1=1-- -`) hijacking administrative account to capture Flag 4.
- **Flags Captured:** 4 of 4 (`FLAG1` to `FLAG4`).
- **Full Write-up:** [Read Walkthrough](./Web%20Application%20Penetration%20Testing/Web%20Application%20Penetration%20Testing%20CTF%201/README.md)

<br>

---

## 🗺️ Penetration Testing Student (eJPT) Learning Roadmap

Official curriculum tracking directly aligned with the INE training portal:

### 🔰 Section 1: Welcome
- [x] Penetration Testing Student Overview *(Video)*

### 🔍 Section 2: Assessment Methodologies
- [x] **Assessment Methodologies: Information Gathering** *(5h 34m | Alexis Ahmed)*
  - [x] **Skill Check Lab 1** *(5/5 Flags Captured)*
  - [x] **Skill Check Lab 2** *(4/4 Flags Captured)*
  - [x] **Skill Check Lab 3** *(4/4 Flags Captured)*
- [ ] **Assessment Methodologies: Footprinting & Scanning** *(11h 16m | Alexis Ahmed)*
- [ ] **Assessment Methodologies: Enumeration** *(8h 45m | Alexis Ahmed)*
- [ ] **Assessment Methodologies: Vulnerability Assessment** *(7h 1m | Alexis Ahmed)*
  - [x] **Skill Check Lab 1** *(4/4 Flags Captured)*

### 🛡️ Section 3: Host & Networking Auditing
- [ ] **Assessment Methodologies: Auditing Fundamentals** *(3h 58m | Alexis Ahmed)*

### 💻 Section 4: Host & Network Penetration Testing
- [x] **Host & Network Penetration Testing: System/Host Based Attacks** *(20h 28m | Alexis Ahmed)*
  - [x] **Skill Check Lab 1** *(4/4 Flags Captured)*
  - [x] **Skill Check Lab 2** *(4/4 Flags Captured)*
- [x] **Host & Network Penetration Testing: Network-Based Attacks** *(4h 47m | Alexis Ahmed)*
  - [x] **Skill Check Lab 1** *(6/6 Flags Captured)*
- [x] **Host & Network Penetration Testing: The Metasploit Framework (MSF)** *(35h 29m | Alexis Ahmed)*
  - [x] **Skill Check Lab 1** *(4/4 Flags Captured)*
  - [x] **Skill Check Lab 2** *(4/4 Flags Captured)*
- [x] **Host & Network Penetration Testing: Exploitation** *(20h 49m | Alexis Ahmed)*
  - [x] **Skill Check Lab 1** *(4/4 Flags Captured)*
  - [x] **Skill Check Lab 2** *(4/4 Flags Captured)*
  - [x] **Skill Check Lab 3** *(4/4 Flags Captured)*
- [x] **Host & Network Penetration Testing: Post-Exploitation** *(26h 33m | Alexis Ahmed)*
  - [x] **Skill Check Lab 1** *(5/5 Flags Captured)*
  - [x] **Skill Check Lab 2** *(4/4 Flags Captured)*
- [ ] **Host & Network Penetration Testing: Social Engineering** *(3h 11m | Alexis Ahmed)*

### 🌐 Section 5: Web Application Penetration Testing
- [x] **Web Application Penetration Testing: Introduction to the Web & HTTP Protocol** *(11h 51m | Alexis Ahmed)*
  - [x] **Skill Check Lab 1** *(4/4 Flags Captured)*

### 🤖 Section 6: AI Enhanced Pentesting
- [ ] **Offensive AI: Generative AI for Pentesters** *(4h 44m | Alexis Ahmed)*

<br>

---

## ⚖️ Disclaimer & Code of Ethics
All activities, tools, scripts, and walkthroughs documented in this repository were performed in authorized virtual lab environments provided by **INE** solely for educational and certification training purposes. Techniques and methodologies presented are intended to improve security posture and support defensive remediation.
