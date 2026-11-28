# # 🔐 Web Application Security Assessment – Mediroza General Hospital

**Reconnaissance, authentication review, data exposure assessment and professional reporting on an authorized training target, using Kali Linux**

![Skill](https://img.shields.io/badge/Skill-Cybersecurity-404040?style=flat-square&labelColor=C00000) ![Guest OS](https://img.shields.io/badge/Platform-Kali%20Linux-E87500?style=flat-square&labelColor=000000&logo=kalilinux&logoColor=white) ![Web Security](https://img.shields.io/badge/Focus-Web%20Application%20Security-0070C0?style=flat-square&labelColor=000000) ![Recon](https://img.shields.io/badge/Phase-Reconnaissance-238F89?style=flat-square&labelColor=000000) ![Penetration Testing](https://img.shields.io/badge/Penetration%20Testing-C00000?style=flat-square&labelColor=000000&logo=kalilinux&logoColor=white) ![Ethical Hacking](https://img.shields.io/badge/Ethical%20Hacking-E87500?style=flat-square&labelColor=000000) ![GitHub](https://img.shields.io/badge/GitHub-404040?style=flat-square&labelColor=0070C0&logo=github&logoColor=white) ![NetworkWalks](https://img.shields.io/badge/NetworkWalks-404040?style=flat-square&labelColor=C00000) ![Author](https://img.shields.io/badge/Mubassir-C00000?style=flat-square)

---

## 📌 Project Overview

This is my **Week 4 – Penetration Testing & Vulnerability Assessment** submission for the Networkwalks Cybersecurity Internship, Batch **B084**.

The project is a **web application security assessment** of the **Mediroza General Hospital** training website. The work follows a real assessment workflow: gather information, review the login interfaces, examine how sensitive data is exposed, and finish with a professional report that contains evidence, risk ratings and recommendations.

> **Note:** The target is a fictional hospital website provided by Networkwalks for training. All patient names, IDs and lab results shown in this repository are sample data.

---

## 🎯 Objectives

- Collect public information about the target using WHOIS and DNS lookups.
- Inspect HTTP response headers for security-relevant information.
- Identify the website technology stack with WhatWeb.
- Manually review the Patient Portal and Staff Portal login interfaces.
- Learn how PDF encryption and data protection work.
- Assess how sensitive patient information could be exposed.
- Document observations, evidence, risk ratings and recommendations.

---

## 🛡️ Scope & Authorization

| Item | Detail |
|---|---|
| 🎯 Target | Mediroza General Hospital training website |
| ✅ Authorization | Provided as part of the Networkwalks internship project |
| 🚫 Out of scope | Any real system, denial-of-service, or testing of other users' data |
| 🧪 Data | Sample/fictional patient records only |

⚠️ **Important:** Use these techniques only on systems you own or have written permission to test.

---

## 🧰 Tools Used

| 🧩 Tool | 🎯 Purpose |
|---|---|
| 🐉 Kali Linux | Testing platform |
| 🔎 WHOIS | Domain registration information |
| 🌐 Nslookup | DNS record lookups |
| 📡 cURL | HTTP request and header inspection |
| 🕵️ WhatWeb | Website technology identification |
| 🌍 Web browser | Manual review of portals and documents |

---

# 🪜 Assessment Modules

## M1 – Initial Access & Reconnaissance

**Goal:** Learn as much as possible about the target without disturbing it.

1. **WHOIS and DNS gathering**
   ```bash
   whois <target-domain>
   nslookup <target-domain>
   ```
2. **HTTP header inspection**
   ```bash
   curl -I https://<target-domain>
   ```
   Checked for server banners and missing security headers (for example `Content-Security-Policy`, `X-Frame-Options`, `Strict-Transport-Security`).
3. **Technology identification**
   ```bash
   whatweb https://<target-domain>
   ```
4. **Manual review of the Patient Portal and Staff Portal login pages**, looking at how the forms behave, what the error messages reveal, and what protections are visible.

![Mediroza homepage](screenshots/01-homepage.png)

![Patient Portal login page](screenshots/02-patient-portal-login.png)

**Observations:** _(add your WHOIS, DNS, header and WhatWeb results here)_

---

## M2 – Data Extraction & PDF Security

**Goal:** Understand how documents such as lab reports are delivered and how they should be protected.

- Reviewed a sample **Pathology Laboratory Report** PDF, which contains patient name, ID, date of birth, referring doctor and test results.
- Studied how **PDF encryption** works (password protection and permissions) and why medical documents need it.
- Noted that the report is marked *Confidential* and says it is for the named patient and referring clinician only, so access control around it matters.

![Sample lab report (sample data)](screenshots/03-lab-report.png)

**Observations:** _(add what you found about how the report is accessed and whether it is protected)_

---

## M3 – Data Exposure Assessment

**Goal:** Understand what sensitive information could be exposed and how serious that would be.

| 🔍 Data type | 📄 Where seen | ⚠️ Why it matters |
|---|---|---|
| Patient name, ID, date of birth | Lab report | Personal and identifying information |
| Medical test results | Lab report | Health data is highly sensitive |
| Referring doctor and lab reference number | Lab report | Helps link records to people |
| Server and technology details | HTTP headers / WhatWeb | Helps an attacker target known weaknesses |

Health records are special-category personal information. In South Africa this falls under **POPIA**, so exposure carries legal as well as ethical consequences.

---

## M4 – Final Report

The final report documents each observation with:

- Description of the issue
- Evidence (screenshot or command output)
- Risk rating (Low / Medium / High / Critical)
- Recommended fix

### Findings Summary

| # | Finding | Evidence | Risk | Recommendation |
|---|---|---|---|---|
| 1 | _(e.g. missing security headers)_ | `curl -I` output | _Low/Med_ | Add recommended headers |
| 2 | _(e.g. login form behaviour)_ | Screenshot | _Rating_ | _Fix_ |
| 3 | _(e.g. report document access)_ | Screenshot | _Rating_ | _Fix_ |

_Replace the rows above with your real findings._

---

# 🛠️ General Security Recommendations

- Use **parameterized queries** and server-side input validation on all login and search forms.
- Add **rate limiting, account lockout and multi-factor authentication** on the Patient and Staff portals.
- Show **generic login error messages** that do not reveal whether a username exists.
- Hide server version banners and add standard **security headers**.
- Enforce **authorization checks** so each patient can open only their own reports.
- **Encrypt** sensitive PDFs and avoid predictable document URLs.
- Use HTTPS everywhere and keep audit logs of access to patient records.

---

# 🐞 Challenges & Solutions

| Challenge | Solution |
|---|---|
| Deciding what is in scope | Confirmed the target and limits from the project brief before testing |
| Turning raw tool output into a report | Recorded the command, the output and a screenshot for every finding |
| Rating risk consistently | Considered impact (patient data) and ease of exploitation for each item |

---

# 💡 What I Learned

1. **Reconnaissance** – how much a target reveals through WHOIS, DNS, headers and technology fingerprints.
2. **Authentication concepts** – what makes a login page safe or weak.
3. **Data protection** – why encryption and access control matter for medical documents.
4. **Risk rating** – judging severity based on impact and likelihood.
5. **Professional reporting** – clear evidence and practical recommendations are as important as the testing.

---

# 🔐 Security & Ethical Use

This project is for **education only**. All testing was done against an authorized training website with sample data. I will only test systems I own or have written permission to test.

---

# 🔗 Tools & Resources

- **Kali Linux:** https://kali.org
- **WhatWeb:** https://github.com/urbanadventurer/WhatWeb
- **OWASP Top 10:** https://owasp.org/www-project-top-ten/
- **OWASP Secure Headers Project:** https://owasp.org/www-project-secure-headers/

---

# 👤 Author

**Mubassir**
Cybersecurity Intern, Networkwalks (Batch B084)
Instructor: Waqas Karim CCIE

---

## 📌 Project Information

**Program Name:** Cybersecurity at Networkwalks | **Week:** 04 | **Project:** Web Application Security Assessment – Mediroza General Hospital | **Repository:** GitHub
