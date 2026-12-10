# Awesome-Cloud-Email-Security

# Top Cloud Email Security Tools Ecosystem

<div align="center">

<a href="https://github.com"><img src="https://shields.io" alt="Awesome"/></a><a href="https://discord.gg"><img src="https://shields.io" alt="Discord" /></a>
[![GitHub_Stars](https://shields.io)](https://github.com)
[![GitHub Forks](https://shields.io)](https://github.com)
[![Contributions Welcome](https://shields.io)](CONTRIBUTING.md)
[![License: MIT](https://shields.io)](LICENSE)
<a href="https://github.com"><img alt="GitHub followers" src="https://shields.io" /></a>

</div>

---

# 🚀 Awesome Cloud Email Security

> 🌟 A curated directory of leading Cloud Email Security platforms, API-based Integrated Cloud Email Security (ICES) engines, AI behavioral anti-phishing suites, and open-source spam filtering, DMARC/DKIM/SPF governance, and detection-as-code repositories.

---

## 📌 Overview

Over **90% of enterprise cyberattacks** originate via email, evolving rapidly from legacy malware attachments to AI-crafted Business Email Compromise (BEC), QR-code phishing (Quishing), vendor email compromise (VEC), and SaaS token-theft lures. Modern **Cloud Email Security** shifts beyond traditional Secure Email Gateways (SEGs) to **API-native Integrated Cloud Email Security (ICES)** for Microsoft 365 and Google Workspace, **Detection-as-Code rules**, **Zero-Trust mailbox posture**, and **automated DMARC/BIMI authentication**.

This repository tracks the modern cloud email security landscape across two distinct layers:
- ☁️ **SaaS / Hosted Platforms**: Enterprise Secure Email Gateways, API-based ICES platforms, behavioral AI anti-BEC suites, and Zero-Trust mailbox security platforms (e.g., Cloudflare Area 1 Email Security, Avanan / Check Point Harmony Email, Proofpoint, Abnormal Security, Mimecast, Tessian, Material Security, Barracuda, Sublime Security, Ironscales).
- 🛠️ **Open-Source GitHub Projects**: High-speed spam & phishing filtering engines (`Rspamd`, `SpamAssassin`, `Haraka`), Detection-as-Code email platforms (`Sublime Security`), DMARC/DKIM/SPF parsers & visualizers (`parsedmarc`, `OpenDMARC`, `OpenDKIM`), self-hosted secure mail gateways (`Proxmox Mail Gateway`, `Mailu`, `Modoboa`), and phishing simulation frameworks (`Gophish`).

---

## 📑 Table of Contents

- [💡 Core Cloud Email Security Concepts](#-core-cloud-email-security-concepts)
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚖️ Disclaimer](#️-disclaimer)

---

## 💡 Core Cloud Email Security Concepts

| Concept / Standard | Full Form / Mechanism | Primary Focus |
|:---|:---|:---|
| **ICES vs. SEG Architecture** | Integrated Cloud Email Security (API) vs. Secure Email Gateway (MX) | 🛡️ Connecting directly via Microsoft Graph & Gmail APIs to inspect internal lateral emails, behavioral baselines, and post-delivery remediation without MX rerouting. |
| **Email Authentication & BIMI** | `SPF`, `DKIM`, `DMARC` (`p=reject`), `MTA-STS` & `BIMI` | 🔐 Cryptographically verifying domain sender legitimacy, preventing exact-domain spoofing, and enforcing TLS transport security. |
| **Behavioral AI & Detection-as-Code** | Identity Graph Anomalies, NLP BEC Detection & `MQL` Rules | 🧠 Detecting payloadless executive impersonation, supply-chain invoice fraud, and novel phishing kits via programmable detection rules. |

---

## 📊 Sector Overview & Market Dynamics

> The global Cloud Email Security market exceeds **$5.4 billion+** in 2026 and is projected to surpass **$11.8 billion by 2033** (**11.9%+ CAGR**), accelerated by generative AI phishing campaigns and Microsoft 365 / Google Workspace API adoption. Enterprise giants (**Proofpoint**, **Mimecast**, **Cloudflare Area 1**, **Check Point Avanan**, **Barracuda**) and behavioral/zero-trust innovators (**Abnormal Security**, **Material Security**, **Sublime Security**, **Tessian**, **Ironscales**) anchor commercial defense, while open-source engines (**Rspamd**, **Sublime Platform**, **Gophish**, **parsedmarc**, **SpamAssassin**) empower security teams to build transparent, self-hosted email security pipelines.

---

## ☁️ SaaS / Hosted Platforms

Below is a detailed comparison of commercial Cloud Email Security, ICES, and Zero-Trust Mailbox Protection platforms. Platforms are **sorted by size (market cap/valuation/parent scale, descending)**:

| Product | Company Size (Valuation / Funding / Scale) | Focus & Core Features | Deployment & Ecosystem Support | Pricing & Starting Tiers | Free Tier & Free Trial Limits |
|:---|:---|:---|:---|:---|:---|
| **[Cloudflare Area 1 Email Security](https://cloudflare.com)** | **~$35B–$45B+ Public Market Cap** (NYSE: NET; $162M Area 1 acquisition) | ☁️ Preemptive anti-phishing engine crawling malicious infrastructure ahead of campaign launch, integrated into Cloudflare Zero Trust. | Inline MX, API, or BCC deployment for Microsoft 365, Google Workspace & custom MTAs | **Per-user / Quote-based** (Starts ~$2–$5/user/mo depending on Cloudflare Zero Trust bundle) | **Permanent Free Tier**: Free Email Routing & DNS security + **Free Phishing Risk Assessment** |
| **[Avanan (Check Point Harmony Email)](https://checkpoint.com)** | **~$20B+ Public Market Cap** (NASDAQ: CHKP; $300M Avanan acquisition) | 🛡️ API-native Integrated Cloud Email Security (ICES) catching phishing, BEC, and malware inside M365/Google Workspace before inbox arrival. | 1-click API integration for Microsoft 365, Google Workspace, Slack & Microsoft Teams | **$3.50–$6.00/user/month** (Tiered across Protect, Advance, and Complete enterprise bundles) | **No permanent free tier**; **14-day full-featured free trial** with historical inbox scan |
| **[Proofpoint](https://proofpoint.com)** | **$12.3B Acquisition Scale** (Thoma Bravo private equity; Fortune 100 leader) | 🏛️ Enterprise human-centric email security suite combining Nexus AI threat detection, DLP, encryption, and security awareness training. | Inline SEG + API-based defense for Microsoft 365, Google Workspace & hybrid Exchange | **Quote-based** (Enterprise per-user annual subscription, typically starting ~$4–$10+/user/mo) | **No permanent free tier**; tailored enterprise email threat assessment and guided demo |
| **[Abnormal Security](https://abnormalsecurity.com)** | **$5.1B Valuation** ($546M+ raised, Series D unicorn) | 🧠 AI-native behavioral email security platform modeling identity graphs and communication patterns to stop BEC, VEC, and account takeover. | Native API integration for Microsoft 365, Google Workspace, Slack, Zoom & Teams | **Quote-based** (Enterprise per-mailbox annual contract scaled by organization size) | **No permanent free tier**; complimentary 30-day behavioral risk assessment & live demo |
| **[Mimecast](https://mimecast.com)** | **$5.8B Acquisition Scale** (Permira private equity; 42,000+ customers) | 🌐 Cloud email security, human risk management (via Aware/Code42), continuity archiving, and DMARC Analyzer suite. | Inline SEG + API deployment for Microsoft 365, Google Workspace & on-prem Exchange | **Quote-based** (Starts ~$3.50–$8.00+/user/mo across M1, M2, and M3 enterprise bundles) | **No permanent free tier**; interactive product tour and custom enterprise trial |
| **[Tessian (Acquired by Proofpoint)](https://tessian.com)** | **~$500M+ Acquisition Scale** (Acquired by Proofpoint) | 🔍 Human Layer Security platform preventing inbound spear-phishing as well as outbound misdirected emails and accidental data exfiltration. | Native API integration for Microsoft 365 and Google Workspace | **Quote-based** (Bundled within Proofpoint Human-Centric Security & Data Loss Prevention tiers) | **No permanent free tier**; guided behavioral DLP and misdirected email risk demo |
| **[Material Security](https://material.security)** | **$1.1B Valuation** ($166M+ raised, Series C unicorn; a16z backed) | 🔐 Zero-Trust cloud workspace security protecting sensitive emails at rest via MFA-gated message redaction, phishing triage, and posture management. | Deep API integration with Google Workspace and Microsoft 365 | **Quote-based** (Per-seat annual enterprise subscription across Phishing, Data & Posture modules) | **No permanent free tier**; tailored workspace posture audit and interactive demo |
| **[Barracuda Email Protection](https://barracuda.com)** | **~$4B+ Acquisition Scale** (KKR private equity; 200,000+ global customers) | 🐟 Comprehensive gateway + API email protection uniting spam/malware filtering, AI impersonation defense, incident response, and backup. | Inline SEG + Graph/Gmail API for Microsoft 365, Google Workspace & hybrid environments | **~$3.50–$9.00/user/month** (Essentials, Advanced, and Complete protection tiers) | **No permanent free tier**; **Free Email Threat Scan** + **14-day free trial** |
