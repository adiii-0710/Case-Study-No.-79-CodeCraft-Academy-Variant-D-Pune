# Responsible AI Review — Case Study 79

## Scope and principles

This review covers the fictional beginner Python notes, synthetic practice cases, prompt outputs, citations, revision pack, and teacher approval workflow. Course material is the source of truth; AI output remains a draft until evidence checks and human review are complete.

| Area | Risk | Mitigation and current evidence | Status |
|---|---|---|---|
| Bias and accessibility | Examples may assume a narrow background, use unfamiliar names, or present one learning style. | Use neutral synthetic names and varied beginner examples; review language for clarity and accessibility. No demographic fairness study was conducted. | Mitigation documented; formal audit NOT VERIFIED |
| Privacy | Student identifiers, submissions, or personal data could be uploaded to an external AI service. | Use fictional course notes and synthetic test inputs only; exclude student personal data. NotebookLM workspace account data handling depends on account type/settings; confirm institutional policy before real learner data. | Synthetic-only in this work; institution policy confirmation pending |
| Copyright | Uploaded or generated content could reproduce protected material. | Course notes are fictional original content. Do not upload copyrighted textbooks without permission; inspect generated passages before reuse. | Fictional notes used; final human review pending |
| Transparency | Readers may mistake generated answers, citations, or verdicts for validated facts. | Label generated content and source references; retain verdicts and failure history. The V2 P03 retests show a failure even when the model self-labeled output Correct. | Implemented: original failures, corrected answers, and verdict history are retained; pack remains a draft pending teacher approval |
| Human oversight | Incorrect code or source mappings can reach learners if approved automatically. | Independent claim checking, teacher checkpoint, and explicit pending approval status. Preserve failed cases and corrected history. | Teacher review PENDING |
| Accuracy and hallucination | Wrong code, unsupported details, or false citations. | Check each claim against exact source lines; reject nonexistent citations; use `Correct`, `Partly Correct`, `Wrong`, or `Unverifiable`. Initial independent review: VC-14 and VC-17 failed, and their P03 V2 retests failed. Later P03 V3/P04 V2 checks accepted corrected answers for both; the intermediate VC-17 Partly Correct result remains in the record. | Active mitigation: original VC-14/VC-17 failures are preserved; corrected answers passed independent P04 review |
| Security and data handling | External services may retain uploaded sources or prompts under different terms. | This project has no secrets or personal data. Check current service terms and account controls before expanding source sensitivity or sharing notebooks. | Policy review for deployment NOT VERIFIED |

## Human approval gate

Teacher approval has **not** been recorded. The revision pack must remain a draft until a teacher reviews the summaries, mapped questions, model answers, citations, and verification findings. The original VC-14 and VC-17 failed outputs remain historical evidence; only the later independently checked corrected answers are accepted as answer evidence.

## Limits

No demographic audit, institutional privacy assessment, copyright counsel review, or deployment security review was performed. This document records project controls and gaps; it does not claim regulatory compliance.
