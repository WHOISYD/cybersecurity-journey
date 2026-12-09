# SC-900: Microsoft Security Solutions and Microsoft Purview

*Notes from my SC-900 study session on December 9, 2026. Written in my own words.*

[← Back to Cybersecurity Journey](../README.md) · [Previous: Review, CIA Triad and Shared Responsibility](03-review-cia-and-shared-responsibility.md)

---

## 1. SIEM, SOAR, and Microsoft Sentinel

- **SIEM** (security information and event management): **collects logs** from many systems and **detects threats**.
- **SOAR** (security orchestration, automation, and response): **responds** to those threats **automatically**.
- **Microsoft Sentinel** is a **cloud-native SIEM and SOAR in one**. It does both jobs at the same time.
- Sentinel pulls in data from **Microsoft and non-Microsoft sources**, for example firewall logs from a third-party vendor.
- In Sentinel, the automated responses are called **playbooks**, and they're built on **Azure Logic Apps**.

## 2. Microsoft Defender XDR

**Defender XDR** (extended detection and response) protects specific things and **correlates alerts across its tools into one incident**, so an analyst sees one attack instead of separate alerts.

| Tool | What it protects | Examples |
|------|------------------|----------|
| **Defender for Endpoint** | Devices (laptops, phones) | Malware running on a laptop |
| **Defender for Office 365** | Email, links, and attachments | Phishing emails and malicious links |
| **Defender for Identity** | **On-premises Active Directory** accounts | Brute-force password guessing, pass-the-hash, lateral movement |
| **Defender for Cloud Apps** | SaaS apps (Dropbox, Salesforce). It's a **CASB** (cloud access security broker) | Shadow IT, like uploading company files to a personal Dropbox |

**Match the tool to where the attack happens:** email → Office 365, device → Endpoint, on-prem account → Identity, cloud app → Cloud Apps.

> **Analogy:** Defender is the guards posted at each door. Sentinel is the security office watching every camera, including the ones Defender doesn't cover. **Defender feeds its alerts up to Sentinel.**

## 3. Microsoft Defender for Cloud

- **Defender for Cloud** (not Cloud *Apps*) protects your **cloud infrastructure**: VMs, storage, and databases in **Azure, AWS, and Google Cloud**.
- **CSPM** (cloud security posture management) is one of its jobs. It gives you a **Secure Score** plus **recommendations** to fix weak settings.
- **Microsoft Secure Score** in the Defender portal is a different score. It covers **Microsoft 365** identities, email, and devices.

## 4. Microsoft Purview (Compliance and Data Governance)

Where Defender stops attackers, **Purview** protects and governs the **data itself**.

- **Sensitivity labels:** classify files and emails (like "Confidential") and can **encrypt** them or add a **watermark**. The label **travels with the file**, so protection stays even if it's emailed or copied to USB. Applied **manually or automatically**.
- **DLP** (data loss prevention): **blocks sensitive content** like SSNs or credit card numbers from being shared, **in the moment**. DLP looks at the content.
- **Insider risk management:** looks at a **person's behavior patterns over time**.
  - Signals come from **Microsoft 365 audit logs** (downloads, USB copies, uploads, printing, external email), plus an **HR connector** (for example, a resignation date).
  - A policy usually starts watching a user after a **triggering event**.
  - **Machine learning** builds a baseline of what's normal for each user and their peers to spot **anomalies**.
  - Activities add to a **risk score**, and a high score creates an **alert**. A **human** reviews it and makes the final call.
  - Users are **pseudonymized by default**.
- **Retention policies:** **keep** data for a set period, then **delete** it automatically (for example, keep all email for 7 years). **Retention labels** apply to specific items instead.
- **eDiscovery:** **finds and preserves** data for legal cases and investigations. It supports **legal holds** so nothing gets deleted while a case is open.
  - **Standard:** search, hold, and export.
  - **Premium:** adds analytics, custodian management, and deduplication.
- **Compliance Manager:** gives a **Compliance Score** and lists the **improvement actions left** for regulations like GDPR and ISO 27001.

> **Memory hook:** "Insider risk is a spy; DLP acts instantly."

## 5. Which tool?

| Scenario | Tool |
|----------|------|
| One tool to gather logs from everything (including a non-Microsoft firewall) and respond automatically | **Microsoft Sentinel** |
| A phishing link in an email | **Defender for Office 365** |
| Malware running on a laptop | **Defender for Endpoint** |
| Password guessing against on-premises Active Directory | **Defender for Identity** |
| Employees uploading company files to a personal Dropbox | **Defender for Cloud Apps** |
| "How secure are our Azure VMs, and what should we fix first?" | **Defender for Cloud** (Secure Score) |
| A spreadsheet of customer SSNs being emailed to a personal Gmail gets blocked | **DLP** |
| An employee downloads thousands of files right after giving notice | **Insider risk management** |
| Every file marked "Confidential" is encrypted and watermarked wherever it goes | **Sensitivity labels** |
| Keep every email for 7 years, then delete it automatically | **Retention policies** |
| Preserve and search every email from three employees for a lawsuit | **eDiscovery** |
| "How close are we to meeting GDPR, and what actions are left?" | **Compliance Manager** (Compliance Score) |

## Exam traps

- **SIEM vs. SOAR:** SIEM collects logs and detects; SOAR responds automatically. **Sentinel does both.**
- **Defender for Identity vs. Entra ID Protection:** Identity covers **on-premises AD**; Entra ID Protection covers **cloud sign-ins**.
- **Defender for Cloud vs. Defender for Cloud Apps:** Cloud = cloud **infrastructure** (VMs, storage). Cloud Apps = **SaaS apps** your employees use.
- **CSPM** is a **capability**, not the tool you open. The tool is **Defender for Cloud**.
- **Two Secure Scores:** Defender for Cloud's score covers Azure and other clouds. Microsoft Secure Score covers Microsoft 365.
- **DLP vs. insider risk management:** DLP blocks the **content** right away. Insider risk watches the **person's behavior** over time and alerts a human.

---

## Quick review

- Sentinel = cloud-native SIEM + SOAR; automated responses = playbooks (Azure Logic Apps)
- Defender XDR = Endpoint (devices), Office 365 (email), Identity (on-prem AD), Cloud Apps (SaaS, CASB); correlates alerts into one incident
- Defender for Cloud = cloud infrastructure; CSPM → Secure Score + recommendations
- Purview: sensitivity labels (classify/encrypt), DLP (block content), insider risk (watch behavior), retention (keep/delete), eDiscovery (legal), Compliance Manager (Compliance Score)
