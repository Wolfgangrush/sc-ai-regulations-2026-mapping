# SC AI Regulations 2026 — Clause Mapping & Stakeholder Comment

**Supreme Court of India — Draft Regulations for Use of Artificial Intelligence in Courts, 2026**

- 57 sections, 10 chapters
- Notice dated 03/06/2026 by the Artificial Intelligence Committee, Supreme Court of India
- **Stakeholder consultation:** Closed on **20 June 2026** (submissions were sent to `office.regcc@sci.nic.in`)
- Addressee: Member Secretary, AI Committee, Supreme Court of India

## What this repo is

A public clause-by-clause mapping of the Draft AI Regulations against the [wolfgang_rush](https://github.com/Wolfgangrush) legal-AI stack — 14 plugins, 39+ pleading types, Pseudonymisation Gateway, DPDP-Law-to-Code, and HITL drafting discipline — built over 2025–2026.

- 📄 [**clause-mapping.md**](./clause-mapping.md) — the clause-by-clause map.
- 🎯 [**what-it-means-for-us.md**](./what-it-means-for-us.md) — the strategic read (aligned / constraints / opportunities), each tied to the clause that says it.
- 🧩 [**gap-analysis.md**](./gap-analysis.md) · [**comment-template.md**](./comment-template.md).

> **Disclaimer.** This is *interpretive analysis* of a **draft** instrument that is **not in force** and whose consultation window closed on **20 June 2026**. Clause numbers are to the draft as published and **will shift on final notification**. Verify every clause against the [official Supreme Court draft PDF (Notice dated 03/06/2026)](https://cdnbbsr.s3waas.gov.in/s3ec0490f1f4972d133619a60c30f3559e/uploads/2026/06/2026060342.pdf) (published via [sci.gov.in](https://www.sci.gov.in)) before relying on it. This repository is analysis and commentary, **not legal advice**, and states no position on behalf of any court or authority.

It answers: *If the SC's draft becomes binding regulation tomorrow, what does wolfgang_rush already comply with, what needs work, and where are the gaps the legal-AI community should fill?*

## Who this is for

- **Advocates and law firms** preparing stakeholder comments on the draft
- **Legal-tech builders** aligning their tools with the regulatory direction
- **Judicial officers and court administrators** evaluating AI procurement
- **Anyone** who wants to understand the draft without reading 57 sections cold

## What's inside

| File | What it is |
|------|------------|
| [`clause-mapping.md`](./clause-mapping.md) | Every chapter and key section mapped to wolfgang_rush's existing stack, with compliance notes |
| [`gap-analysis.md`](./gap-analysis.md) | What's missing — provisions the current tooling doesn't cover and what would need to be built |
| [`comment-template.md`](./comment-template.md) | A fork-and-fill template for submitting stakeholder comments to the SC AI Committee |
| [`CONTRIBUTING.md`](./CONTRIBUTING.md) | How to contribute — PRs, issues, and comment collaboration |

## The 90% story

The draft asks for:

- **Anonymisation and data minimisation** (§3(k), §3(t)) → ⚠️ Partial: the drafting plugins do not pseudonymise automatically (case documents you load are sent to the AI model you use, Claude or Gemini, which sees real names, numbers, and figures; `[Placeholder]` labels in `case-facts.md` are a drafting aid, not a privacy control). Remove or mask client identifiers before loading documents if confidentiality requires it—the separate `pseudonymisation-gateway` repository provides reversible pseudonymisation (not §3(k) irreversible anonymisation) as an optional manual step
- **AI-assisted Court process including drafting** (§3(q)) → 14-plugin family covers filing, scheduling, evidence, and 39+ pleading types
- **Hallucination prevention** (§3(z)) → Hard Rule 1 (verify-upstream-before-claim) is operational discipline, not aspiration
- **Human-in-the-loop** (§3(zb)) → Every plugin output requires human review; the AI proposes, the advocate disposes
- **GenAI content disclosure** (§3(y), §43(3)) → Disclosure header format is drafted (see `comment-template.md`), while automated Annexure-I certificate generation and centralised verification integration are planned/unshipped pending publication of the official Annexure format
- **Private sector engagement** (§46) → Direct procurement surface for tools like these
- **Capacity building** (§49) → First-user evidence exists from a practising advocate using the stack in actual court work, 2026

The 10% gap: Ethical Impact Assessments (§3(v), §35), AI Register integration (§37), AI Incident Database logging (§39), AI Content Verification Authority hook (§44), and formal audit-trail output (§§9, 38). All mapped in [`gap-analysis.md`](./gap-analysis.md).

## Consultation Status (Archived)

The formal stakeholder comment window closed on **20 June 2026**. Post-consultation focus is on readiness for AI Register entry (§37), CoRE-AI evaluation (§32), AI Content Verification Authority integration (§44), AI Committee engagement (§33(6)), and capacity building (§49).

Original consultation address: `office.regcc@sci.nic.in`
Addressed to: The Member Secretary, AI Committee, Supreme Court of India

## License

CC0 — public domain. Fork, remix, use in your own comments.
