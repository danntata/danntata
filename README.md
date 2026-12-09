### Hi, I'm Yesufu Danjuma Muritala 👋

**Cyber Security Architect & Chief Information Security Officer** · CISM · AWS Certified Security – Specialty · ISO/IEC 27001:2022 Lead Implementer · CompTIA CySA+

8+ years designing, engineering and governing security in regulated financial services: cloud security and Zero Trust, DevSecOps, SOC/SOAR, and ISO 27001 / PCI DSS governance.

The projects below are lab rebuilds of the controls I work with day to day. Each one ships with **evidence you can verify**: CI runs, tests, scanner reports and sample outputs.

🌐 **Portfolio:** https://danntata.github.io · 💼 **LinkedIn:** https://www.linkedin.com/in/danndantata

| Project | What it shows | Proof |
|---|---|---|
| [**SecureCloud-LandingZone**](https://github.com/danntata/secure-cloud-landing-zone) | AWS multi-account landing zone in Terraform: SCP guardrails, org CloudTrail to an immutable log archive, Config aggregator, least-privilege IAM, budgets | [![iac-validate](https://github.com/danntata/secure-cloud-landing-zone/actions/workflows/iac-validate.yml/badge.svg)](https://github.com/danntata/secure-cloud-landing-zone/actions/workflows/iac-validate.yml) 24 Terraform tests · 204 Checkov passed |
| [**DevSecOps-Gatekeeper**](https://github.com/danntata/devsecops-gatekeeper) | Shift-left pipeline: Semgrep, Bandit, Gitleaks, pip-audit, Trivy, OWASP ZAP behind one security gate | [![ci](https://github.com/danntata/devsecops-gatekeeper/actions/workflows/ci-pipeline.yml/badge.svg)](https://github.com/danntata/devsecops-gatekeeper/actions/workflows/ci-pipeline.yml) red 6/6 → green 6/6 |
| [**OpenSOC-Architecture**](https://github.com/danntata/opensoc-architecture) | Suricata + Zeek → Wazuh custom rules → MISP → SOAR → DFIR-IRIS, Velociraptor hunts, Grafana | [![detections](https://github.com/danntata/opensoc-architecture/actions/workflows/detection-pipeline.yml/badge.svg)](https://github.com/danntata/opensoc-architecture/actions/workflows/detection-pipeline.yml) 10/10 detections in CI |
| [**ISO-27001-Risk-Engine**](https://github.com/danntata/iso27001-risk-engine) | ISO 27005 risk scoring, Annex A control suggestions, auto-generated Statement of Applicability | [![ci](https://github.com/danntata/iso27001-risk-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/danntata/iso27001-risk-engine/actions/workflows/ci.yml) 44 tests · 99% coverage · [live demo](https://iso27001-risk-engine.streamlit.app) |

**More projects**

- [**Job-Copilot**](https://github.com/danntata/job-copilot): self-hosted agentic AI platform (Claude Code + custom MCP servers) that finds, scores and tailors job applications, with fact-locking guardrails and human approval
- [**DoH-Security-Analysis-Tool**](https://github.com/danntata/DoH-Security-Analysis-Tool): real-time DNS-over-HTTPS detection and DNS attack analysis (FastAPI, React, WebSockets)
- [**Active-Directory-Manager**](https://github.com/danntata/Active-Directory-Manager): Windows Server 2022 AD console over WinRM/PowerShell with backup and restore scheduling
- [**Cyber-Portfolio**](https://github.com/danntata/Cyber-Portfolio): talks and whitepapers, including *Engineering Enterprise Resilience* and the Cyber Fusion Centre blueprint

**Toolbox:** AWS · Terraform · OPA · GitHub Actions · Semgrep · Trivy · OWASP ZAP · Wazuh · Suricata · Zeek · MISP · Velociraptor · Python · ISO 27001/27005 · CIS Benchmarks · MITRE ATT&CK
