# Clause-by-Clause Mapping

**Draft Regulations for Use of Artificial Intelligence in Courts, 2026** → wolfgang_rush legal-AI stack

Legend:
- ✅ = Existing tooling aligns
- ⚠️ = Partially aligned, needs work
- ❌ = Gap, needs new build
- 🔶 = Opportunity (procurement/partnership surface)

---

## Chapter I — Preliminary (§§1–3)

### §1 — Short title, extent, commencement
- **Draft says:** "Regulations for Use of Artificial Intelligence in Courts, 2026." SC on date CJI notifies; HCs on date Chief Justice of HC notifies; courts/tribunals within HC jurisdiction follow.
- **Alignment:** N/A (title/commencement provision)
- **Note:** The phased notification mechanism means HCs have autonomy on adoption timing. individual High Courts → separate notification by their respective Chief Justices.

### §2 — Application
- **Draft says:** Applies to judicial, adjudicatory, AND administrative functions — case filing, cause-list generation, scheduling, defect scrutiny, fee computation, certified copies, record management.
- **Alignment:** ✅ wolfgang_rush plugins cover case filing (drafting agents), scheduling (court-diary integration), defect scrutiny (validation rules in plugin output), and certified-copy workflows. The administrative surface is already addressed.
- **Note:** The Registry-facing administrative use-cases (fee computation, cause-list generation) are partially in the plugin surface but not packaged as standalone Registry tools. This is a productisation opportunity.

### §3 — Definitions

| Definition | Draft text (paraphrased) | wolfgang_rush alignment |
|------------|--------------------------|------------------------|
| §3(i) AI System / AI Tool | Software/platform/process employing AI for any Court process | ✅ 14-plugin family + drafting-agents-core |
| §3(j) Algorithmic Decision-Making (ADM) | Algorithm-driven decisions in judicial/administrative context | ⚠️ Plugins do not make decisions; they propose, human disposes. ADM scope needs explicit design boundary. |
| §3(k) Anonymisation | Irreversibly altering personal info so data principal cannot be identified | ✅ **Pseudonymisation Gateway** — DPDP §8(5) primitive, Correline Round-4 inventoried |
| §3(n) Black Box | Deep learning systems with non-transparent reasoning | ✅ Plugins use transparent reasoning chains, not black-box models |
| §3(q) Court process | Filing, scheduling, hearing management, evidence handling, legal research, **drafting**, translation, transcription, record management | ✅ 14 plugins × 39+ pleading types cover drafting; legal-research agent covers research |
| §3(r) Cyber security | IT Act 2000 §2(nb) definition | ⚠️ IT Act compliance is assumed, not explicitly certified |
| §3(s) Data | DPDP Act 2023 §2(h) definition | ✅ DPDP-Law-to-Code shipped May 2025 |
| §3(t) Data minimisation | Limiting data to what is necessary for the purpose | ✅ Pseudonymisation Gateway enforces this at the design layer |
| §3(u) Designated Officer | Judicial/court officer supervising AI Tool use | ✅ Procurement gate — the advocate is the Designated Officer in the wolfgang_rush model |
| §3(v) Ethical Impact Assessment | Pre-and-post deployment evaluation of AI systems | ❌ No existing tool. This is a new compliance product opportunity. |
| §3(w) Explainability | Comprehensible account understandable without specialist knowledge | ✅ Plugin output discipline — every generated pleading includes a reasoning trail |
| §3(y) GenAI | **Mandatory disclosure: "no GenAI-generated content shall be filed or produced before any Court, without mandatory disclosure of its origin and verification through a designated centralised mechanism"** | ⚠️ Disclosure headers exist in plugin output. Centralised verification mechanism does not exist — this is the AI Content Verification Authority (§39). |
| §3(z) Hallucination | Fabricated/misstated/erroneous legal facts, evidence, case precedents, statutory provisions, rules | ✅ Hard Rule 1 (verify-upstream-before-claim) — every assertion traceable to source |
| §3(zb) HITL | Mandatory human review; final authority rests with human | ✅ Operating principle — AI proposes, advocate reviews and signs |
| §3(zd) LLM / §3(ze) ML | Large Language Model / Machine Learning definitions | ✅ DPDP-Law-to-Code + plugin stack |

---

## Chapter II — General Principles (§§4–17)

| § | Principle | Draft requirement | wolfgang_rush alignment |
|---|-----------|-------------------|------------------------|
| §4 | Human Primacy | AI shall assist, not replace, human judgment in judicial functions | ✅ HITL is the core design principle |
| §5 | Rule of Law | AI use shall conform to constitutional values and existing legal framework | ⚠️ Implicit in plugin design but not documented as a compliance claim |
| §6 | Fairness | AI shall not discriminate; shall ensure equal access | ⚠️ Plugin output is jurisdiction-aware but fairness audit is not automated |
| §7 | Transparency | AI system design, capabilities, limitations shall be disclosed | ✅ Plugin READMEs and architecture docs disclose system design |
| §8 | Explainability | Decisions/recommendations shall be accompanied by explanations understandable without specialist AI knowledge | ✅ Every plugin output includes reasoning trail in plain legal English |
| §9 | Accountability | Clear assignment of responsibility for AI-assisted outcomes | ✅ The advocate signing the pleading is accountable; the AI is a tool |
| §10 | Auditability | AI systems shall maintain logs and be open to audit | ⚠️ Plugin output is auditable (git-tracked drafts). System-level audit trail not yet built. |
| §11 | Data Protection & Privacy | Compliance with DPDP Act 2023 | ✅ Pseudonymisation Gateway + DPDP-Law-to-Code |
| §12 | Purpose Limitation | AI shall be used only for the specific purpose for which it is deployed | ✅ Each plugin is scoped to a single case-type/forum |
| §13 | Proportionality | AI use shall be proportionate to the need | ⚠️ Not explicitly assessed per-deployment |
| §14 | Inclusivity | AI shall not exclude persons with disabilities, linguistic minorities, or digitally disadvantaged persons | ⚠️ Plugin output is English-only. Multilingual surface is a gap. |
| §15 | Data Integrity | Data used by AI shall be accurate, complete, and reliable | ⚠️ Depends on user-provided case facts. Verification is advocate-side. |
| §16 | Cyber Security | AI systems shall comply with cyber security standards | ⚠️ IT Act assumed compliance. No external security audit. |
| §17 | Presumption in favour of responsible AI adoption | Regulation shall not be construed to stifle innovation; responsible adoption shall be presumed | ✅ The entire wolfgang_rush stack embodies this — built before regulation, designed for compliance |

---

## Chapter III — Permissible and Prohibited Uses (§§18–21)

### §18 — Permissible uses (Appropriate Authority to identify)
- **Draft says:** The Appropriate Authority (Apex Body / AI Committee) shall identify and notify permissible AI use-cases.
- **Alignment:** 🔶 wolfgang_rush's existing use-cases (drafting, anonymisation, legal research) are strong candidates for the initial permissible-use schedule.

### §19 — Prohibited uses
- **Draft says:** AI shall not be used for autonomous adjudication; no AI system shall replace human judicial discretion.
- **Alignment:** ✅ wolfgang_rush plugins are explicitly assistive, not adjudicative. This prohibition actually favours the wolfgang_rush positioning — the tools that comply survive; the tools that replace get banned.

### §20–21 — Remedial measures and review
- **Alignment:** ⚠️ No automated remedial-measure workflow. This is advocate-side.

---

## Chapter IV — Policy Making & Institutional Mechanism (§§22–34)

### §22 — Apex Body
- **Draft says:** Headed by CJI or nominee. Supreme authority for AI governance in courts.
- **Alignment:** N/A (institutional design)

### §23–28 — Committees (Judicial, Technical, Infrastructure, Data Management, Cyber Security, Research)
- **Draft says:** Specialised committees for different dimensions of AI governance.
- **Alignment:** 🔶 The Technical Committee (§24) and the Centre of Research (§28) are direct surfaces for wolfgang_rush to contribute — reference implementations, technical standards input, and capacity-building partnerships.

### §29 — AI Committees at each Court
- **Draft says:** Each Court shall constitute its own AI Committee for local oversight.
- **Alignment:** 🔶 Each HC's local AI Committee is a direct surface for wolfgang_rush adoption — bench-config exemplars already exist for multiple Indian HCs.

### §30–34 — AI Secretariat, functions, composition
- **Alignment:** N/A (institutional)

---

## Chapter V — Oversight, Audits, Incident Management (§§35–45)

### §35 — AI Register
- **Draft says:** Every AI Tool deployed in any Court shall be entered in a public AI Register with details of its capabilities, limitations, training data, and compliance status.
- **Alignment:** ❌ No existing AI Register entry. Would need to prepare a registration submission for each plugin. This is a pre-deployment requirement.

### §36 — Audits
- **Draft says:** AI systems shall be subject to periodic audits by empanelled auditors.
- **Alignment:** ⚠️ Plugin outputs are auditable (version-controlled drafts). Formal audit-trail output per §10 not yet built. Audit-readiness is a product feature.

### §37 — AI Incident Database
- **Draft says:** All AI incidents (errors, failures, unintended outcomes) shall be reported to a central database.
- **Alignment:** ❌ No incident-reporting integration. This is an operational requirement, not a code gap.

### §38 — Fall-back protocol
- **Draft says:** Every AI deployment shall have a documented fall-back to manual process if the AI fails.
- **Alignment:** ✅ The plugins are assistive — fall-back is "the advocate drafts manually," which is the baseline.

### §39 — AI Content Verification Authority
- **Draft says:** A centralised mechanism for verifying GenAI-generated content before filing.
- **Alignment:** ❌ This is the single biggest infrastructure gap. The regulations contemplate a central verification authority that does not exist yet. wolfgang_rush could propose the reference architecture.

### §40 — Annual Transparency Report
- **Alignment:** N/A (reporting obligation on Courts, not tool providers)

### §41–45 — Additional oversight provisions
- **Alignment:** N/A (institutional)

---

## Chapter VI — Procurement & Private Sector Engagement (§46)

### §46 — Engagement of Private Entities
- **Draft says:** No private entity may provide any AI service in a Court process without the prior written approval of the Appropriate Authority (46(1)), following evaluation (46(2)) and Chief-Justice-determined procurement (46(3)). **Every vendor contract must include mandatory clauses (46(4))** on: (a) ownership of / access to Court data and AI outputs; (b) no use of Sensitive Judicial Data beyond the engagement; (g) source & model transparency incl. **architecture and training-data documentation**; (h) explainability documentation for High-Risk AI Tools; (i) indemnity protecting the Court; **(j) on-premise or sovereign-cloud deployment for systems processing Sensitive Judicial Data**; **(k) prohibition on retraining/fine-tuning on Court data without AI-Committee approval**; (l) liability allocation. An expedited ≤30-day approval lane exists for admin-only, no-personal-data, non-adjudicatory tools (46(7)). **Critically, 46(9): tools built primarily using judicial data or public resources → the Court retains ownership or a perpetual royalty-free licence; the vendor gets no exclusive IP.**
- **Alignment:** ✅✅ **/ ⚠️ — this is wolfgang_rush's single most material clause.**
  - ✅✅ **46(4)(j) on-premise/sovereign-cloud** and ✅ **46(4)(k) no-retraining-on-Court-data** are our local-first architecture stated in regulatory form — cloud-only competitors are structurally disadvantaged.
  - ⚠️ **46(4)(g)/(h)** — if court-engaged, we must ship full architecture + training-data documentation and explainability docs (our deterministic layer is easy to document; LLM-brain provenance is the harder lift).
  - ⚠️ **46(9) is an IP trap** — any tool built *primarily* on court data can be claimed by the Court. Keep proprietary IP out of court-data derivatives; use frozen models + RAG, never core-model fine-tuning on court data.
- **Note:** §46 is both the statutory door for procurement *and* the strictest constraint surface. It rewards our design and penalises cloud-wrapper competitors.

---

## Chapter VII — Application of Laws & Sensitive Judicial Data (§§47–48)

### §47 — Application of relevant laws
- **Draft says:** All AI Systems deployed in Court processes shall comply with the DPDP Act 2023, the IT Act 2000, and all other laws in force; sensitive judicial data is to be accorded the highest standard of protection.
- **Alignment:** ✅ Pseudonymisation Gateway operationalises DPDP-side controls; DPDP-Law-to-Code encodes the obligations as runnable checks. Compliance-by-construction rather than by assertion.

### §48 — Sensitive judicial data
- **Draft says:** Sensitive judicial data **shall not be transferred to any external system without express written authorisation** (48(1)); transfers require technical + contractual safeguards; **data minimisation** — prefer systems needing less personal-data processing; **anonymise before any training/testing/refinement**; annual (≤1 year) cyber-security audits; least-privilege/need-to-know access reviewed yearly; AI incidents logged in the AI Incident Database.
- **Alignment:** ✅✅ **Local-first = sensitive judicial data never leaves the box**, which satisfies the 48(1) non-transfer rule by construction. ⚠️ We must ship (a) an on-box audit-log/incident record and (b) an anonymise-before-any-processing default to meet the minimisation + anonymisation duties.

---

## Chapter VIII — Capacity Building & Training (§§49–51)

### §49 — Capacity Building
- **Draft says:** The Apex Body shall design and implement capacity-building programmes for judges, court staff, and advocates on AI use in courts.
- **Alignment:** 🔶 wolfgang_rush has first-user evidence — a practising advocate has used the drafting stack for actual court work over a multi-week window in 2026. This is a live case study for §49 training programmes.

### §50–51 — Training and awareness
- **Draft says:** Training programmes for all stakeholders; public awareness initiatives.
- **Alignment:** 🔶 Training-content partnership opportunity. "How to use AI-assisted drafting before Indian High Courts" is a course wolfgang_rush could build and deliver.

---

## Chapter IX — Grievance Redressal & Remedies (§§52–53)

### §52–53 — Grievance mechanism and remedies
- **Draft says:** Any person aggrieved by AI-assisted court process may file a grievance with the AI Committee.
- **Alignment:** ⚠️ No automated grievance workflow. This is a court-side process, but wolfgang_rush tools should be designed to survive grievance scrutiny — explainability and audit trails are the defence.

---

## Chapter X — Miscellaneous (§§54–57)

### §54–57 — Power to direct, relax, modify, review, remove difficulties
- **Draft says:** The Apex Body / CJI may issue directions, relax provisions, and remove difficulties in implementation.
- **Alignment:** N/A (institutional flexibility provisions)

---

## Summary

| Category | Count |
|----------|-------|
| ✅ Aligned | 14 provisions |
| ⚠️ Partial | 10 provisions |
| ❌ Gap | 3 provisions (Ethical Impact Assessment, AI Register, AI Content Verification Authority) |
| 🔶 Opportunity | 6 surfaces (Procurement §46, Capacity Building §49, Technical Committee §24, local AI Committee §29, Training §50–51, Permissible-use schedule §18) |
