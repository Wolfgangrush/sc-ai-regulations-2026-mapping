# Stakeholder Comment Template

**Draft Regulations for Use of Artificial Intelligence in Courts, 2026**
Supreme Court of India, Artificial Intelligence Committee

**Consultation status: Closed (original submission deadline: 20 June 2026; archived for reference and post-consultation adaptation)**
**Email: `office.regcc@sci.nic.in`**
**Addressee: The Member Secretary, AI Committee, Supreme Court of India**

---

> **How to use this template:**
> 1. Fork this repo
> 2. Fill in the sections below — keep what you agree with, modify what you don't, add what's missing
> 3. Convert to PDF on your letterhead
> 4. Email to `office.regcc@sci.nic.in` *(note: the 20 June 2026 consultation window has closed; adapt for post-consultation submissions or AI Committee engagement under §33(6))*
> 5. If you file a comment based on this template, consider opening a PR back to this repo with your additions
>
> The sections marked `[OPTIONAL]` can be deleted. The sections marked `[RECOMMENDED]` are the ones the SC AI Committee is most likely to read.

---

**[YOUR LETTERHEAD]**

**Date:** [DATE]

**To,**
The Member Secretary,
Artificial Intelligence Committee,
Supreme Court of India,
Tilak Marg, New Delhi – 110001

**Email:** `office.regcc@sci.nic.in`

**Subject: Stakeholder Comments on the Draft Regulations for Use of Artificial Intelligence in Courts, 2026**

Respected Sir/Madam,

I am [YOUR NAME], [YOUR DESIGNATION — advocate, legal-tech developer, academic, etc.], practising at [YOUR COURT / JURISDICTION]. I welcome the initiative of the Supreme Court's Artificial Intelligence Committee in framing comprehensive regulations for AI use in Indian courts. The draft is well-structured, grounded in sound principles, and forward-looking. These comments are offered in the spirit of constructive engagement.

---

## Part A: General Comments on the Draft

### A1. Overall structure and scope

[RECOMMENDED]

The 10-chapter, 57-section structure is comprehensive and well-organised. The application to both judicial and administrative functions (§2) is appropriate — AI touches filing, scheduling, defect scrutiny, and certified-copy workflows as much as it touches adjudication.

The phased notification mechanism (§1(2)) is prudent. High Courts differ in infrastructure readiness; allowing each Chief Justice to notify commencement ensures adoption matches capacity.

**Suggestion:** Consider specifying a maximum timeline for notification (e.g., "within 12 months of the Apex Body's recommendation") to prevent indefinite deferral.

### A2. The 14 General Principles (Chapter II)

[RECOMMENDED]

The principles at §§4–17 — human primacy and judicial independence, rule of law, fairness and non-discrimination, transparency and explainability, accountability, auditability and continuous oversight, data protection and privacy, purpose limitation, proportionality, inclusivity and accessibility, data integrity, cyber security, presumption in favour of responsible AI adoption, and innovation over restraint — form an excellent normative foundation. They align with international best practice (EU AI Act, UK Judiciary AI Guidance, UNESCO AI Ethics Recommendation) while being tailored to Indian constitutional values.

**Suggestion:** §§16–17 (presumption in favour of responsible AI adoption; innovation over restraint) are particularly important. They should be strengthened with an explicit statement that *uncertainty about compliance shall not be a ground for refusing to pilot AI tools that prima facie satisfy the Chapter II principles* — otherwise the default posture may become "wait for perfect clarity," which stifles the innovation the draft correctly values.

### A3. The GenAI disclosure rule (§3(y) and §43(3))

[RECOMMENDED]

The mandatory disclosure requirement for GenAI-generated content — "no such GenAI-generated content shall be filed or produced before any Court, without mandatory disclosure of its origin and verification through a designated centralised mechanism" (§3(y)), operationalised at filing through §43(3) and Annexure-I (formats referenced in the draft remain to be published) — is one of the most operationally significant provisions in the draft.

**Suggestion:** The disclosure header format should be standardised by the Apex Body. A suggested format:

```
[AI-ASSISTED DRAFT — GenAI Tool: <tool-name> | Version: <version>
Human Reviewer: <advocate-name> | Reviewed: <date>
Verification Status: <pending/verified> | Verification Ref: <ref>]
```

This header, placed at the top of every AI-assisted filing, satisfies the disclosure requirement without adding friction to the filing workflow.

---

## Part B: Clause-Specific Comments

### B1. Definitions (§3)

| Definition | Comment |
|------------|---------|
| §3(k) — Anonymisation | The distinction between anonymisation (irreversible) and pseudonymisation (reversible with a key) should be explicit. Pseudonymisation is often the correct choice for court records — data may need to be re-identified for appeal or review. Reference implementations exist (see Part C). |
| §3(v) — Ethical Impact Assessment | The EIA concept is sound. The draft should specify whether the EIA is a one-time pre-deployment assessment or a continuous obligation. Recommend: pre-deployment EIA + annual review. A template EIA aligned with the 14 Chapter II principles would assist compliance. |
| §3(y) — GenAI | The definition correctly captures the distinctive risks of generative AI. The disclosure requirement should be extended to cover *any* AI-generated content, not only GenAI — traditional ML/NLP tools that summarise or classify case documents also affect judicial outcomes. |
| §3(z) — Hallucination | The definition is precise. It should be supplemented with an explicit obligation on AI tool providers to disclose known hallucination rates and mitigation measures. Transparency about limitations is as important as transparency about capabilities. |

### B2. Permissible and Prohibited Uses (§§18–21)

[RECOMMENDED]

The prohibited-use provision (§20 — no autonomous adjudication, no risk-scoring or profiling, no unapproved training on personal data) is well-drafted and necessary. It draws a bright line: AI assists, humans decide.

**Suggestion:** The Appropriate Authority's power to identify and approve permissible uses (§§18–19) should include a **sandbox mechanism** — a time-limited, supervised pilot framework where new AI use-cases can be tested before formal inclusion in the permissible-use schedule. This avoids the deadlock where a use-case cannot be tested because it is not yet permitted, and cannot be permitted because it has not been tested.

### B3. Institutional Mechanism (Chapter IV, §§22–34)

The institutional architecture is thorough. Two observations:

1. **Technical Committee (§27):** Should include at least one member with hands-on experience building or deploying legal-AI systems. Theoretical AI expertise is different from operational expertise.

2. **AI Committees (§33):** The composition should include a practising advocate with AI literacy. Advocates are the primary users of court-facing AI (for drafting, filing, and research); their perspective should be institutionalised.

### B4. AI Register (§37)

[RECOMMENDED]

The AI Register is the backbone of the oversight framework. It should be:
- **Public by default** (with limited redactions for security-sensitive details)
- **Machine-readable** (JSON/API-accessible, not only PDF)
- **Standardised** (a prescribed format from the Apex Body)

A suggested registration format is set out in Part C (Section C5).

### B5. AI Content Verification Authority (§44)

[OPTIONAL — include if you have technical views]

This is the most ambitious infrastructure provision in the draft. A centralised verification authority for GenAI content is unprecedented globally. The draft leaves the mechanism undesigned — which is correct at the regulation stage, but the implementation challenge is significant.

**Suggestion:** The Verification Authority should be designed as a **lightweight API-driven service**, not a heavyweight bureaucratic body. A plugin or integration point that Court filing systems can call — "verify this content" → returns a verification token. While the separate `pseudonymisation-gateway` repository is a local/self-hosted manual tool rather than a hosted centralised service, a lightweight stateless verification API pattern is worth studying for the Verification Authority.

### B6. Engagement of Private Entities (§46)

[RECOMMENDED]

§46 is well-drafted and timely. Indian courts do not have in-house AI development capacity; engagement with private entities is the only viable path to adoption.

**Suggestion:** The procurement framework should explicitly permit **open-source tools** and **reference implementations** to be procured or adopted without a full tender process. An open-source AI drafting tool that is publicly auditable and forkable should have a lighter procurement path than a proprietary black-box system.

---

## Part C: Reference Implementations and Existing Tools

[OPTIONAL — include if you are a legal-tech builder or user]

The following existing tools are aligned with the draft's requirements and may serve as reference points for the Apex Body and Technical Committee:

### C1. Pseudonymisation Gateway
- **Alignment:** §3(t) Data minimisation, §47 DPDP Act compliance (note: reversible pseudonymisation, not §3(k) irreversible anonymisation)
- **What it does:** Separate local/self-hosted repository that can be used manually to replace party names, case numbers, and identifying details with structural placeholders before AI processing and re-substitute real values before filing. Not called automatically by the drafting plugins (which send loaded case documents to the AI model you use, Claude or Gemini, where `[Placeholder]` labels in `case-facts.md` are a drafting aid, not a privacy control).
- **Status:** Operational standalone repo, open-source (optional manual pre-processing step)

### C2. wolfgang_rush plugin family (14 plugins, 39+ pleading types)
- **Alignment:** §3(q) Court process (drafting), §3(i) AI System, §3(zb) HITL, §3(z) Hallucination prevention
- **What it does:** AI-assisted drafting for 39+ pleading types across Supreme Court, 4 High Court benches, ITAT, DRP, Rent Controller, and 9 international jurisdictions
- **Status:** Operational, open-source

### C3. DPDP-Law-to-Code
- **Alignment:** §3(s) Data, §47 DPDP Act 2023 compliance
- **What it does:** Operationalises DPDP Act 2023 obligations into executable code-level compliance checks
- **Status:** Operational, open-source

### C4. AI Law Firm (India + 8 international jurisdictions)
- **Alignment:** §49 Capacity Building, §3(i) AI System
- **What it does:** Multi-jurisdictional AI-assisted legal drafting and research
- **Status:** v0.1.0, operational with first-user evidence from practising-advocate use, 2026

### C5. Suggested AI Register Entry Format (§37)
```json
{
  "tool_name": "<plugin-or-system-name>",
  "version": "<semver>",
  "vendor_or_maintainer": "<name-and-license>",
  "approved_court_processes": ["<e.g., drafting, legal_research, citation_verification>"],
  "capabilities": ["<short list>"],
  "known_limitations": ["<e.g., English-only, external LLM inference>"],
  "training_data_and_model_provenance": "<model-provider / open-weight details; no fine-tuning on court data>",
  "chapter_ii_compliance_status": {"§§4-17": "<summary>"},
  "teia_status": "<pre-deployment / post-deployment assessment reference (§3(v), §35)>",
  "designated_officer": "<court-nominated officer name/role (§3(u))>",
  "audit_status": "<last-audit-date and auditor (§38)>",
  "incident_database_ref": "<§39 incident log identifier>"
}
```

---

## Part D: Additional Suggestions

[OPTIONAL]

### D1. Sandbox provision
See B2 above. A sandbox mechanism in §§18–19 (building on controlled environment testing under §36) would accelerate adoption and generate evidence for the permissible-use schedule.

### D2. Open-source preference
The procurement framework (§46) should include a preference for open-source tools where functionality and security are equivalent. Open-source tools are auditable, forkable, and avoid vendor lock-in — all properties that serve the judiciary's long-term interests.

### D3. Multilingual obligations
The inclusivity and accessibility principle (§13) should be strengthened with a concrete multilingual obligation: AI tools deployed in High Courts should support the official language(s) of that Court's state within a reasonable timeline.

### D4. Training mandate
§49 (Capacity Building) should require that every advocate filing AI-assisted content has completed a prescribed AI-literacy module. This is the logical counterpart to the GenAI disclosure rule — disclosure is meaningful only if the disclosing advocate understands what they are disclosing.

---

## Conclusion

The Draft Regulations are a significant and timely step. India has the opportunity to set a global benchmark for AI governance in the judiciary — one that is principle-based, innovation-friendly, and grounded in the constitutional values of fairness, transparency, and equal access to justice.

I commend the Artificial Intelligence Committee for its work and offer these comments in support of that effort.

Sincerely,

**[YOUR NAME]**
[YOUR DESIGNATION]
[YOUR ENROLMENT NUMBER, IF APPLICABLE]
[YOUR COURT / JURISDICTION]
[YOUR EMAIL]
[YOUR PHONE]

---

## Checklist before submitting

- [ ] Printed on your letterhead
- [ ] Signed and dated
- [ ] Converted to PDF
- [ ] Emailed to `office.regcc@sci.nic.in`
- [ ] Subject line: "Stakeholder Comments on the Draft Regulations for Use of Artificial Intelligence in Courts, 2026"
- [ ] Adapted for post-consultation submission (original 20 June 2026 consultation window closed)
