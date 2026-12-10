# Awesome-Cloud-Email-Security

## Top Cloud Email Security Tools Ecosystem

<div align="center">

![Awesome Cloud Email Security Banner](assets/banner.svg)

  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-✔-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Cloud-Email-Security?style=flat-square&logo=github&color=gold" alt="Stars"/>
  <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Cloud-Email-Security?style=flat-square&logo=github&color=blue" alt="Forks"/>
  <img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Cloud-Email-Security?style=flat-square&logo=github&color=green" alt="Issues"/>
  <img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Cloud-Email-Security?style=flat-square&color=orange" alt="License"/>
  <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square&logo=github" alt="PRs Welcome"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>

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

> The global Cloud Email Security market exceeds **$5.4 billion+** in 2026 and is projected to surpass **$11.8 billion by 2033** (**11.9%+ CAGR**), driven by generative AI phishing, Business Email Compromise (BEC), and Microsoft 365 / Google Workspace API adoption. The sector is **moderately fragmented**—no single vendor holds a winner-take-all monopoly—with competition split between enterprise Secure Email Gateways (SEGs), API-native Integrated Cloud Email Security (ICES) platforms, and specialized DMARC/human-layer vendors, alongside steady M&A consolidation.

---

## ☁️ SaaS / Hosted Platforms

Below is a detailed comparison of commercial Cloud Email Security, ICES, and Zero-Trust Mailbox Protection platforms. Platforms are **sorted by size (market cap/valuation/parent scale, descending)**:

| Product | Company Size (Valuation / Funding / Scale) | Focus & Core Features | Deployment & Ecosystem Support | Pricing & Starting Tiers | Free Tier & Free Trial Limits |
|:---|:---|:---|:---|:---|:---|
| **[Cloudflare Area 1 Email Security](https://cloudflare.com)** | **~$35B–$45B+ Public Market Cap** (NYSE: NET; $162M Area 1 acquisition) | ☁️ Preemptive anti-phishing engine crawling malicious infrastructure ahead of campaign launch, integrated into Cloudflare Zero Trust. | Inline MX, API, or BCC deployment for Microsoft 365, Google Workspace & custom MTAs | **$2.00/user/month** starting tier (bundled with Cloudflare Zero Trust; ~$5.00/user/month standalone) | **Free Forever Plan**: Unlimited Email Routing & DNS security (up to 200 routing rules) + **30-day free Phishing Risk Assessment** |
| **[Avanan (Check Point Harmony Email)](https://checkpoint.com)** | **~$20B+ Public Market Cap** (NASDAQ: CHKP; $300M Avanan acquisition) | 🛡️ API-native Integrated Cloud Email Security (ICES) catching phishing, BEC, and malware inside M365/Google Workspace before inbox arrival. | 1-click API integration for Microsoft 365, Google Workspace, Slack & Microsoft Teams | **$3.50/user/month** starting tier (Protect bundle; $4.50–$6.00/user/month for Advance & Complete) | **14-day free trial**: Full-featured protection for up to 500 mailboxes + historical inbox threat scan |
| **[Proofpoint](https://proofpoint.com)** | **$12.3B Acquisition Scale** (Thoma Bravo private equity; Fortune 100 leader) | 🏛️ Enterprise human-centric email security suite combining Nexus AI threat detection, DLP, encryption, and security awareness training. | Inline SEG + API-based defense for Microsoft 365, Google Workspace & hybrid Exchange | **$4.00/user/month** starting tier (Essentials Business; $6.00–$10.00+/user/month for Enterprise) | **30-day free trial**: Full-featured Proofpoint Essentials evaluation for up to 250 users |
| **[Mimecast](https://mimecast.com)** | **$5.8B Acquisition Scale** (Permira private equity; 42,000+ customers) | 🌐 Cloud email security, human risk management (via Aware/Code42), continuity archiving, and DMARC Analyzer suite. | Inline SEG + API deployment for Microsoft 365, Google Workspace & on-prem Exchange | **$3.50/user/month** starting tier (M1/M2 bundles; $5.50–$8.00+/user/month for M3 enterprise) | **30-day free trial**: Enterprise email security & DMARC Analyzer evaluation for up to 250 mailboxes |
| **[Abnormal Security](https://abnormalsecurity.com)** | **$5.1B Valuation** ($546M+ raised, Series D unicorn) | 🧠 AI-native behavioral email security platform modeling identity graphs and communication patterns to stop BEC, VEC, and account takeover. | Native API integration for Microsoft 365, Google Workspace, Slack, Zoom & Teams | **$3.00/mailbox/month** starting tier (Inbound Email Security; $5.00+/mailbox/month with ATO & Posture) | **30-day free trial**: Read-only behavioral risk assessment scanning 90 days of historical M365/Google Workspace mail |
| **[Barracuda Email Protection](https://barracuda.com)** | **~$4B+ Acquisition Scale** (KKR private equity; 200,000+ global customers) | 🐟 Comprehensive gateway + API email protection uniting spam/malware filtering, AI impersonation defense, incident response, and backup. | Inline SEG + Graph/Gmail API for Microsoft 365, Google Workspace & hybrid environments | **$3.50/user/month** starting tier (Essentials; $5.50–$9.00/user/month for Advanced & Complete) | **14-day free trial**: Full-featured cloud email protection for up to 100 users + free Email Threat Scan |
| **[Material Security](https://material.security)** | **$1.1B Valuation** ($166M+ raised, Series C unicorn; a16z backed) | 🔐 Zero-Trust cloud workspace security protecting sensitive emails at rest via MFA-gated message redaction, phishing triage, and posture management. | Deep API integration with Google Workspace and Microsoft 365 | **$4.00/seat/month** starting tier (Email Security module; $7.00+/seat/month for full Workspace Posture) | **14-day free trial**: Guided workspace posture audit & phishing triage evaluation for up to 500 seats |
| **[Tessian (Acquired by Proofpoint)](https://tessian.com)** | **~$500M+ Acquisition Scale** (Acquired by Proofpoint) | 🔍 Human Layer Security platform preventing inbound spear-phishing as well as outbound misdirected emails and accidental data exfiltration. | Native API integration for Microsoft 365 and Google Workspace | **$4.50/user/month** starting tier (Defender/Guardian modules; bundled in Proofpoint Human-Centric tiers) | **30-day free trial**: Misdirected email & spear-phishing risk assessment for up to 250 mailboxes |


---

## 🛠️ Open-Source GitHub Projects

### ⭐ Top Open-Source Repositories (Ranked by Stars)

Sorted by GitHub Stars_Count (descending). Click any Stars_Badge to view the repository's stargazers:

| Repository | GitHub_Stars | Category | Key Capabilities |
|:---|:---|:---|:---|
| **[Gophish](https://github.com/gophish/gophish)** | [![GitHub_Stars](https://img.shields.io/github/stars/gophish/gophish?style=social&color=white)](https://github.com/gophish/gophish/stargazers) | 🎣 Phishing Simulation | Open-source phishing framework for security awareness training, campaign tracking, and credential-harvesting simulations. |
| **[Mailu](https://github.com/Mailu/Mailu)** | [![GitHub_Stars](https://img.shields.io/github/stars/Mailu/Mailu?style=social&color=white)](https://github.com/Mailu/Mailu/stargazers) | 🐳 Containerized Mail Suite | Simple, full-featured Docker-based mail server with built-in Rspamd antispam, antivirus, and DKIM/DMARC support. |
| **[Rspamd](https://github.com/rspamd/rspamd)** | [![GitHub_Stars](https://img.shields.io/github/stars/rspamd/rspamd?style=social&color=white)](https://github.com/rspamd/rspamd/stargazers) | ⚡ High-Speed Spam Filtering | Fast, modular C/Lua spam filtering system with neural networks, fuzzy hashing, SPF/DKIM/DMARC, and ratelimiting. |
| **[Haraka](https://github.com/haraka/Haraka)** | [![GitHub_Stars](https://img.shields.io/github/stars/haraka/Haraka?style=social&color=white)](https://github.com/haraka/Haraka/stargazers) | 🚀 Node.js SMTP Server | High-performance, plugin-driven SMTP server designed for scalable inbound/outbound email filtering and security gateways. |
| **[Modoboa](https://github.com/modoboa/modoboa)** | [![GitHub_Stars](https://img.shields.io/github/stars/modoboa/modoboa?style=social&color=white)](https://github.com/modoboa/modoboa/stargazers) | 🖥️ Mail Hosting & Admin | Open-source mail hosting and management platform featuring webmail, Amavis/SpamAssassin integration, and DMARC reporting. |
| **[Sublime Platform](https://github.com/sublime-security/sublime-platform)** | [![GitHub_Stars](https://img.shields.io/github/stars/sublime-security/sublime-platform?style=social&color=white)](https://github.com/sublime-security/sublime-platform/stargazers) | 🛡️ Detection-as-Code (ICES) | Programmable email security platform using Message Query Language (MQL) rules to detect phishing, BEC, and payloadless attacks. |
| **[parsedmarc](https://github.com/domainaware/parsedmarc)** | [![GitHub_Stars](https://img.shields.io/github/stars/domainaware/parsedmarc?style=social&color=white)](https://github.com/domainaware/parsedmarc/stargazers) | 📊 DMARC Analytics | Python-based DMARC aggregate & forensic report parser with Elasticsearch/OpenSearch, Grafana, and Splunk dashboards. |
| **[Apache SpamAssassin](https://github.com/apache/spamassassin)** | [![GitHub_Stars](https://img.shields.io/github/stars/apache/spamassassin?style=social&color=white)](https://github.com/apache/spamassassin/stargazers) | 🧹 Classic Spam Filter | Mature, extensible open-source spam filter using Bayesian classification, DNSBLs, header analysis, and URI blocklists. |
| **[OpenDKIM](https://github.com/trusteddomainproject/OpenDKIM)** | [![GitHub_Stars](https://img.shields.io/github/stars/trusteddomainproject/OpenDKIM?style=social&color=white)](https://github.com/trusteddomainproject/OpenDKIM/stargazers) | 🔐 DKIM Signing & Verification | Open-source milter and library implementing DomainKeys Identified Mail (DKIM) signing and cryptographic verification. |
| **[OpenDMARC](https://github.com/trusteddomainproject/OpenDMARC)** | [![GitHub_Stars](https://img.shields.io/github/stars/trusteddomainproject/OpenDMARC?style=social&color=white)](https://github.com/trusteddomainproject/OpenDMARC/stargazers) | 🛡️ DMARC Policy Enforcement | Open-source milter for evaluating inbound DMARC policies (`p=none`, `p=quarantine`, `p=reject`) and generating aggregate reports. |

---

## 🤝 How to Contribute

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting a pull request to add a new Cloud Email Security platform, ICES engine, or open-source repository.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Cloud-Email-Security&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Cloud-Email-Security&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Cloud Email Security**! If you find this repository helpful, please consider:
- ⭐ **Starring** the repository to help others discover it
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your security and engineering teams
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

## ⚖️ Disclaimer

Pricing, valuations, and feature sets are compiled from publicly available sources and may change over time. Always verify current enterprise licensing directly with the vendor.
