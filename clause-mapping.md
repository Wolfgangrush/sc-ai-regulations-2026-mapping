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
| §3(k) Anonymisation | Irreversibly altering personal info so data principal cannot be identified | ✅ **Pseudonymisation Gateway** — DPDP §8(5) primitive |
| §3(n) Black Box | Deep learning systems with non-transparent reasoning | ⚠️ Deterministic/prompting wrapper and output reasoning trails are transparent, but the underlying LLM (Claude or Gemini) uses proprietary black-box weights and training data unless an open-weight audited model is used |
| §3(q) Court process | Filing, scheduling, hearing management, evidence handling, legal research, **drafting**, translation, transcription, record management | ✅ 14 plugins × 39+ pleading types cover drafting; legal-research agent covers research |
| §3(r) Cyber security | IT Act 2000 §2(nb) definition | ⚠️ IT Act compliance is assumed, not explicitly certified |
| §3(s) Data | DPDP Act 2023 §2(h) definition | ✅ DPDP-Law-to-Code shipped May 2025 |
| §3(t) Data minimisation | Limiting data to what is necessary for the purpose | ⚠️ Plugins do not enforce pre-call pseudonymisation; case documents loaded are sent to Claude or Gemini with real names, numbers, and figures (`[Placeholder]` labels in `case-facts.md` are a drafting aid, not a privacy control). Users must remove or mask identifiers before loading documents if confidentiality requires it (the separate `pseudonymisation-gateway` repository can be used by hand as an optional manual step) |
| §3(u) Designated Officer | Judicial/court officer supervising AI Tool use | N/A (court-side role) / ⚠️ An advocate is not a judicial or court officer; an advocate's HITL review is parallel to—not a substitute for—a court-nominated Designated Officer when deployed in a court process |
| §3(v) Ethical Impact Assessment | Pre-and-post deployment evaluation of AI systems | ❌ No existing tool. This is a new compliance product opportunity. |
| §3(w) Explainability | Comprehensible account understandable without specialist knowledge | ✅ Plugin output discipline — every generated pleading includes a reasoning trail |
| §3(y) GenAI | **Mandatory disclosure: "no GenAI-generated content shall be filed or produced before any Court, without mandatory disclosure of its origin and verification through a designated centralised mechanism"** | ⚠️ Disclosure header format is drafted (`§3(y)`, `§43(3)`), while automated Annexure-I certificate generation is unshipped pending official Annexure formats and no centralised verification mechanism exists yet (AI Content Verification Authority, `§44`). |
| §3(z) Hallucination | Fabricated/misstated/erroneous legal facts, evidence, case precedents, statutory provisions, rules | ✅ Hard Rule 1 (verify-upstream-before-claim) — every assertion traceable to source |
| §3(zb) HITL | Mandatory human review; final authority rests with human | ✅ Operating principle — AI proposes, advocate reviews and signs |
| §3(zd) / §3(ze) LLM / ML | Large Language Model / Machine Learning definitions | ⚠️ Plugin stack uses external LLMs (Claude or Gemini); model provenance and training-data documentation remain open under §46(4)(g) |

> **Note on §3(k) (Anonymisation) & Privacy Claims:** `§3(k)` requires *irreversible* anonymisation and is therefore **⚠️ Partial** (not full `✅` compliance): the separate `pseudonymisation-gateway` repository performs *reversible* pseudonymisation (re-substituting real values with a key), which does not satisfy an irreversible-anonymisation standard. Moreover, the `wolfgang_rush` drafting plugins do **not** call any pseudonymisation gateway automatically—case documents you load are sent to the AI model you use (Claude or Gemini), which sees real names, numbers, and figures, and `[Placeholder]` labels in `case-facts.md` are a drafting aid, **not** a privacy control. Remove or mask client identifiers before loading documents if confidentiality requires it (using the separate `pseudonymisation-gateway` repository by hand as an optional manual step).

---

## Chapter II — General Principles (§§4–17)

| § | Principle | Draft requirement | wolfgang_rush alignment |
|---|-----------|-------------------|------------------------|
| §4 | Human Primacy and Judicial Independence | AI shall assist, not replace, human judgment in judicial functions | ✅ HITL is the core design principle |
| §5 | Rule of Law | AI use shall conform to constitutional values and existing legal framework | ⚠️ Implicit in plugin design but not documented as a compliance claim |
| §6 | Fairness and Non-Discrimination | AI shall not discriminate; shall ensure equal access | ⚠️ Plugin output is jurisdiction-aware but fairness audit is not automated |
| §7 | Transparency and Explainability | AI system design, capabilities, limitations, and outputs shall be transparent and explainable without specialist AI knowledge | ⚠️ Plugin READMEs and plain-English reasoning trails cover the wrapper, but underlying LLM (Claude or Gemini) weights/training data are proprietary unless an audited open-weight model is used |
| §8 | Accountability | Clear assignment of responsibility for AI-assisted outcomes | ✅ The advocate signing the pleading is accountable; the AI is a tool |
| §9 | Auditability and Continuous Oversight | AI systems shall maintain logs and be open to continuous oversight and audits | ⚠️ Plugin output is auditable (git-tracked drafts). System-level audit trail not yet built. |
| §10 | Data Protection and Privacy | Compliance with DPDP Act 2023 and privacy-by-design | ⚠️ DPDP-Law-to-Code checks exist, but plugins do not pseudonymise automatically (loaded case documents are sent to Claude or Gemini with real names, numbers, and figures; `[Placeholder]` labels in `case-facts.md` are a drafting aid, not a privacy control). Users must remove or mask identifiers manually (optionally via the separate `pseudonymisation-gateway` repository by hand). |
| §11 | Purpose Limitation | AI shall be used only for the specific purpose for which it is deployed | ✅ Each plugin is scoped to a single case-type/forum |
| §12 | Proportionality | AI use and safeguards shall be proportionate to the need and risk | ⚠️ Not explicitly assessed per-deployment |
| §13 | Inclusivity and Accessibility | AI shall not exclude persons with disabilities, linguistic minorities, or digitally disadvantaged persons | ⚠️ Plugin output is English-only and CLI/IDE accessibility is unverified. Multilingual surface is a gap. |
| §14 | Data Integrity | Data used by AI shall be accurate, complete, and reliable | ⚠️ Depends on user-provided case facts. Verification is advocate-side. |
| §15 | Cyber Security | AI systems shall comply with cyber security standards | ⚠️ IT Act compliance assumed. No external security audit. |
| §16 | Presumption in favour of responsible AI adoption | Regulation shall not be construed to stifle innovation; responsible adoption shall be presumed | ✅ The entire wolfgang_rush stack embodies this — built before regulation, designed for assistive compliance |
| §17 | Innovation over Restraint | Safe technological adoption is preferred over hyper-cautious restraint | ✅ Open-source legal-AI drafting architecture aligns directly with this posture |

---

## Chapter III — Permissible and Prohibited Uses (§§18–21)

### §18 — Appropriate Authority to identify use of AI in Courts
- **Draft says:** The Appropriate Authority (Apex Body / AI Committee) shall identify, evaluate, and approve specific AI tools and use-cases in Court processes.
- **Alignment:** 🔶 wolfgang_rush's assistive use-cases (drafting, legal research, anonymisation) are strong candidates for approval once submitted.

### §19 — Permissible uses of AI
- **Draft says:** Enumerates permissible assistive uses subject to prior approval and mandatory human oversight, including legal research, precedent retrieval, citation verification and document summarisation (§19(1)(d)) and anonymisation of records (§19(1)(i)).
- **Alignment:** 🔶 Directly covers wolfgang_rush's citation verification and drafting assistance workflows (`§19(1)(d)`), subject to Appropriate Authority approval.

### §20 — Prohibited uses of AI
- **Draft says:** Non-derogable prohibitions (§20(1)–(2)) barring unapproved use of personal data to train/test/refine AI (§20(1)(a)), AI-only adjudication or automated decision-making (§20(1)(b)–(c)), and risk-scoring or behavioural profiling of parties, accused persons, or witnesses (§20(1)(d) and (f)).
- **Alignment:** ✅ wolfgang_rush plugins are explicitly assistive, do not perform risk-scoring/profiling/ADM adjudication, and do not retrain/fine-tune core models on Court data.

### §21 — Remedial measures by AI Committee
- **Draft says:** Breaches or misuse are reported to the AI Secretariat and placed before the AI Committee for remedial action (including suspension or withdrawal).
- **Alignment:** ⚠️ No automated remedial-measure or incident reporting workflow. This is advocate-side.

---

## Chapter IV — Policy Making & Institutional Mechanism (§§22–34)

### §§22–25 — Apex Body, functions, powers, and committees
- **Draft says:** Headed by CJI or nominee; supreme authority for AI governance in courts, with power to constitute standing committees.
- **Alignment:** N/A (institutional design)

### §§26–31 — Standing Committees (Judicial §26, Technical §27, Infrastructure & Finance §28, Case & Data Management §29, Cyber Security §30) and Procedure (§31)
- **Draft says:** Specialised standing committees of the Apex Body for judicial workflows, technical validation, infrastructure, case/data management, and cybersecurity.
- **Alignment:** 🔶 The Technical Committee (§27) is a direct surface for wolfgang_rush to contribute reference implementations and technical standards input.

### §32 — Centre of Research and Excellence on Artificial Intelligence (CoRE-AI)
- **Draft says:** Multi-disciplinary research and evaluation body tracking global AI developments and evaluating AI tools proposed for court use.
- **Alignment:** 🔶 Direct evaluation and research partnership surface for citation-verification and drafting tools.

### §33 — AI Committees (Supreme Court & each High Court)
- **Draft says:** Each Court shall constitute its own AI Committee for local oversight; under §33(6), AI Committees may solicit suggestions from universities, researchers, and private-sector undertakings.
- **Alignment:** 🔶 Each HC's local AI Committee is a direct surface for engagement (§33(6)) and pilot adoption—bench-config exemplars already exist for multiple Indian HCs.

### §34 — AI Secretariat
- **Draft says:** Administrative secretariat supporting each AI Committee, maintaining operational compliance records.
- **Alignment:** N/A (institutional)

---

## Chapter V — Oversight, Audits and Incident Management (§§35–45)

### §35 — Oversight and accountability
- **Draft says:** Mandates continuous human accountability and pre-deployment Technical and Ethical Impact Assessment (TEIA) before approval.
- **Alignment:** ❌ No TEIA template or automated assessment workflow exists yet (see §3(v)).

### §36 — Controlled Environment Testing
- **Draft says:** Empowers the Appropriate Authority to require time-limited sandbox/trial evaluation supervised by the AI Secretariat before live deployment.
- **Alignment:** 🔶 Direct pilot/sandbox pathway for testing open-source drafting and citation-verification tools.

### §37 — AI Register
- **Draft says:** Every AI Tool deployed in any Court shall be entered in an official AI Register with details of its capabilities, limitations, training data, impact assessments, audits, and incidents.
- **Alignment:** ❌ No existing AI Register entry. Would need to prepare a registration submission for each plugin. This is a pre-deployment requirement.

### §38 — Audits
- **Draft says:** AI systems shall be subject to periodic technical, legal, and ethical audits (at least annually).
- **Alignment:** ⚠️ Plugin outputs are auditable (version-controlled drafts). Formal structured audit-trail output per §9 and external security audit are not yet built.

### §39 — AI Incident Database
- **Draft says:** Central repository logging AI errors, hallucinations, malfunctions, and security breaches.
- **Alignment:** ❌ No incident-reporting integration or structured on-box incident log.

### §40 — Discretion in supervising AI Systems
- **Draft says:** Supervising officers retain full independent discretion to accept, modify, or reject AI outputs.
- **Alignment:** ✅ Consistent with wolfgang_rush's assistive HITL discipline—every draft requires advocate review and sign-off.

### §41 — Review of AI Systems already in use
- **Draft says:** AI Secretariat reviews pre-existing AI systems within one year of commencement.
- **Alignment:** N/A (institutional transitional review)

### §42 — Emergency and fall-back protocol
- **Draft says:** Every AI deployment shall have a documented fall-back to manual process if the AI fails.
- **Alignment:** ✅ The plugins are assistive — fall-back is "the advocate drafts manually," which is the baseline.

### §43 — Transparency and disclosure
- **Draft says:** Requires mandatory disclosure of AI assistance in court processes and filings; §43(3) requires parties/advocates to file a prescribed declaration/certificate (Annexure-I, formats referenced but not yet appended in the preliminary draft).
- **Alignment:** ⚠️ Disclosure header format is drafted in `comment-template.md`, while automated Annexure-I certificate generation is unshipped pending publication of the official Annexure format.

### §44 — AI Content Verification Authority
- **Draft says:** Establishes a dedicated authority setting verification standards, tools, and protocols for GenAI-generated content before filing.
- **Alignment:** ❌ This is the single biggest infrastructure gap. The regulations contemplate a central verification authority that does not exist yet, and no verification hook is shipped.

### §45 — Annual Transparency Report
- **Draft says:** High Courts, Tribunals, and Commissions submit yearly transparency reports on active AI systems.
- **Alignment:** N/A (reporting obligation on Courts, not tool providers)

---

## Chapter VI — Procurement & Private Sector Engagement (§46)

### §46 — Engagement of Private Entities
- **Draft says:** No private entity may provide any AI service in a Court process without the prior written approval of the Appropriate Authority (46(1)), following evaluation (46(2)) and Chief-Justice-determined procurement (46(3)). **Every vendor contract must include mandatory clauses (46(4))** on: (a) ownership of / access to Court data and AI outputs; (b) no use of Sensitive Judicial Data beyond the engagement; (g) source & model transparency incl. **architecture and training-data documentation**; (h) explainability documentation for High-Risk AI Tools; (i) indemnity protecting the Court; **(j) on-premise or sovereign-cloud deployment for systems processing Sensitive Judicial Data**; **(k) prohibition on retraining/fine-tuning on Court data without AI-Committee approval**; (l) liability allocation. An expedited ≤30-day approval lane exists for admin-only, no-personal-data, non-adjudicatory tools (46(7)). **Critically, 46(9): tools built primarily using judicial data or public resources → the Court retains ownership or a perpetual royalty-free licence; the vendor gets no exclusive IP.**
- **Alignment:** 🔶 / ⚠️ **— this is wolfgang_rush's single most material clause.**
  - ⚠️ **46(4)(j) on-premise/sovereign-cloud** — orchestration and files are local, but current plugin workflows send loaded case documents to external LLM APIs (Claude or Gemini), which see real names, numbers, and figures unless configured with an on-premise model or manually redacted inputs. **46(4)(k) no-retraining-on-Court-data** aligns with our frozen-model + RAG design (subject to API terms).
  - ⚠️ **46(4)(g)/(h)** — if court-engaged, we must ship full architecture + training-data documentation and explainability docs (our deterministic layer is easy to document; LLM-brain provenance is the harder lift).
  - ⚠️ **46(9) is an IP trap** — any tool built *primarily* on court data can be claimed by the Court. Keep proprietary IP out of court-data derivatives; use frozen models + RAG, never core-model fine-tuning on court data.
- **Note:** §46 is both the statutory door for procurement *and* the strictest constraint surface.

---

## Chapter VII — Application of Laws & Sensitive Judicial Data (§§47–48)

### §47 — Application of relevant laws
- **Draft says:** All AI Systems deployed in Court processes shall comply with the DPDP Act 2023, the IT Act 2000, and all other laws in force; sensitive judicial data is to be accorded the highest standard of protection.
- **Alignment:** ⚠️ DPDP-Law-to-Code encodes statutory obligations as runnable checks, but the plugins do not enforce automatic pseudonymisation (case documents loaded are sent to Claude or Gemini with real names, numbers, and figures; `[Placeholder]` labels in `case-facts.md` are a drafting aid, not a privacy control). Users must remove or mask client identifiers before loading documents if confidentiality requires it (the separate `pseudonymisation-gateway` repository can be used by hand as an optional manual step).

### §48 — Sensitive judicial data
- **Draft says:** Sensitive judicial data **shall not be transferred to any external system without express written authorisation** (48(1)); transfers require technical + contractual safeguards; **data minimisation** — prefer systems needing less personal-data processing; **anonymise before any training/testing/refinement**; annual (≤1 year) cyber-security audits; least-privilege/need-to-know access reviewed yearly; AI incidents logged in the AI Incident Database.
- **Alignment:** ⚠️ **Local orchestration vs external LLM inference:** Workspace files and git drafts stay local, but current plugin workflows send loaded case documents to external AI models (Claude or Gemini), so the model sees real names, numbers, and figures—meaning §48(1) is **not** satisfied automatically. `[Placeholder]` labels in `case-facts.md` are a drafting aid, not a privacy control; remove or mask client identifiers before loading documents if confidentiality requires it (optionally using the separate `pseudonymisation-gateway` repository by hand) or run an approved on-premise model. An on-box audit-log/incident record (§39) is also not yet shipped.

---

## Chapter VIII — Capacity Building & Training (§§49–51)

### §49 — Capacity Building
- **Draft says:** The Apex Body shall design and implement capacity-building programmes for judges, court staff, and advocates on AI use in courts.
- **Alignment:** 🔶 wolfgang_rush has first-user evidence — a practising advocate has used the drafting stack for actual court work over a multi-week window in 2026. This is a live case study for §49 training programmes.

### §§50–51 — Repository of best practices on AI Incidents (§50) and Review of training programmes (§51)
- **Draft says:** Central repository of best practices/lessons from AI incidents (§50) and periodic review of training curricula (§51).
- **Alignment:** 🔶 Training-content partnership opportunity. "How to use AI-assisted drafting before Indian High Courts" is a course wolfgang_rush could build and deliver.

---

## Chapter IX — Grievance Redressal & Remedies (§§52–53)

### §§52–53 — Grievance Redressal (§52) and Other remedies (§53)
- **Draft says:** Any person aggrieved by AI-assisted court process may lodge a grievance with the AI Committee, without prejudice to other legal remedies.
- **Alignment:** ⚠️ No automated grievance workflow. This is a court-side process, but wolfgang_rush tools should be designed to survive grievance scrutiny — explainability and audit trails are the defence.

---

## Chapter X — Miscellaneous (§§54–57)

### §§54–57 — Non-derogation (§54), Power to issue directions (§55), Power to relax/modify (§56), Review of regulations (§57)
- **Draft says:** Regulations supplement existing laws (§54); Apex Body/CJI may issue directions (§55), relax/modify provisions (§56), and periodically review regulations (§57).
- **Alignment:** N/A (institutional flexibility provisions)

---

## Summary

| Category | Count |
|----------|-------|
| ✅ Aligned | 15 provisions (§2, §3(i), §3(q), §3(s), §3(w), §3(z), §3(zb), §4, §8, §11, §16, §17, §20, §40, §42) |
| ⚠️ Partial | 23 provisions (§3(j), §3(k) [see note above], §3(n), §3(r), §3(t), §3(u) [court-side role], §3(y), §3(zd)/(ze), §5, §6, §7, §9, §10, §12, §13, §14, §15, §21, §38, §43, §47, §48, §§52–53; plus §46 vendor constraints) |
| ❌ Gap | 5 provisions (Ethical Impact Assessment §3(v), Oversight/TEIA §35, AI Register §37, AI Incident Database §39, AI Content Verification Authority §44) |
| 🔶 Opportunity | 9 surfaces (Authority approval §18, Permissible uses §19, Standing/Technical Committee §§26–31 / §27, CoRE-AI §32, AI Committees §33, Controlled Testing §36, Procurement §46 [🔶 / ⚠️], Capacity Building §49, Best Practices & Training Review §§50–51) |
