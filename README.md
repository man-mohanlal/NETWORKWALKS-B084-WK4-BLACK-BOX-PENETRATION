# NETWORKWALKS-B084-WK4-BLACK-BOX-PENETRATION

**Mediroza General Hospital — Week 4 Black-Box Penetration Testing Project**  
**Program:** NetworkWalks Cybersecurity Internship (Batch B084 | Week 4)  
**Target:** `https://medirozahospital.com`  
**Assessment Type:** Authorized Black-Box Penetration Test  

---

## 📋 Project Overview
The objective of this Week 4 engagement was to perform an end-to-end black-box security assessment of **Mediroza General Hospital's** web infrastructure across four core milestones:

1. **Milestone 1 (M1) — Initial Access:** Perform reconnaissance, identify exposed entry points and authentication/access control weaknesses, and retrieve 3 confidential patient PDF lab reports.
2. **Milestone 2 (M2) — Data Extraction & Decryption:** Analyze the encryption protecting the 3 retrieved PDF reports and recover their plaintext contents.
3. **Milestone 3 (M3) — Post-Exploitation & Critical Data Exposure:** Inspect extracted files, metadata, and exposed server directories/backups to uncover sensitive organizational records (employee salaries and shareholder details).
4. **Milestone 4 (M4) — Penetration Testing Report:** Compile all technical evidence, risk ratings, and actionable remediation steps into a formal client report.

---

## 🛠️ Tools & Technologies Used
* **Reconnaissance & Fingerprinting:** `WhatWeb`, `cURL`, Browser DevTools
* **Directory & Content Discovery:** `ffuf`
* **Cryptanalysis & Password Recovery:** `pdf2john`, `Hashcat`, Custom Python Cracker (`pikepdf`), `pdftotext`
* **Documentation:** Markdown, Kali Linux

---

## 📸 Evidence & Repository Contents

| File Name | Milestone | Description |
| :--- | :--- | :--- |
| `whatweb.png` | M1 | Technology fingerprinting identifying web server, IP, headers, and platform details. |
| `cms-version-disclosure.png` | M1 | Disclosure of CMS version metadata (`Mediroza CMS`) in page source/headers. |
| `ffuf-directory.png` | M1 | Directory and endpoint enumeration uncovering hidden routes and portals. |
| `patient-portal.png` | M1 | Identification of the Patient Portal authentication entry point. |
| `patient-portal-post-bypass-listing.png` | M1 | Access gained to restricted patient report listing showing the 3 confidential PDF reports. |
| `hash-calculator-extraction.png` | M2 | Extraction of PDF encryption hashes for offline password analysis. |
| `password-cracker-pdf1.png` | M2 | Password recovery execution for Patient Lab Report 1. |
| `password-cracker-pdf2.png` | M2 | Password recovery execution for Patient Lab Report 2. |
| `hashcat-show-pdf3.png` | M2 | Cracked password verification via Hashcat (`--show`) for Patient Lab Report 3. |
| `decrypted-report.png` | M2 | Decrypted and readable pathology laboratory report contents. |
| `directory-listing-backup-exposed.png` | M3 | Exposed directory listing / backup files revealing sensitive internal hospital records. |

---

## 🔍 Key Findings Summary
* **Information & CMS Version Disclosure:** Publicly exposed server headers and CMS version details assisted in mapping the application stack.
* **Broken Authentication / Access Control:** Weaknesses in portal access handling allowed unauthorized access to restricted patient lab report listings.
* **Weak PDF Encryption Passwords:** Retrieved patient PDF files were protected with weak, dictionary-recoverable passwords.
* **Exposed Directory Listing & Backup Files:** Misconfigured web server auto-indexing exposed backup/internal directories containing sensitive staff and corporate data.

---

## 🛡️ High-Level Remediation Recommendations
* Enforce strong, parameterized authentication and strict server-side session/role validation on all patient and staff portals.
* Disable directory listing (`Options -Indexes` / autoindex) across all web server directories and remove publicly accessible backup files.
* Suppress unnecessary server version banners and CMS generator metadata in HTTP headers and HTML source.
* Use strong, randomly generated passwords or certificate-based encryption for sensitive patient and financial documents.

---

## 🙌 Acknowledgements
Special thanks to **Sir Waqas Karim (CCIE)** and the **NetworkWalks** team for their mentorship and structured hands-on labs throughout the Cybersecurity Internship program.
