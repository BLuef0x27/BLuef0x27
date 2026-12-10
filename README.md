# 👋 Chris H.

**Jr Forward Deployed Engineer/AppSec Engineer** | USA | U.S. Army Veteran

[![Focus](https://img.shields.io/badge/focus-Application_Security-blue)](https://owasp.org)
[![Offense](https://img.shields.io/badge/offense-pentesting-red)](https://owasp.org/www-project-web-security-testing-guide/)
[![FedRAMP](https://img.shields.io/badge/compliance-FedRAMP-green)](https://www.fedramp.gov)
[![HIPAA](https://img.shields.io/badge/compliance-HIPAA-green)](https://www.hhs.gov/hipaa/index.html)
[![Python](https://img.shields.io/badge/code-Python-yellow)](https://www.python.org)

7 years in cybersecurity, currently building and breaking AI agent systems. I spend most of my time on web/API penetration testing, secure SDLC automation, and making agentic AI deployments less terrifying.

<p align="center">
  <img src="assets/fighting-fire.gif" width="400" alt="Fighting fire with fire's a treacherous business.">
</p>

## What I work on

- Web application and API penetration testing (Burp Suite Pro, OWASP ZAP, Fortify WebInspect)
- SAST / DAST / SCA pipelines (Checkmarx, Veracode, Snyk) and CI/CD security automation
- FedRAMP and HIPAA environments: NIST SP 800-53 controls, POA&M management
- Cloud and container security: AWS, Azure DevOps, Wiz, Prisma Cloud (CSPM, container scanning)
- Python tooling for vulnerability triage and reporting automation

## Featured project

- **[purple-swarm-lab](https://github.com/BLuef0x27/purple-swarm-lab)**: two AI agent swarms, red and blue, fighting in a fully local, air-gapped Docker arena. Ollama models, separate Qdrant vector stores (no cross-team leakage), Splunk telemetry, and MITRE ATT&CK coverage scoring. Built for $0.

## Security tooling

Original tools I built, each with tests, CI, and docs:

- **[mcp-sentinel](https://github.com/BLuef0x27/mcp-sentinel)** (Python): security scanner and least-privilege policy generator for Model Context Protocol (MCP) servers — red-teams tools for prompt injection, tool poisoning, rug-pull schema drift, and excessive agency; every finding mapped to the OWASP LLM Top 10 and MITRE ATLAS, with a CI severity gate.
- **[aegis-assistant](https://github.com/BLuef0x27/aegis-assistant)** (Python): a RAG + MCP internal assistant built then red-teamed — authorization enforced outside the LLM, prompt-injection guardrails, signed per-user capability tokens at the MCP boundary, human-approval gates, and audit logging; the "model proposes, app authorizes" invariant is proven against a live model with committed transcripts and passing tests.
- **[IIS2Bleed-Nemesiis-detection-kit](https://github.com/BLuef0x27/IIS2Bleed-Nemesiis-detection-kit)** (blue-team): detection, hunting, and triage for three actively-exploited December-2026 IIS/ASP.NET CVEs (NemesIIS CVE-2026-142748, IIS2Bleed CVE-2026-145705, CVE-2026-105519) — Suricata/ModSecurity rules, Sigma + Sentinel KQL/Splunk analytics, a unit-tested Python IIS-log scanner, and PowerShell DFIR tooling, all GitHub Actions CI-gated; every IOC cited to a primary advisory, shipped within days of disclosure.
- **[secrets-scanner](https://github.com/BLuef0x27/secrets-scanner)** (Go): hardcoded secret detection across code and git history, provider patterns plus entropy heuristics, SARIF output wired for GitHub Code Scanning, ships as a GitHub Action.
- **[sbom-tool](https://github.com/BLuef0x27/sbom-tool)** (Go): CycloneDX 1.5 / SPDX 2.3 SBOM generation from Go, Python, and Node manifests with OSV.dev vulnerability matching.
- **[prompt-injection-firewall](https://github.com/BLuef0x27/prompt-injection-firewall)** (Python): OWASP LLM01:2025 mitigation layer: Unicode canonicalization, nonce fencing, 11 detection rules, and a secret egress guard with policy-driven actions.
- **[token-abuse-playground](https://github.com/BLuef0x27/token-abuse-playground)** (FastAPI): deliberately vulnerable JWT/OAuth/session lab, 15 challenges each with a working attack PoC and the secure-mode fix.
- **[cloud-compliance-dashboard](https://github.com/BLuef0x27/cloud-compliance-dashboard)** (Go): AWS compliance checks (CIS AWS, SOC2, HIPAA mappings) with drift detection, REST API, and a zero-build dashboard.
- **[api-security-scanner](https://github.com/BLuef0x27/api-security-scanner)** (Python): OpenAPI-driven REST API scanner with BOLA, broken auth, mass assignment, and exposure probes mapped to the OWASP API Top 10.

## Azure projects

- **[azure-beginner-projects](https://github.com/BLuef0x27/azure-beginner-projects)**: five hands-on Azure builds (Static Web Apps + Cosmos DB, AI Vision, AI Speech, App Service + Azure SQL, and Entra ID), each with a security section.

## Field work

- **[ai-pentest-juiceshop](https://github.com/BLuef0x27/ai-pentest-juiceshop)**: autonomous AI pentest of OWASP Juice Shop using a self-hosted multi-agent LLM pentester (ARTEX). 18 confirmed findings across three supervised engagements, with full PoC evidence, plus human-in-the-loop operating lessons: where agent output needs validation, where model tier decides the outcome, and where enforced scope guardrails do the real work.
- **[artex-detection-kit](https://github.com/BLuef0x27/artex-detection-kit)**: the defensive counterpart. Detections and deception for catching ARTEX-style autonomous AI attack agents across three layers: Sentinel KQL, Splunk SPL and Sigma for SIEM/EDR; Suricata and ModSecurity rules for alg:none JWT and OAuth redirect_uri probes; and Terraform AWS canaries plus context-bomb lures that trap agents harvesting `.env` files and AI coding-session histories. CI validates the Sigma rules, YAML, JSONL and Terraform.

## Certifications

- ACPT (Altered Security Certified Penetration Tester)
- CCSK v5 (Cloud Security Alliance)
- CAP and CNSP (The SecOps Group)
- Python Programming (Google)
- AI Fundamentals with Capstone (IBM)
- GenAI Adversarial Arsenal Training (Mozilla Workshop)
- COMSEC/Crypto and FACT (U.S. Dept of State)

## Community

- Senior Staff, Pros vs Joes CTF (BSides Las Vegas, NYC, Delaware)
- Speaker, HackSpaceCon: vehicle Bluetooth data privacy
- DEF CON community volunteer, BSides Tampa volunteer
- InfraGard member, CISA/DHS I&A briefing participant

## Currently

- BAS Cybersecurity Management, Pasco-Hernando State College (expected 2028)
- Pursuing CRTO (Zero Point Security)
- Open to Forward Deployed Engineer roles: remote (Tampa, FL)

## Off the clock

Astronomy, Legos, and an ever-growing collection of forked security tools.

## Connect

- [LinkedIn](https://linkedin.com/in/b3773r-f0r-7h3-fu7ur3)
