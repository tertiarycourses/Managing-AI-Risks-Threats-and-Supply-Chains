<div align="center">

# Advanced Certificate in AI Security and Governance Management

## Module 2 · Managing AI Risks, Threats and Supply Chains

**PEI course offered by Tertiary Infotech Academy**

*Your team is about to launch an AI system. Would you sign off?*

[![Register](https://img.shields.io/badge/Register-Your%20Interest-c8102e?style=for-the-badge)](https://www.tertiaryinfotech.edu.sg/courses/advanced-certificate-in-ai-security-and-governance-management.html#register)
![Module](https://img.shields.io/badge/Module-2%20of%203-1f4e79?style=for-the-badge)
![Hours](https://img.shields.io/badge/Module-39%20hours-2e7d32?style=for-the-badge)
![Labs](https://img.shields.io/badge/Labs-12-d47b12?style=for-the-badge)
![Mode](https://img.shields.io/badge/Live%20online-Instructor--led-6a1b9a?style=for-the-badge)

**[📝 Course information and registration →](https://www.tertiaryinfotech.edu.sg/courses/advanced-certificate-in-ai-security-and-governance-management.html)**

</div>

---

## About the programme

This repository contains the public lab material for **Module 2** of the **[Advanced Certificate in AI Security and Governance Management](https://www.tertiaryinfotech.edu.sg/courses/advanced-certificate-in-ai-security-and-governance-management.html)** (TGS-2026065022). Each module of the programme has its own repository and its own labs.

The part-time programme runs for 117 learning hours over about 3.5 months. Learners practise making AI security decisions by identifying owners, assessing risks and deciding whether a system is ready to launch.

The programme has three modules. Each runs for about one month and includes 12 three-hour teaching sessions plus a three-hour module assessment, for 39 hours per module.

| Module | Sessions | Title | Focus |
|---|---|---|---|
| [1](https://github.com/tertiarycourses/AI-Governance-Policy-and-Program-Leadership) | 1–13 | [AI Governance, Policy and Program Leadership](https://github.com/tertiarycourses/AI-Governance-Policy-and-Program-Leadership) | Develop AI security policies, assign governance responsibilities, and plan incident response |
| **2 (this repo)** | 14–26 | **Managing AI Risks, Threats and Supply Chains** | Assess AI risks and vulnerabilities, choose how to address them, and evaluate suppliers |
| [3](https://github.com/tertiarycourses/AI-Security-Architecture-Controls-and-Monitoring) | 27–39 | [AI Security Architecture, Controls and Monitoring](https://github.com/tertiarycourses/AI-Security-Architecture-Controls-and-Monitoring) | Design security controls for AI systems and plan how to monitor them across the AI life cycle |

Classes run live online with an instructor, 3 evenings a week, 7pm to 10pm Singapore time (SGT, GMT+8). The full Advanced Certificate is awarded on passing all three module assessments with at least 75% attendance; modular certificates stack towards it.

## Module 2 overview

Module 2 prepares learners to assess and manage the risks, threats, vulnerabilities and supply chain issues that come with enterprise-wide AI adoption. It covers AI risk assessment, thresholds and treatment; AI threat and vulnerability management; and AI vendor and supply chain management.

### Sessions

| Module session | Programme session | Session |
|---|---|---|
| 1 | 14 | AI Risk Scope and Context |
| 2 | 15 | Risk Criteria and Tolerances |
| 3 | 16 | Threat Modelling for AI Workflows |
| 4 | 17 | Vulnerability Intake and Triage |
| 5 | 18 | Model and Dataset Provenance |
| 6 | 19 | Vendor Due Diligence |
| 7 | 20 | AI API and MCP Supplier Risk |
| 8 | 21 | Data Lifecycle and Concentration Risk |
| 9 | 22 | Control Evaluation and Evidence |
| 10 | 23 | Risk Treatment and Acceptance |
| 11 | 24 | Third-Party Incident and Exit |
| 12 | 25 | Risk Review and Launch Decision |
| 13 | 26 | Module Assessment |

Each teaching session has a 60-minute theory segment and a 90-minute lab simulator based on a fictional scenario.

## Module 2 labs

Module 2 has its own 12 labs, one per teaching session. In each lab, learners spend 15 minutes reading the case and naming the affected asset, 45 minutes on guided tasks, and 30 minutes checking their decision and recording evidence. All scenarios and data are fictional and synthetic.

| Lab | Session | What you practise | Scenario |
|---|---|---|---|
| 1 | AI Risk Scope and Context | Define the risk assessment boundary and distinguish direct assets from dependencies. | Harbourlight uses the same model for policy lookup, reply drafting and assessing enrolment exceptions. Each task has different decision consequences. |
| 2 | Risk Criteria and Tolerances | Apply transparent likelihood and impact criteria and communicate uncertainty. | One team rates a sensitive-data event high based on consequence; another rates it low because it has never observed the event in a four-week trial. |
| 3 | Threat Modelling for AI Workflows | Link assets and trust boundaries to defensive control priorities. | A documentation assistant consumes staff queries, a policy library and a third-party translator. The response is displayed to staff or exported as a draft. |
| 4 | Vulnerability Intake and Triage | Triage synthetic control findings and maintain an accountable remediation queue. | A mock queue includes stale access documentation, an enabled unused write permission and a missing logging field. The write permission is on the production role. |
| 5 | Model and Dataset Provenance | Review a version chain and decide whether a model release has enough provenance. | A model card lists ML-17, a staging ticket lists ML-17b and the dataset checksum field is blank. A prior release ML-16 has a complete evidence packet. |
| 6 | Vendor Due Diligence | Draft defensible supplier questions and distinguish declarations from evidence. | Provider A supplies a security report that excludes its model API. Provider B supplies API coverage but provides a vague data deletion response. |
| 7 | AI API and MCP Supplier Risk | Assess the impact of API and Model Context Protocol dependencies before granting access. | A proposed third-party connector advertises calendar reads and file writes. The approved user story requires schedule lookup only. Hosting logs are retained for an unspecified period. |
| 8 | Data Lifecycle and Concentration Risk | Assess dependent stores and prioritise resilience and deletion risks. | A support portal and its fallback assistant share one model provider. Primary logs expire in 14 days, but a backup retention period is unspecified. |
| 9 | Control Evaluation and Evidence | Design a measurable control review using synthetic observations and reproducible acceptance criteria. | A team claims every privileged write has approval. A synthetic review batch has 18 matching approvals, one unrelated approval and one missing timestamp. |
| 10 | Risk Treatment and Acceptance | Choose and defend treatments with accountable residual risk acceptance. | A branching decision compares retaining autonomous record updates, moving to human approval or removing record updates from the pilot altogether. |
| 11 | Third-Party Incident and Exit | Plan a provider outage or withdrawal response with verifiable exit evidence. | The current provider gives notice that the service closes in 30 days. It offers an export, and the replacement provider processes logs under different default settings. |
| 12 | Risk Review and Launch Decision | Consolidate a risk register and defend a bounded release decision. | A pilot has verified data minimisation and read-only operation. Supplier deletion evidence is outstanding and a programme lead wants to expand to record updates immediately. |

This module's lab simulators will be added to this repository under `simulators/`, one folder per lab, as each is released.

## Repository structure

```
Managing-AI-Risks-Threats-and-Supply-Chains/
├── README.md
└── simulators/     # (to be added) Module 2 lab simulators, one folder per lab
```

## Contact

- Course page: [Advanced Certificate in AI Security and Governance Management](https://www.tertiaryinfotech.edu.sg/courses/advanced-certificate-in-ai-security-and-governance-management.html)
- Email: enquiry@tertiaryinfotech.com

---

<div align="center">

**[📝 Register your interest in the Advanced Certificate in AI Security and Governance Management →](https://www.tertiaryinfotech.edu.sg/courses/advanced-certificate-in-ai-security-and-governance-management.html#register)**

© 2026 Tertiary Infotech Academy Pte Ltd · UEN 201200696W

</div>
