# Week 4 – Black-Box Web Application Penetration Testing

**Cybersecurity Internship | Networkwalks | Batch B084**

## Project Overview

Successfully completed my final project as part of the four-week Cybersecurity Internship at Networkwalks.

For Week 4, I performed a **5-Day Black-Box Web Application Penetration Test** using Kali Linux.

The objective was to assess web application security, identify potential vulnerabilities, analyze security risks, and provide remediation recommendations.

## Objectives

- Perform domain and DNS reconnaissance.
- Identify open ports and running services.
- Perform web directory enumeration.
- Assess web application security.
- Test authentication and access control.
- Identify security vulnerabilities.
- Perform password security testing.
- Prepare a professional penetration testing report.

## Tools Used

| Tool | Purpose |
|---|---|
| Kali Linux | Penetration testing environment |
| VirtualBox | Virtual machine |
| WHOIS | Domain information gathering |
| Nslookup | DNS enumeration |
| Nmap | Port scanning and service detection |
| Gobuster | Directory enumeration |
| WAFW00F | Firewall detection |
| John the Ripper | Password recovery |
| Networkwalks Hash Calculator | PDF hash extraction |
| Firefox | Web application testing |

## Practical Implementation

### 1. Reconnaissance

Collected information about the target domain using reconnaissance tools.

**WHOIS Lookup**

```bash
whois medirozahospital.com
```

**DNS Enumeration**

```bash
nslookup medirozahospital.com
```

### 2. Network Scanning

Used Nmap to identify open ports and running services.

**Command:**

```bash
nmap -sV 199.188.201.16
```

Activities:
- Identified open ports.
- Detected running services.
- Performed service version detection.
- Examined exposed network services.

### 3. Directory Enumeration

Used Gobuster to discover directories and accessible resources.

**Command:**

```bash
gobuster dir -u https://medirozahospital.com/ -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
```

Activities:
- Enumerated website directories.
- Identified accessible paths.
- Examined restricted directories.
- Identified potentially exposed resources.

### 4. Web Application Firewall Detection

Used WAFW00F to check for Web Application Firewall protection.

**Command:**

```bash
wafw00f https://medirozahospital.com
```

Activities:
- Checked for WAF presence.
- Examined firewall fingerprinting results.
- Analyzed the detection output.

### 5. Web Application Security Testing

Performed black-box security testing on the web application.

Areas assessed:

- SQL Injection
- Authentication security
- Broken Access Control
- Insecure Direct Object Reference (IDOR)
- Information Disclosure
- Database Backup Exposure
- Username Enumeration
- Web Application Firewall protection

### 6. Password Security Assessment

Performed password security testing on password-protected PDF documents.

Activities:
- Extracted PDF password hashes.
- Examined PDF encryption.
- Performed dictionary-based password testing.
- Used password recovery tools.
- Evaluated password strength.

Tools used:
- John the Ripper
- Networkwalks Password Cracker
- Networkwalks Hash Calculator

## Vulnerabilities Identified

The final assessment documented nine security findings.

| ID | Vulnerability | Severity |
|---|---|---|
| F-01 | SQL Injection | Critical |
| F-02 | Broken Access Control | Critical |
| F-03 | Exposed Database Backup | Critical |
| F-04 | Weak PDF Encryption | High |
| F-05 | robots.txt Information Disclosure | High |
| F-06 | Verbose Error Messages | Medium |
| F-07 | Missing Web Application Firewall | Medium |
| F-08 | Exposed Network Services | Medium |
| F-09 | Username Enumeration | Low |

## Recommended Remediation

| Vulnerability | Recommendation |
|---|---|
| SQL Injection | Use prepared statements and parameterized queries. |
| Broken Access Control | Implement proper authorization checks. |
| Exposed Database Backup | Remove publicly accessible database backups. |
| Weak PDF Encryption | Use modern encryption standards and strong passwords. |
| Information Disclosure | Restrict sensitive directory information. |
| Verbose Errors | Implement secure error handling. |
| Missing WAF | Deploy and configure a Web Application Firewall. |
| Exposed Network Services | Disable unnecessary services and restrict access. |
| Username Enumeration | Use generic authentication error messages and rate limiting. |

## Key Learnings

Through this project, I gained practical experience in:

- Black-Box Web Application Penetration Testing.
- Passive and Active Reconnaissance.
- WHOIS and DNS Enumeration.
- Nmap Port Scanning.
- Service Version Detection.
- Directory Enumeration using Gobuster.
- WAF Detection using WAFW00F.
- Web Application Security Testing.
- SQL Injection and Access-Control Assessment.
- PDF Password Security Testing.
- Vulnerability Analysis and Remediation.
- Professional Penetration Testing Documentation.

## Final Deliverable

Successfully completed a professional Web Application Penetration Testing Report containing:

- Project scope and methodology.
- Reconnaissance results.
- Network scanning results.
- Web application assessment.
- Identified vulnerabilities.
- Severity classification.
- Security recommendations.
- Remediation roadmap.

## Internship Completion

Successfully completed my **4-Week Cybersecurity Internship at Networkwalks (Batch B084).**

This internship provided valuable hands-on experience with cybersecurity tools, penetration testing techniques, vulnerability assessment, and security documentation.

From setting up my first Kali Linux lab in Week 1 to completing a Black-Box Web Application Penetration Test in Week 4, every week provided an opportunity to learn and improve my practical skills.

**Four Weeks. Four Practical Milestones. One Step Forward in Cybersecurity!** 🚀

## Disclaimer

This project was performed as part of an authorized cybersecurity internship and training exercise.

All security testing was conducted within the assigned testing scope.

This repository is intended for educational and portfolio purposes only.

Confidential reports, patient information, personal data, credentials, and sensitive technical evidence are not included in this repository.

---

**Internship Organization:** Networkwalks  
**Program:** Cybersecurity  
**Batch:** B084  
**Duration:** 4 Weeks  
**Status:** Successfully Completed ✅

#Cybersecurity #Networkwalks #EthicalHacking #PenetrationTesting #KaliLinux
