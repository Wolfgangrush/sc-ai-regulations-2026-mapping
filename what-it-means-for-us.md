# What the Draft AI-in-Courts Regulations 2026 mean for a local-first legal-AI stack

> Interpretive analysis of the Supreme Court of India's **[DRAFT] Regulations for Use of Artificial
> Intelligence in Courts, 2026** ([official PDF](https://cdnbbsr.s3waas.gov.in/s3ec0490f1f4972d133619a60c30f3559e/uploads/2026/06/2026060342.pdf), notice dated 03.06.2026; consultation closed 20.06.2026). Clause
> numbers are to the draft as published and **will shift on final notification** — verify every
> citation against the official instrument before relying on it. Not legal advice.

The draft reads as if written for a product shaped like a **local-first, human-in-the-loop,
no-training-on-court-data** legal-AI stack. Below, what is aligned, what constrains us, and where the
demand is — each tied to the clause that actually says it.

## ✅ Aligned by design (our architecture is the regulation's preference)
- **On-premise / sovereign cloud — §46(4)(j).** Mandatory vendor-contract term for any system processing
  Sensitive Judicial Data. Local orchestration keeps workspace files and drafts on-premise, though current
  plugin workflows send prompts to external LLM APIs (Claude or Gemini) unless configured with a local/on-premise
  model.
- **No transfer of sensitive judicial data — §48(1) (⚠️ Partial / engineering gap).** The plugins do **not**
  pseudonymise anything automatically: case documents you load are sent to the AI model you use (Claude or
  Gemini) and the model sees real names, numbers, and figures. `[Placeholder]` labels in `case-facts.md` are
  a drafting aid, **not** a privacy control. Remove or mask client identifiers before loading documents if
  confidentiality requires it (the separate `pseudonymisation-gateway` repository can be used by hand as an
  optional manual step), or run an approved on-premise model—§48(1) is not satisfied automatically today.
- **No retraining/fine-tuning on Court data without approval — §46(4)(k), §20(1)(a).** We use frozen models
  + RAG, not fine-tuning on court data. Aligned.
- **Human-in-the-Loop — §3(zb), §4, §12 (proportionality).** Final authority rests with the human; safeguards scale with risk.
  Our drafting/verification workflows are assistive, never autonomous.
- **Anti-hallucination + citation verification — §3(z) (hallucination *includes fabricated precedents/
  statutes*), §19(1)(d) (citation verification is an expressly permissible use).** These are the
  regulator's own words for what our deterministic verification layer does. **Lead with them.**
- **Transparency / no Black-Box — §7; explainability — §3(w).** A deterministic core is inherently explainable.

## ⚠️ Constraints / duties we must engineer for
- **§46(4)(g)/(h) documentation.** If court-engaged, ship full architecture + **training-data** docs and
  explainability documentation for High-Risk tools. Deterministic layer is easy; LLM-brain provenance is the lift.
- **§20(1)–(2) absolute prohibitions (non-derogable).** No risk-scoring (bail/recidivism/credibility), no
  outcome prediction, no profiling of parties/witnesses/advocates, no ADM-only adjudication. **Hard ban —
  our practice-brains must never drift into any scoring/prediction feature.**
- **§48 data-minimisation + anonymise-before-processing.** Mandatory pre-call pseudonymisation is not enforced
  by the plugins today (`[Placeholder]` labels in `case-facts.md` are a drafting aid, not a privacy control;
  users must remove or mask client identifiers manually—optionally via the separate `pseudonymisation-gateway`
  repository by hand—or use local-only models). Ship an on-box audit/incident log (§39, §48).
- **§3(y) & §43(3) disclosure duty on every filing.** Own the friction: auto-generate the disclosure/Annexure-I
  certificate inside the plugin (the Annexure formats are referenced but not yet published — track them).
- **🪤 §46(9) IP trap.** A tool built *primarily* using judicial data or public resources → the Court keeps
  ownership or a perpetual royalty-free licence; the vendor gets **no exclusive IP**. **Keep proprietary IP
  out of any court-data derivative.**

## 🎯 Opportunities (the draft directs courts to buy and train)
- **Presumption in favour of adoption — §16; "innovation over restraint" — §17.** The regulator wants tools like ours adopted.
- **CoRE-AI evaluation (§32) & AI Register (§37).** Get the citation-verifier + drafting stack evaluated by CoRE-AI (§32) and registered in the AI Register (§37) the moment submissions open.
- **AI Content Verification Authority — §44.** Position our verification layer to *be* (or feed) the designated verification mechanism.
- **Capacity building & training mandate — §49, §51.** Judges, advocates and staff *must* be trained → our on-box law-school becomes a compliance-grade training product, not a value-add.
- **Private-sector engagement doors — §33(6).** AI Committees may solicit private-sector input even post-consultation.

## Bottom line
The compliance narrative writes itself: **local orchestration (§46(4)(j), §48(1) — subject to on-premise inference or manually redacted inputs) · HITL (§3(zb), §4) ·
no-training-on-court-data (§20(1)(a), §46(4)(k)) · deterministic citation verification (§3(z), §19(1)(d))**
are each named and favoured. The one thing to never get lazy about is **§20** (no scoring/prediction), and
the one thing to protect is **§46(9)** (don't let core IP become a court-data derivative). The formal
comment window is closed, so the play now is **CoRE-AI / AI Register (§32, §37), the verification mandate (§44), and the
training market (§49)** — not text-shaping.
