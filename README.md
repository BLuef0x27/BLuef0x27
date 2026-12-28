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

## Featured

- **[muskateer.app](https://muskateer.app)** — a shipped, privacy-first suite of 180+ **in-browser** tools (Rust→WASM + TypeScript) that run 100% client-side on a Cloudflare Worker: nothing you paste ever leaves your device. *Live demo; source private, walkthrough on request.*
- **[purple-swarm-lab](https://github.com/BLuef0x27/purple-swarm-lab)**: two AI agent swarms, red and blue, fighting in a fully local, air-gapped Docker arena. Ollama models, separate Qdrant vector stores (no cross-team leakage), Splunk telemetry, and MITRE ATT&CK coverage scoring. Built for $0. Ships a working blue-agent spike with anti-reward-hacking controls and a reproducible **defenses-on vs defenses-off report**: on the same round, blue-off misses the attack entirely while blue-on detects the fused campaign ~8s before the objective.

## Recent builds — agentic AI security, shipped and measured (Dec 2026)

A focused push to show agentic systems **built, measured, and governed end to end** — every repo CI-green, numbers reproducible from the code:

- **Evals + observability** on [aegis-assistant](https://github.com/BLuef0x27/aegis-assistant): a CI-gated security eval set where **authorization and prompt-injection are hard gates**, plus OpenTelemetry tracing in which each tool span carries the authz decision, so a trace reads as a security narrative.
- **Streaming interface** on the same repo: a Starlette **SSE API + a TypeScript/React client** that renders the model being *refused* in real time (authz enforced outside the LLM).
- **Red vs blue, with a report** in [purple-swarm-lab](https://github.com/BLuef0x27/purple-swarm-lab): the defenses-on vs defenses-off comparison above, CI-sync-checked so the numbers never drift from the code.
- **AI-SOC reference architecture** in [vantage-soc](https://github.com/BLuef0x27/vantage-soc): agentic LLM triage over a forensic Elastic (SOF-ELK) evidence lake, with two governed FastAPI brokers — scoped/redacted/audited evidence access and signed, two-person action approval — documented in **OpenAPI 3.1**.
- **Prompt-injection benchmark** in [prompt-injection-firewall](https://github.com/BLuef0x27/prompt-injection-firewall): a labelled corpus scored under both policies and mapped to **MITRE ATLAS** — 13/14 attacks detected, 0 benign blocked, and the one miss surfaced as an honest coverage finding.

## How an AI agent works: a patron and a librarian

Half of forward-deployed work is explaining these systems to the people who rely on them. Here's the whole concept as one scene — a patron asking a librarian for a book is, beat for beat, how an AI agent works. (Full version, with engineer↔customer translation tables, in **[ai-as-a-library](https://github.com/BLuef0x27/ai-as-a-library)**.)

> **Patron:** "I'm looking for a book… something about how memory works?"
>
> *The prompt — vague, like most real requests.*

> **Librarian:** "Human memory, or computer memory? For study, or casual reading?"
>
> *Orienting: it reasons about what you actually mean instead of guessing. Knowing how a librarian should behave is its **system prompt**.*

> **Librarian:** *"Last time you enjoyed the Oliver Sacks — want something in that vein?"*
>
> ***Memory:*** *it recalls your past visits so you don't start from zero.*

> **Librarian:** *(searches the catalog terminal, fills a request slip for the closed stacks, walks back with two books)*
>
> *The catalog is **RAG** (search by meaning, not title); the standard request slip that works for any back room is **MCP**; walking into the stacks to pull the real book is a **tool call**.*

> **Patron:** "Actually — I want the one with the London taxi-driver study."
> **Librarian:** *(back to the shelf)* "That's this one."
>
> *The **loop**: wrong first try → feedback → re-plan → retry. This back-and-forth is the whole difference between an agent and a vending machine.*

> **Patron:** "Can I take it home?"
> **Librarian:** "This copy, yes — on your card. The first edition in the glass case is reference-only; it stays."
>
> ***Action + authorization:*** *checking out needs your card (permission); the rare book is off-limits (a guardrail). The librarian proposes; your card authorizes.*

**The cast** (same as ai-as-a-library, told from the patron's side): the **librarian** is the **agent**; their reasoning is the **LLM**; the desk that holds only so many open books is the **context window**; the memory of your past visits is **memory**; the catalog terminal is **RAG**; the standard request slip is **MCP**; the stacks are **tools**; your **library card** and the reference-only shelf are **authorization and guardrails**.

A card catalog with no librarian is a **chatbot** — you do all the walking. The librarian who asks what you mean, searches, fetches, corrects course, and checks it out *within the rules* is an **agent**. That one difference is the whole job.

## Security tooling

Original tools I built, each with tests, CI, and docs:

- **[mcp-sentinel](https://github.com/BLuef0x27/mcp-sentinel)** (Python): security scanner and least-privilege policy generator for Model Context Protocol (MCP) servers — red-teams tools for prompt injection, tool poisoning, rug-pull schema drift, and excessive agency; every finding mapped to the OWASP LLM Top 10 and MITRE ATLAS, with a CI severity gate.
- **[aegis-assistant](https://github.com/BLuef0x27/aegis-assistant)** (Python): a RAG + MCP internal assistant built then red-teamed — authorization enforced outside the LLM, prompt-injection guardrails, signed per-user capability tokens at the MCP boundary, human-approval gates, and audit logging; the "model proposes, app authorizes" invariant is proven against a live model with committed transcripts and passing tests. Now also ships a **CI-gated security eval set** (authorization + prompt-injection as hard gates), **OpenTelemetry** tracing (each tool span carries the authz decision), and a **Starlette SSE API with a TypeScript/React streaming client**.
- **[secrets-scanner](https://github.com/BLuef0x27/secrets-scanner)** (Go): hardcoded secret detection across code and git history, provider patterns plus entropy heuristics, SARIF output wired for GitHub Code Scanning, ships as a GitHub Action.
- **[sbom-tool](https://github.com/BLuef0x27/sbom-tool)** (Go): CycloneDX 1.5 / SPDX 2.3 SBOM generation from Go, Python, and Node manifests with OSV.dev vulnerability matching.
- **[prompt-injection-firewall](https://github.com/BLuef0x27/prompt-injection-firewall)** (Python): OWASP LLM01:2025 mitigation layer: Unicode canonicalization, nonce fencing, 11 detection rules, and a secret egress guard with policy-driven actions. Ships a **reproducible benchmark mapped to MITRE ATLAS** (13/14 attacks detected, 0 benign blocked; misses surfaced as findings).
- **[vantage-soc](https://github.com/BLuef0x27/vantage-soc)** (Python/FastAPI): an AI-SOC reference architecture — a model-agnostic LLM analyst triages over a forensic Elastic (SOF-ELK) evidence lake through a governed, read-only query broker (scope enforced in code, secrets redacted, every call audited), and *proposes* response actions a deny-by-default action broker gates behind signed, two-person human approval. Both brokers documented in **OpenAPI 3.1**; evaluated against benign look-alikes to measure false positives.
- **[token-abuse-playground](https://github.com/BLuef0x27/token-abuse-playground)** (FastAPI): deliberately vulnerable JWT/OAuth/session lab, 15 challenges each with a working attack PoC and the secure-mode fix.
- **[cloud-compliance-dashboard](https://github.com/BLuef0x27/cloud-compliance-dashboard)** (Go): AWS compliance checks (CIS AWS, SOC2, HIPAA mappings) with drift detection, REST API, and a zero-build dashboard.
- **[api-security-scanner](https://github.com/BLuef0x27/api-security-scanner)** (Python): OpenAPI-driven REST API scanner with BOLA, broken auth, mass assignment, and exposure probes mapped to the OWASP API Top 10.

## Detection engineering

Four threat/CVE detection kits — each shipping detections in **Sentinel KQL, Splunk SPL, Sigma, and native Elastic EQL** (plus Suricata/ModSecurity where there's a network surface), with the Sigma rules **CI-converted to Splunk + EQL on every push** so they drop into any backend.

- **[artex-detection-kit](https://github.com/BLuef0x27/artex-detection-kit)**: detection + deception for catching ARTEX-style autonomous AI attack agents — KQL/SPL/Sigma/EQL, Suricata/ModSecurity, Terraform AWS canaries, context-bomb lures, a honeypot, and an **offline threat hunter** (`artex_hunt.py`) that runs the kit's indicators over your own logs. Includes a **first-hand AD module**: I ran ARTEX against my own [AD lab](https://github.com/BLuef0x27/ad-lab), then mined the run into detections — including the autonomous-agent fingerprint of the **`LD_PRELOAD` clock-skew shim ARTEX auto-built** to defeat Kerberos time checks.
- **[IIS2Bleed-Nemesiis-detection-kit](https://github.com/BLuef0x27/IIS2Bleed-Nemesiis-detection-kit)**: detection, hunting, and triage for the December-2026 IIS/ASP.NET CVEs (NemesIIS CVE-2026-142748, IIS2Bleed CVE-2026-145705, plus CVE-2026-105519) — a unit-tested Python IIS-log scanner covering NemesIIS *and* the IIS2Bleed `404→206` over-read chain, PowerShell DFIR tooling, native EQL `sequence` rules, and every IOC cited to a primary advisory.
- **[teamviewer-RCE](https://github.com/BLuef0x27/teamviewer-RCE)**: blue-team triage + hunting for the critical TeamViewer client RCE (CVE-2026-125690) — version-exposure triage, behavioral hunts in all four query formats, and compensating controls; cited to primary sources, no fabricated IOCs.
- **[vulnerator-detection-kit](https://github.com/BLuef0x27/vulnerator-detection-kit)**: detection + deception for vulnerator-ai and other autonomous OODA LLM pentest agents — Sigma/Suricata/ModSecurity, Sentinel + Splunk dashboards, AWS canaries, a prompt-injection honeypot, and the OODA multi-tool burst as a native EQL `sequence`.

## Azure projects

- **[azure-beginner-projects](https://github.com/BLuef0x27/azure-beginner-projects)**: five hands-on Azure builds (Static Web Apps + Cosmos DB, AI Vision, AI Speech, App Service + Azure SQL, and Entra ID), each with a security section.

## Field work

- **[ai-pentest-juiceshop](https://github.com/BLuef0x27/ai-pentest-juiceshop)**: autonomous AI pentest of OWASP Juice Shop using a self-hosted multi-agent LLM pentester (ARTEX). 18 confirmed findings across three supervised engagements, with full PoC evidence, plus human-in-the-loop operating lessons: where agent output needs validation, where model tier decides the outcome, and where enforced scope guardrails do the real work.
- **[ad-lab](https://github.com/BLuef0x27/ad-lab)**: a deliberately-vulnerable Active Directory lab as code — DC + member server (MSSQL) + Windows workstation + domain-joined Linux, seeded with the classic attack paths (kerberoasting, AS-REP, DCSync, unconstrained delegation, GenericAll). I built it to test autonomous agents against AD, then mined a live ARTEX run of it into first-hand detections (see **artex-detection-kit** above).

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
- Speaker, HackSpaceCon 2023 — Privacy at Risk: The Dangers of PII/PHI in Rental/Lease Cars Left Behind
- Speaker, BSides Puerto Rico 2019: Automotive Diving for PII with Bluetooth
- 📣 Talk abstracts & details: [BLuef0x27/talks](https://github.com/BLuef0x27/talks)
- DEF CON community volunteer; BSides Tampa and HackMiami volunteer
- InfraGard member, CISA/DHS I&A member

## Currently

- BAS Cybersecurity Management, Pasco-Hernando State College (expected 2028)
- Pursuing CRTO (Zero Point Security)
- Open to Forward Deployed Engineer roles: remote (Tampa, FL)

## Off the clock

Astronomy, Legos, and an ever-growing collection of forked security tools.

## Connect

- [LinkedIn](https://linkedin.com/in/b3773r-f0r-7h3-fu7ur3)
