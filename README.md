# 🔍 Peer Audit: Market Research Agent — EU AI Act Compliance Review

> An independent compliance evaluation of a teammate's autonomous AI pipeline against the **EU AI Act** regulatory framework, completed as part of the Ironhack Week 6 Lab.

---

## 📋 Project Metadata

| Field | Detail |
|---|---|
| **Auditor** | Yeon-jeong Dullin |
| **Audited Teammate** | Ankita Sinha |
| **Audited System** | Market Research Agent (Proof of Concept) |
| **Review Date** | May 26, 2026 |
| **Compliance Framework** | EU AI Act — Articles 5, 11, 14, 43, 50; Annex III §5(b) |

---

## 📂 Repository Contents

| File | Description |
|---|---|
| `README.md` | Project overview, audit scope, and joint closing note |
| `Ankita's project 3_audit market research agent.pdf` | Full structured peer audit report — includes the Phase 2 risk classification matrix, Phase 3 clarifying questions log, role mapping, and actionable remediation findings |

---

## 🎯 Audit Scope & Methodology

This audit evaluated Ankita's **Market Research Agent** — an autonomous AI system designed to conduct competitive and consumer research — against key articles of the EU AI Act (in force as of May 2026).

### Regulatory Articles Examined

| Article / Annex | Topic |
|---|---|
| **Article 5** | Prohibited AI practices (unacceptable risk) |
| **Article 11** | Technical documentation obligations |
| **Article 14** | Human oversight requirements |
| **Article 43** | Conformity assessment procedures |
| **Article 50** | Transparency & disclosure obligations |
| **Annex III §5(b)** | High-risk AI system classification — employment & worker management |

### Audit Phases

1. **Phase 1 — System Familiarisation:** Reviewed the agent's architecture, data flows, and stated use case.
2. **Phase 2 — Risk Classification:** Applied the EU AI Act risk-tier matrix to determine the system's regulatory category.
3. **Phase 3 — Clarifying Questions:** Raised targeted questions with the builder to surface undocumented assumptions and design decisions.
4. **Phase 4 — Remediation Logging:** Documented compliance gaps with prioritised, actionable remediation steps.
5. **Phase 5 — Debrief:** Joint reflection session between auditor and builder to align on findings.

---

## 🔑 Key Compliance Areas

The audit focused on three primary risk vectors common to autonomous market research pipelines:

- **Transparency & Disclosure** — Whether end-users and data subjects are informed they are interacting with or being processed by an AI system (Article 50).
- **Human Oversight** — Whether meaningful human review checkpoints exist before the agent acts on outputs (Article 14).
- **Data Sovereignty** — Whether the system's data collection and processing practices respect GDPR-adjacent obligations embedded in the EU AI Act, particularly for third-country data flows.

> Full findings, evidence, and remediation actions are documented in the PDF audit report.

---

## 🤝 Phase 5: Debrief — Joint Closing Note

*Co-authored by the Auditor (Yeon-jeong Dullin) and the Builder (Ankita Sinha) following our peer review session on May 26, 2026:*

---

> *"This debrief highlights that self-auditing often falls prey to **'builder bias'** — where implicit operational context or planned features cloud the reality of the code's current state. An external auditor lacks these assumptions, evaluating only what is documented and deployed. This instantly exposes critical compliance vulnerabilities, such as missing transparency markers and systemic data sovereignty blind spots, that the builder had overlooked.*
>
> *The process also reinforced that compliance is not a post-launch checklist; it must be considered at the architecture stage. Small design decisions — like whether an agent logs its reasoning or surfaces its AI-generated nature to end users — have outsized regulatory consequences under the EU AI Act."*

---

## 📌 Lab Context

This repository is a submission for the **Ironhack Week 6 Lab: Peer Audit**. The lab is scoped exclusively to compliance evaluation; no modifications were made to the audited system's codebase. All findings are advisory and intended to support the builder's future development work.
