# P03/P04 Recovery Draft — Python Fundamentals

**Course:** Python Fundamentals (`CCA-PY-101`)

This draft consolidates the information available in the project and the previously reviewed results supplied in conversation. It is a recovery record, not a reproduction of six original NotebookLM records. The examples in `03_Prompt_Library/Prompt_Samples.md` are explicitly illustrative, not test results. Reconstructed or example wording below is identified as such; missing original wording and verification details are not inferred.

## Q-PY101-01

- **Question:** Available illustrative project wording: “What type is 2.5, and which expression can report the type of a value?” (`03_Prompt_Library/Prompt_Samples.md`, P02 example). This is not confirmed as the exact original NotebookLM question.
- **P03 model answer:** Unavailable. No original answer was found. No answer has been reconstructed.
- **Course outcome:** `CCA-PY-101-CO2`.
- **Sources:** `PY101-S02`, lines 0011–0017 (previously reviewed reference).
- **P04 verdict:** **Correct** (previously reviewed result supplied in conversation).
- **P04 claim checks and explanation:** Unavailable. No original P04 claim-check record or explanation was found.
- **Recovery status:** Partial. Illustrative question wording, outcome, source range, and verdict are available; original P03 answer and detailed P04 record are missing.

## Q-PY101-02

- **Question:** The P02 example gives: “What type of value does input("Price: ") return, and which conversion in the notes would make entered decimal price text numeric?” The P03 example instead says: “What type does `input` return, and how can entered decimal price text be converted?” Both are project examples, not confirmed exact original NotebookLM wording.
- **P03 model answer:** An illustrative answer appears in `03_Prompt_Library/Prompt_Samples.md`: “input returns a string. Convert valid decimal price text with float(text), for example price = float(input("Price: " )).” It is not confirmed as the original NotebookLM answer.
- **Course outcome:** `CCA-PY-101-CO2` (previously reviewed result supplied in conversation).
- **Sources:** `PY101-S02`, lines 0013–0014 (previously reviewed reference).
- **P04 verdict:** **Correct** (previously reviewed result supplied in conversation).
- **P04 claim checks and explanation:** The project contains an illustrative Q02 verification example tied to `PY101-S05`, lines 0035–0040. It is not the previously reviewed Q02 record and does not match the supplied Q02 source reference. The original Q02 claim checks and explanation are unavailable.
- **Recovery status:** Partial. Project examples provide question and model-answer wording, but not confirmed original wording. The supplied outcome, source range, and verdict are available; the actual P04 record is missing.

## Q-PY101-03

- **Question:** Unavailable. No question text for Q03 was found in the project or available conversation context.
- **P03 model answer:** Unavailable. No original answer was found; none has been reconstructed.
- **Course outcome:** `CCA-PY-101-CO2` (previously reviewed result supplied in conversation).
- **Sources:** `PY101-S02`, lines 0015–0018 (previously reviewed reference).
- **P04 verdict:** **Correct** (previously reviewed result supplied in conversation).
- **P04 claim checks and explanation:** Unavailable.
- **Recovery status:** Partial. Outcome, source range, and verdict are available; question, answer, and detailed P04 record are missing.

## Q-PY101-04

- **Question:** Unavailable. No question text for Q04 was found in the project or available conversation context.
- **P03 model answer:** The complete answer is unavailable. The previously reviewed finding says the generated example used `int(8)`; this fragment is not the complete original answer.
- **Course outcome:** `CCA-PY-101-CO4` (previously reviewed result supplied in conversation).
- **Sources:** `PY101-S05`, lines 0035–0037 (previously reviewed reference). The lesson material at lines 0036–0037 demonstrates `int(text)` and the example `int("8")`.
- **P04 verdict:** **Partly Correct** (previously reviewed result supplied in conversation).
- **Known issue:** The generated example used `int(8)`, while the notes demonstrate `int("8")`. The supplied finding is that `int(8)` does not demonstrate converting string input; the string example is `int("8")`.
- **Other P04 claim checks and explanation:** Unavailable. The known issue above is the only recovered finding; the original claim-check record and full explanation were not found.
- **Recovery status:** Partial. Outcome, source range, verdict, and issue are available; exact question, complete answer, and detailed P04 record are missing.

## Q-PY101-05

- **Question:** Unavailable. No question text for Q05 was found in the project or available conversation context.
- **P03 model answer:** Unavailable. No original answer was found; none has been reconstructed.
- **Course outcome:** `CCA-PY-101-CO4` (previously reviewed result supplied in conversation).
- **Sources:** `PY101-S05`, lines 0035–0039 (previously reviewed reference).
- **P04 verdict:** **Correct** (previously reviewed result supplied in conversation).
- **P04 claim checks and explanation:** Unavailable.
- **Recovery status:** Partial. Outcome, source range, and verdict are available; question, answer, and detailed P04 record are missing.

## Q-PY101-06

- **Question:** Unavailable. No question text for Q06 was found in the project or available conversation context.
- **P03 model answer:** Unavailable. No original answer was found; none has been reconstructed.
- **Course outcome:** `CCA-PY-101-CO4` (previously reviewed result supplied in conversation).
- **Sources:** `PY101-S05`, lines 0035–0040, and `PY101-S06`, lines 0041–0045 (previously reviewed references).
- **P04 verdict:** **Correct** (previously reviewed result supplied in conversation).
- **P04 claim checks and explanation:** Unavailable.
- **Recovery status:** Partial. Outcome, source ranges, and verdict are available; question, answer, and detailed P04 record are missing.

## Completeness checklist

- [x] Six question IDs are listed.
- [x] Previously reviewed outcome IDs, source references, and verdicts are recorded for Q01–Q06.
- [x] Q04's `int(8)` versus `int("8")` issue is recorded.
- [x] Available Q01/Q02 project examples are identified as illustrative, not confirmed original NotebookLM outputs.
- [ ] Exact original question wording is recovered for all six questions.
- [ ] Original P03 model answers are recovered for all six questions.
- [ ] Original P04 claim checks, detailed findings, and explanations are recovered for all six questions.
- [ ] The P04 source references in the original records are recovered for all six questions.

The audit workbook and `Revision_Pack.md` have not been updated as part of this recovery draft.
