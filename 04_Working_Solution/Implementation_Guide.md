# Implementation Guide — Revision Pack Workflow

This guide uses only the selected fictional course notes, the existing prompt templates, and the workbook/revision-pack files in this project. AI outputs remain drafts until they have been checked against the original notes and approved by a teacher.

## 1. Add selected course notes to NotebookLM

Create a private notebook for this revision exercise. Add these three existing Markdown files as sources:

- `02_Course_Materials/01_Python_Fundamentals.md`
- `02_Course_Materials/04_Python_Functions.md`
- `02_Course_Materials/06_Python_File_Handling_and_Exceptions.md`

Confirm all three sources finish importing. Keep the course catalogue in `02_Course_Materials/00_Master_Course_Catalogue.md` available when checking course IDs and outcome wording. The catalogue may be added as a reference source if needed. Do not edit the uploaded source notes during the run.

## 2. Use the existing prompt library

Open `03_Prompt_Library/Prompt_Library.md` and select P01–P05. Replace the `{{placeholders}}` with one selected course, topic, outcomes, original note sections, and (where applicable) question or answer. Use the structures in `03_Prompt_Library/JSON_Output_Contracts.md`. Use the sample patterns in `03_Prompt_Library/Prompt_Samples.md` only as format examples; do not treat them as completed outputs for this run.

Use the stable note section ID and numbered line references when selecting excerpts. Outcome IDs in the catalogue are labeled CO1–CO4 within each course; use the complete form `CCA-PY-###-CO#` in generated records, such as `CCA-PY-101-CO4`.

## 3. Generate revision summaries

For each selected topic, run P01 against the original note sections and applicable course outcomes. Ask for the Topic Summary JSON. Check every summary point and source line against the original Markdown file. Put only the prompt output into the matching summary placeholder in `04_Working_Solution/Revision_Pack.md` after this check. If a point or citation is unsupported, rerun P01 or leave it out.

## 4. Generate practice questions

Run P02 with the original notes, the checked P01 summary, and all relevant course outcomes. Require a question ID, outcome ID, difficulty, expected-answer outline, and supporting source IDs/line ranges for each question. Questions must be answerable from the original source. Keep unsupported or unmapped drafts out of the accepted set.

## 5. Map each question to an outcome

Before generating answers, run P05 on the P02 question set, catalogue outcomes, and relevant source notes. Check that every accepted question has at least one valid course outcome ID and evidence supporting the alignment. Review `uncovered_outcome_ids` and add or revise questions with P02 until the intended outcomes are covered. Do not assign a made-up outcome ID to force a mapping.

## 6. Generate model answers

For each question that passed P05, run P03 with the question, verified outcome mapping, and original note sections. Keep the question ID and course outcome ID unchanged. Require a concise answer, short reasoning, and supporting source IDs/numbered lines. Store the result in the corresponding model-answer placeholder; it remains a draft pending P04.

## 7. Verify answers against original notes

Run P04 for each question and model answer using the original uploaded note as the source of truth. Check each material claim against the cited lines. Record exactly one verdict per answer: **Correct**, **Partly Correct**, **Wrong**, or **Unverifiable**. A source citation from NotebookLM is a way to inspect the note; also record the note's stable section ID and numbered lines in the audit workbook.

If a response is Partly Correct or Wrong, revise it with P03 and repeat P04. If it is Unverifiable, do not present it as a supported model answer. If an issue comes from a question or mapping, return to P02/P05. Never mark an untested result as verified.

## 8. Capture source references and record the audit

Copy source IDs exactly, for example `PY104-S03`, and use the four-digit numbered lines printed in the note, not the Markdown file's physical line number. For a multi-line citation, record an inclusive range, such as `0013–0018`. Keep citations close to the claim they support.

In `04_Working_Solution/Verification_Audit.xlsx`, add one row per test/question case. Fill the question ID, course, topic, full outcome ID, generated question, AI answer, original source ID, numbered line or range, and selected verdict. Use Reviewer comments for the evidence check, correction needed, or teacher decision. Keep a row blank until that test is actually run. Do not use an empty verdict or placeholder to imply verification.

## 9. Obtain teacher approval

Give the completed revision pack and audit workbook to the teacher for review. The teacher checks that all selected outcomes have mapped questions, verifies cited source lines and verdicts, and resolves or excludes Wrong and Unverifiable material. Record reviewer comments and the teacher's approval in the designated review area of the pack. Only the teacher may mark the revision pack approved. Until that review is complete, retain pending labels and do not describe the pack as final or validated.
