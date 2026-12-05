# GRC104 Case Study: The GlobalSync Inc. Compliance Crisis

> A Chief Compliance Officer's risk assessment, compliance audit plan, legal analysis, corrective action plan and Board briefing.

| | |
|---|---|
| **Student** | [Your Full Name] |
| **Student ID / Cohort** | [Student ID] / [Cohort] |
| **Course** | GRC104: Compliance Frameworks and Legal Requirements |
| **Assessment** | Case study assignment, marked out of 100 (scenario target: 70) |
| **Submitted** | 5 December 2026 |
| **Version** | v1.0 |

---

## 1. Overview

In this scenario I am the newly appointed Chief Compliance Officer (CCO) of **GlobalSync Inc.**, a fast-growing, California-headquartered technology company with significant operations in the EU and Brazil. A whistleblower has raised four allegations, and a major merger with a European company is six months away.

| ID | Allegation | Primary framework |
|---|---|---|
| **A** | EU customer data sent to the US data centre without a valid legal mechanism | GDPR Chapter V |
| **B** | "Incentives" offered to win Brazilian government contracts | FCPA; Brazil Clean Company Act |
| **C** | No central process for data deletion requests; many ignored or lost | GDPR Art. 17; CCPA/CPRA |
| **D** | Financial reporting controls cannot be proven effective | Sarbanes-Oxley §§302, 404 |

## 2. Deliverable

**The submission is the PDF:**

### [`submission/GlobalSync_Compliance_Assignment.pdf`](submission/GlobalSync_Compliance_Assignment.pdf) (13 pages, A4)

The editable Word original is kept in [`source/`](source/GlobalSync_Compliance_Assignment.docx) so the work can be reproduced. Both files contain identical content.

## 3. Where to find each task

The document uses the task numbers from the assessment brief as its headings.

| Part | Task | Marks | Page |
|---|---|:---:|:---:|
| **1. Initial Discovery & Risk Triage** | 1.1 The Whistleblower Email | 10 | 1 |
| | 1.2 Risk Assessment Matrix (5×5) | 15 | 3 |
| **2. The Compliance Audit Deep Dive** | 2.1 Scoping the Audit | 10 | 4 |
| | 2.2 Evidence Gathering Plan (Allegation A) | 15 | 6 |
| | 2.3 Drafting the Audit Finding (Allegation C) | 10 | 7 |
| **3. The Legal & Regulatory Maze** | 3.1 The Regulator Knocks | 10 | 8 |
| | 3.2 The Lawsuit | 10 | 9 |
| | 3.3 The Settlement Dilemma | 5 | 10 |
| **4. Strategic Roadmap & Board Presentation** | 4.1 The Remediation Plan (CAP) | 10 | 11 |
| | 4.2 The "Tone at the Top" | 5 | 12 |
| **Bonus** | The Future-Proofing Question | +5 | 13 |
| | References | | 13 |

## 4. Summary of the analysis

- **Risk ranking (likelihood × impact):** B Bribery **20, Critical** > A EU–US transfers **16, High** > C Deletion requests **15, High** > D Financial controls **12, High**. Every allegation exceeds a risk appetite of 10, so none can be accepted.
- **Audit plan:** four objectives, a scope table by business unit and data flow, key audit questions, and a three-document, three-interview, one-control-test evidence plan for Allegation A.
- **Audit finding (C):** structured as Condition, Criteria, Cause, Effect and Risk Rating. Rated **High**, with the trigger that would escalate it to Critical.
- **Legal analysis:** SCCs backed by a transfer impact assessment recommended as the most robust post-*Schrems II* mechanism; maximum GDPR fine of €20M or 4% of worldwide turnover, whichever is higher; CCPA right to delete and the difference between CCPA and GDPR private rights of action; the benefits and obligations of a Deferred Prosecution Agreement.
- **Corrective Action Plan:** seven phased actions (corrective, preventive and detective), each with an owner, target date and metric, finishing with an independent re-test before the merger.
- **Bonus:** Continuous Auditing and monitoring through automated compliance tools.

## 5. Assumptions

1. GlobalSync is treated as SEC-registered (or about to list), because SOX applies only to such companies. The brief does not state this.
2. The date of writing is 5 December 2026; the merger is about six months away (early June 2027), so all plan dates fall before it.
3. The brief gives no turnover figures, sample sizes or names. None were invented; where a number matters, the document says what the audit must establish.
4. The risk-matrix bands used are Low 1–4, Medium 5–9, High 10–16, Critical 17–25.

## 6. Sources and verification

Legal and regulatory sources, the course materials used, and a log of the time-sensitive facts that were checked are listed in [`docs/SOURCES.md`](docs/SOURCES.md).

> **Note:** This is educational coursework written for a fictional scenario. It is not legal advice.

## 7. Responsible AI use

I used an AI-enabled tool while preparing this submission. The tool, how it was used, and my own contribution are set out in [`docs/AI_USE_DECLARATION.md`](docs/AI_USE_DECLARATION.md).

## 8. Repository structure

```text
.
├── README.md
├── .gitignore
├── .gitattributes
├── submission/
│   └── GlobalSync_Compliance_Assignment.pdf    # the submitted document
├── source/
│   └── GlobalSync_Compliance_Assignment.docx   # editable original
└── docs/
    ├── SOURCES.md                              # sources and verification log
    └── AI_USE_DECLARATION.md                   # responsible AI-use statement
```

## 9. Academic integrity and rights

This repository contains my own coursework for GRC104. Course slides, class recordings and transcripts are **not** included, because they belong to the course provider and contain other students' information. All rights reserved; please do not reuse this work without permission.
