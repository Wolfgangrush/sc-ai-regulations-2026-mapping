# Gap Analysis

**What the Draft AI Regulations 2026 require that wolfgang_rush doesn't yet cover — and what would need to be built.**

---

## Gap 1: Ethical Impact Assessment (§3(v))

**What the draft requires:**
Pre-deployment and post-deployment ethical impact assessment of every AI system used in a Court process.

**What's missing:**
No EIA template, framework, or automated assessment tool exists in the wolfgang_rush stack.

**What to build:**
- An EIA template aligned with §3(v) and Chapter II principles (§§4–17)
- A self-assessment checklist that plugin maintainers (and deploying advocates) can complete
- Automated scoring against the 14 general principles (human primacy, fairness, transparency, explainability, accountability, auditability, data protection, purpose limitation, proportionality, inclusivity, data integrity, cyber security, presumption for innovation)

**Effort:** Small (template + checklist). The principles are already operationalised in the plugins — the EIA documents that alignment rather than creating it from scratch.

---

## Gap 2: AI Register Entry (§35)

**What the draft requires:**
Every AI Tool deployed in any Court must be entered in a public AI Register with:
- System capabilities and limitations
- Training data description
- Compliance status against the 14 general principles
- Designated Officer details
- Audit status

**What's missing:**
No register entry has been prepared for any wolfgang_rush plugin.

**What to build:**
- A per-plugin AI Register submission document (Markdown → PDF)
- A register-index page mapping each plugin to its registration status
- Standardised capability/limitation disclosure per plugin

**Effort:** Medium (14 plugins × 1-page registration document). Template once, fill per plugin.

---

## Gap 3: AI Content Verification Authority Integration (§39)

**What the draft requires:**
GenAI-generated content filed before any Court must be verified through a "designated centralised mechanism" — the AI Content Verification Authority.

**What's missing:**
The Verification Authority does not exist yet (it's created by the regulations themselves). No integration point exists.

**What to build:**
- A **reference architecture proposal** for the AI Content Verification Authority — what it should look like, how it should work, what APIs it should expose
- A **verification-hook** in plugin output: every generated pleading includes a hash + metadata block that a future Verification Authority can ingest
- A **verification-log format** (JSON schema) that any future authority can adopt

**Effort:** Large (architecture proposal + proto-implementation). This is the highest-signal contribution wolfgang_rush can make to the consultation — not just "we comply" but "here is how compliance infrastructure should work."

---

## Gap 4: Formal Audit Trail (§§10, 36)

**What the draft requires:**
AI systems shall maintain logs and be open to audit by empanelled auditors.

**What's missing:**
Plugin outputs are git-tracked (implicit audit trail) but there is no structured, machine-readable audit log per generation event.

**What to build:**
- Per-generation audit-log entry: timestamp, model, prompt hash, output hash, human-reviewer identity, approval timestamp
- Audit-log export (JSON/CSV) for auditor consumption
- Chain-of-generation tracking (which case-facts produced which draft, which human edits were made)

**Effort:** Medium. The plugin dispatch layer already has hooks for most of these data points.

---

## Gap 5: Multilingual Surface (§14 — Inclusivity)

**What the draft requires:**
AI shall not exclude linguistic minorities.

**What's missing:**
All wolfgang_rush plugin output is in English. Indian courts operate in English, Hindi, and regional languages (Marathi, Tamil, Bengali, etc.).

**What to build:**
- Translation layer for plugin output (English → Hindi, English → Marathi as Phase 1)
- Regional-language legal-terminology glossary
- Bhashini API integration (Government of India's National Language Translation Mission)

**Effort:** Large (translation quality is hard). A Phase-1 "translation wrapper" that passes plugin output through Bhashini is feasible; quality gate is the challenge.

---

## Gap 6: Security Audit Certification (§§16, 48)

**What the draft requires:**
AI systems shall comply with cyber security standards under IT Act 2000.

**What's missing:**
No external security audit of the wolfgang_rush stack. The codebase runs locally (no cloud dependency) which is inherently more secure, but formal certification is absent.

**What to build:**
- Security architecture document
- Threat model
- CERT-In empanelled auditor engagement (can be scoped post-consultation)

**Effort:** Medium (documentation) + external auditor cost.

---

## Gap 7: Accessibility (§14 — Inclusivity, continued)

**What the draft requires:**
AI shall not exclude persons with disabilities.

**What's missing:**
Plugin interfaces (CLI, Claude Code) are not tested for screen-reader compatibility or other accessibility standards.

**What to build:**
- Accessibility audit of the Claude Code / CLI interface
- Output format options (structured text, screen-reader-optimised)

**Effort:** Small to medium.

---

## Summary

| # | Gap | Priority | Effort | Pre-20/06 doable? |
|---|-----|----------|--------|-------------------|
| 1 | Ethical Impact Assessment template | High | Small | Yes |
| 2 | AI Register entries (14 plugins) | High | Medium | Yes (start, complete post-comment) |
| 3 | AI Content Verification Authority reference architecture | Highest | Large | Yes (architecture proposal only) |
| 4 | Formal audit trail | Medium | Medium | Partial (format spec in comment) |
| 5 | Multilingual surface | Medium | Large | No (acknowledge in comment, roadmap) |
| 6 | Security audit certification | Medium | Medium | No (acknowledge, commit to timeline) |
| 7 | Accessibility | Low | Small | Partial |

**The three gaps to address in the stakeholder comment (by 20/06):**

1. **EIA template** — can be shipped as a companion document to the comment
2. **AI Register format** — propose a standardised registration format
3. **AI Content Verification Authority reference architecture** — the highest-signal contribution; propose how verification infrastructure should work, drawing on the Pseudonymisation Gateway as the reference model for centralised court-AI infrastructure
