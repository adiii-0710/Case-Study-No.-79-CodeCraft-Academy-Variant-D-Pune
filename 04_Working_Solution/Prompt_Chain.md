# Prompt Chain — CodeCraft Academy

## Source of truth and execution order

The master course catalogue and approved lesson notes in `02_Course_Materials` are the source of truth. Intermediate summaries, questions, mappings, and answers do not replace or amend those notes. Preserve every source ID and numbered line reference from the original note section.

Execution order is **P01 → P02 → P05 → P03 → P04 → human review**. P05 is run immediately after question generation so a question must have a checked outcome mapping before an answer is generated. The base chain uses the P01–P05 V1 templates in `03_Prompt_Library/Prompt_Library.md`; use the evidence-driven P03 V3 revision and P04 V2 verification template for the VC-14/VC-17 retests. Payloads follow `03_Prompt_Library/JSON_Output_Contracts.md`.

## P01 — Summarisation

- **Purpose:** Produce a beginner-level summary of one topic, with note evidence and relevant course outcome IDs.
- **Input:** Course ID and name, topic, course outcomes, and the matching original lesson-note sections (`{{course_id}}`, `{{course_name}}`, `{{topic}}`, `{{course_outcomes}}`, `{{lesson_notes}}`).
- **Output:** Topic Summary JSON: supported summary points, outcome IDs, and source IDs with inclusive numbered line ranges.
- **Interface contract:** P01 input comes from the catalogue and selected original note sections. Its output must match the Topic Summary structure in `JSON_Output_Contracts.md`. P02 receives this summary alongside the original notes and outcomes; it must not rely on the summary alone.
- **Validation gate:** Confirm the topic and course are valid, each summary point is supported by the cited source lines, and every cited ID/range exists in the supplied note. Confirm any listed outcomes are catalogue outcomes supported by the topic.
- **Failure handling:** Reject missing or mismatched citations; rerun P01 with the original note excerpt. If the notes do not support the requested claim, remove it or mark it unsupported. Do not pass a failed summary to P02.

## P02 — Practice Question Generation

- **Purpose:** Generate beginner practice questions from an approved topic summary and the original notes.
- **Input:** P01 Topic Summary JSON, original lesson-note sections, catalogue course outcomes, and requested question count.
- **Output:** Practice Questions JSON. Each question has an ID, learner-facing text, provisional course outcome ID, difficulty, expected-answer outline, and source ID/line ranges supporting the tested concept.
- **Interface contract:** P02 reads P01's `course_id`, `topic`, `outcome_ids`, `summary_points`, and `sources`; it also receives the original `lesson_notes` and full relevant `course_outcomes`. Its output follows the Practice Questions contract. The provisional mapping and evidence pass to P05 for checking.
- **Validation gate:** Check that question text is answerable from the original notes, every question has a provisional valid outcome ID, and each source ID/range supports the concept. Do not treat topic similarity alone as proof of outcome alignment.
- **Failure handling:** Remove unsupported content and regenerate from the original notes. If the mapping is absent or questionable, send the draft through P05 and revise in P02. Failed questions do not advance to answer generation.

## P05 — Course Outcome Mapping

- **Purpose:** Check that every accepted generated question is directly aligned to at least one course outcome and report outcome coverage gaps.
- **Input:** P02 questions and provisional mappings, the catalogue outcome list, and relevant original notes.
- **Output:** Course Outcome Mappings JSON with one mapping record for each accepted question, a valid course outcome ID, alignment reason, source evidence, and `uncovered_outcome_ids`.
- **Interface contract:** P05 consumes P02's `question_id`, `question_text`, `course_outcome_id`, and `sources`. A mapping returned to the chain must match the P05 contract and the catalogue. Its verified `course_outcome_id` is passed into P03 with the question. Every accepted question must be mapped; a draft with no defensible fit is returned for revision, not silently omitted or assigned a fabricated ID.
- **Validation gate:** Confirm every accepted question appears exactly once or with all justified outcomes, every outcome ID is valid for the course, the evidence supports the alignment, and the coverage list names all outcomes with no question.
- **Failure handling:** Return invalid or weak mappings to P02 for question revision, then rerun P05. Report uncovered outcomes explicitly; add or revise questions in P02 and repeat mapping. Do not generate answers from a failed mapping set.

## P03 — Model Answer Generation

- **Purpose:** Create a concise model answer aligned to a mapped question and its outcome.
- **Input:** A P02 question that passed P05, its verified outcome mapping, the relevant original notes, and source references.
- **Output:** Model Answer JSON with `question_id`, `course_outcome_id`, answer text, reasoning, and supporting source ID/line ranges.
- **Interface contract:** P03 consumes the verified P05 mapping plus the matching P02 question and original note excerpt. The answer's question and outcome IDs must match those inputs. Its output follows the Model Answer contract and is passed to P04 together with the same original note sections.
- **Validation gate:** Check answer completeness, beginner-level clarity, alignment with the question and mapped outcome, and that each citation exists in the original notes. This gate checks structure and traceability; P04 performs evidence verification.
- **Failure handling:** If the answer is incomplete, unsupported, or incorrectly cited, regenerate P03 from the original notes. If the question or mapping itself is at fault, return it to P02/P05. No unvalidated answer is sent forward as approved.

## P04 — Answer Verification

- **Purpose:** Compare each material claim in the model answer to the original approved lesson notes.
- **Input:** P02 question, P05-verified outcome mapping, P03 model answer, and original lesson-note sections.
- **Output:** Verification Result JSON with claim checks, source IDs/numbered lines, explanation, and exactly one verdict: **Correct**, **Partly Correct**, **Wrong**, or **Unverifiable**.
- **Interface contract:** P04 consumes the `question_id` and `course_outcome_id` shared by P02/P05/P03. Evidence must point to the original source, not an intermediate summary or the generated answer. Output follows the Verification Result contract; it is attached to that question and answer for human review.
- **Validation gate:** Confirm every answer has a verdict, each material claim was checked, citations point to relevant original lines, and the verdict follows from the evidence. `Unverifiable` is a valid recorded verdict but does not count as verified content for the final pack.
- **Failure handling:** Missing or incorrect evidence triggers a P04 recheck after correcting the answer's citations. `Partly Correct` or `Wrong` routes the answer to P03 for correction; a faulty question or outcome mapping returns to P02/P05. If the source cannot support the claim, keep it `Unverifiable` and exclude it from approved answers unless a human reviewer resolves it from approved source material. Never silently pass a failed gate.

## Human review and approval

After P04 passes its structural gate, a human reviewer checks mappings, claims, citations, and verdicts against the original notes. The reviewer resolves borderline cases, confirms all course outcomes have mapped questions, and checks that no failed or `Unverifiable` answer is presented as approved. Items needing changes return to the relevant prompt and repeat its gate. Only after review can the course-grouped revision pack be marked final and approved, as required by `01_Problem_Canvas/Workflow_Map.md`.

## Handoff summary

| Handoff | Payload passed forward |
|---|---|
| Original notes/catalogue → P01 | Course/topic/outcomes plus original source sections and line IDs |
| P01 → P02 | Summary JSON plus the original notes and full course outcomes |
| P02 → P05 | Question JSON, provisional outcome IDs, and source references |
| P05 → P03 | Accepted question, verified outcome ID, alignment reason, and original evidence |
| P03 → P04 | Question and outcome IDs, proposed answer, and the original source sections |
| P04 → Human review | Answer, claim checks, evidence, and one of the four verdicts |
| Human review → Final approval | Only corrected, evidence-checked, outcome-mapped items |
