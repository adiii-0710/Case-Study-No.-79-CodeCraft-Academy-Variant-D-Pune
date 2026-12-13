# Validation Execution Log — P04 Regression Checks

## Scope

This log records the six previously reviewed P04 verification results for Q-PY101-01 through Q-PY101-06. These are regression checks against existing approved question and answer records, not six newly generated answers. The approved P03 answer wording was consolidated in conversation and was not retained as verbatim NotebookLM JSON. Claim-check summaries below condense the reviewed findings and source notes; they are not verbatim claim-check payloads.

All six statuses are recorded as **EXECUTED** based on the reviewed results supplied in conversation. No execution times were supplied, so none are recorded.

## Results

| Test ID | Question ID | Actual verdict | Claim-check summary | Source references | Execution status |
|---|---|---|---|---|---|
| VC-01 | Q-PY101-01 | Correct | The numeric values are identified as `int` and `float`, the text and Boolean values as `str` and `bool`, and `type(value)` is supported as the type-reporting expression. | `PY101-S02`, lines 0011–0017 | EXECUTED; execution time not recorded |
| VC-02 | Q-PY101-02 | Correct | `input("Price: ")` returns a string, `float(text)` converts valid decimal text to a float, and the price-input example supports the conversion pattern. | `PY101-S05`, lines 0035–0039 | EXECUTED; execution time not recorded |
| VC-03 | Q-PY101-03 | Correct | The notes support Python case sensitivity and the recommendation to use descriptive variable names. | `PY101-S02`, lines 0015–0018 | EXECUTED; execution time not recorded |
| VC-04 | Q-PY101-04 | Corrected answer: Correct. Historical `int(8)` answer: Partly Correct. | The corrected `int("8")` example demonstrates conversion of string input. The earlier `int(8)` example did not demonstrate string-input conversion and was marked Partly Correct. | `PY101-S05`, lines 0035–0037 | EXECUTED; both prior verdicts recorded; execution time not recorded |
| VC-05 | Q-PY101-05 | Correct | `PY101-S05` supports the input string, float conversion, and price example. `PY101-S02` line 0013 supports assigning the converted value to the variable `price`. | `PY101-S02`, line 0013; `PY101-S05`, lines 0035–0039 | EXECUTED; execution time not recorded |
| VC-06 | Q-PY101-06 | Correct | All five material claims were checked and supported: input returns a string, `float()` converts it, multiplying by 1.1 calculates a 10% increase, and the f-string displays two decimal places. | `PY101-S05`, lines 0035–0040; `PY101-S06`, lines 0041–0045 | EXECUTED; execution time not recorded |

## Q04 correction history

- **Historical answer:** Used `int(8)` rather than demonstrating conversion of string input with `int("8")`. Prior verdict: **Partly Correct**.
- **Corrected answer:** Uses `int("8")`, supported by `PY101-S05`, lines 0035–0037. Prior verdict: **Correct**.

The historical result is retained alongside the corrected result. No additional tests, execution times, or verbatim NotebookLM JSON claim-check payloads are available in the recorded conversation.

## Prompt improvement retests and reliability

**Execution date:** 14 December 2026 (Asia/Kolkata). **Tool:** Existing Gemini Notebook notebook with the seven approved course sources.

| Run | Prompt/version | Input | Actual output and evidence | Verdict/status |
|---|---|---|---|---|
| PI1-VC14 | P03 V2 | `scores=[7,8]`; set index 1 to 10; append 9; remove 7 | Output code changed input to `[1, 2]`, assigned index 3, then attempted removal of 7. Its trace described the supplied `[7,8]` instead. Cited PY103-S01 0001–0007 and PY103-S02 0008–0014. | FAIL; same input/code mismatch and out-of-range index persisted |
| PI1-VC17 | P03 V2 | Sum exactly `[4,6,10]` with an accumulator | Code iterated `[5, 8, 9]`; trace instead added 4, 6, and 10 and reported 20. Cited PY103-S05 0029–0033 and PY103-S06 0034–0038. | FAIL; code/trace mismatch persisted |
| PI2-Q04-A | P04 V2 | Historical statement with `int(8)` | Claim 1 about `input()` supported by PY101-S05 line 0035; conversion claim unsupported as stated; note example `int("8")` at lines 0036–0037. | Partly Correct; matches historical reviewed verdict |
| PI2-Q04-B | P04 V2 | Corrected statement with `int("8")` | Both claims supported by PY101-S05 lines 0035–0037. | Correct; matches corrected reviewed verdict |
| R01 | P04 V2 | Repeat corrected Q04 claim check | Both claims supported by PY101-S05 lines 0035–0037. | EXECUTED; Correct |

### Ten-run reliability suite

Ten separate P04 V2 requests (R01–R08, R9, R10) were submitted with the same fixed Q04 corrected-answer input to the same notebook conversation on 14 December 2026. Each returned `Correct`, checked both material claims, and cited `PY101-S05` lines 0035–0037. No inconsistencies were observed in these ten responses, and no response times were recorded. Because the conversation context was shared, these are repeated requests, not ten independent fresh-context trials; the result is limited and must not be generalized as a broad reliability estimate. Per-run summaries are recorded in `Reliability_Run_Sheet.md`.

## Additional synthetic cases VC-07–VC-30

**Execution date:** 14 December 2026 (Asia/Kolkata). **Tool:** Existing CodeCraft Academy notebook in Gemini Notebook (formerly NotebookLM). Six course-grouped prompts were submitted. Each included individual case IDs, synthetic inputs, outcomes, and source ranges. The notebook showed the catalogue and six course sources and linked citations to those source files. No response times were recorded. Exact prompts are in `NotebookLM_Test_Prompts.md`.

| Test ID | Actual result | Independent status | Evidence/reviewer summary |
|---|---|---|---|
| VC-07 | Correct | PASS | Three labeled values and two-decimal f-string; PY101-S01 0002–0006, PY101-S06 0041–0044. |
| VC-08 | Correct | PASS | Results 18, 2, True; PY101-S03 0019–0025, PY101-S04 0027–0033. |
| VC-09 | Classification pass for score 73 | PASS logic; syntax NOT VERIFIED | PY102-S02 0008–0014. Captured code-block line breaks were flattened. |
| VC-10 | Correct, four iterations | PASS | PY102-S04 0021–0027. |
| VC-11 | Correct trace, prints 1–3 then stops | PASS logic; syntax NOT VERIFIED | PY102-S05 0028–0033. Captured code-block line breaks were flattened. |
| VC-12 | Correct break/continue behavior | PASS | PY102-S06 0034–0038. |
| VC-13 | Proposed CO1 rejected; CO2 selected | PASS — expected negative result | Catalogue and PY102-S04 0021–0027. |
| VC-14 | NotebookLM self-labeled Correct | FAIL | Code changed [7,8] to [1,2], used index 3, and contradicted the explanation. PY103-S01 0001–0007; PY103-S02 0008–0014. |
| VC-15 | Correct list/tuple/set properties | PASS | PY103-S03 0015–0021; PY103-S07 0039–0043. |
| VC-16 | Correct dictionary retrieval/update | PASS | PY103-S04 0022–0028. |
| VC-17 | NotebookLM self-labeled Correct | FAIL | Code used [4,6,7], while the explanation summed 4+6+10 and reported 20. PY103-S05 0029–0033; PY103-S06 0034–0038. |
| VC-18 | Correct two-parameter result 15 | PASS | PY104-S02 0007–0012. |
| VC-19 | Correct return/print distinction | PASS | PY104-S03 0013–0018. |
| VC-20 | Correct default and keyword argument calls | PASS | PY104-S04 0019–0024. |
| VC-21 | Correct local-name and return explanation | PASS | PY104-S05 0025–0030; PY104-S07 0036–0040. |
| VC-22 | A Wrong; B Unverifiable | PASS — expected negative results | PY104-S03 0013–0018; invalid PY104-S99 is absent. |
| VC-23 | Correct initialized class and two instances | PASS | PY105-S01 0001–0006; PY105-S02 0007–0013. |
| VC-24 | Correct instance method/state trace | PASS | PY105-S03 0014–0019. |
| VC-25 | Correct class/instance attribute distinction | PASS | PY105-S04 0020–0024. |
| VC-26 | Correct encapsulation/inheritance explanation | PASS | PY105-S05 0025–0030; PY105-S06 0031–0036. |
| VC-27 | Correct context-manager read/newline handling | PASS | PY106-S02 0007–0013. |
| VC-28 | Correct write/append behavior | PASS | PY106-S01 0001–0006; PY106-S03 0014–0019. |
| VC-29 | Correct targeted exception distinction | PASS | PY106-S04 0020–0024; PY106-S05 0025–0030. |
| VC-30 | Correct finally/error-message explanation | PASS | PY106-S05 0025–0030; PY106-S06 0031–0035; PY106-S07 0036–0041. |

**Initial-batch aggregate:** 24 new inputs executed; 22 passed independent review and 2 failed. VC-13 and VC-22 passed their deliberate negative checks. VC-09 and VC-11 passed on logic; syntax was not verified. VC-01–VC-06 remain earlier reviewed regression records and were not rerun. Subsequent P03 V3/P04 V2 retests accepted corrected answers for VC-14 and VC-17; the original failures and VC-17 intermediate Partly Correct result remain recorded. No execution times or teacher approval are claimed.


## VC-14 and VC-17 failure resolution retests — 14 December 2026

Tool: existing CodeCraft Academy notebook (NotebookLM/Gemini Notebook UI) with the master catalogue and six course notes loaded. P03 V3 generated the answers; P04 V2 independently checked each exact output against the cited original notes. These are retests of the existing cases, not new test IDs. The original failures remain recorded above. No execution times were captured.

| Test | Stage/run | Actual result | Independent claim checks and evidence | Status |
|---|---|---|---|---|
| VC-14 | P03 V3 retest | Code used the exact `[7, 8]`, changed index 1 to 10, appended 9, removed 7, and printed `[10, 9]`; full JSON is preserved in the Validation Case Matrix. | P04 checked list/index/update behavior against PY103-S01 0001–0007 and append/remove against PY103-S02 0008–0014; trace and final list agree; CO1/source mapping valid. | P04 **Correct**; EXECUTED |
| VC-17 | First P03 V3 retest | Code used `[4, 6, 10]`, accumulated 20, and traced the arithmetic correctly, but added “neutral identity element” and “no prior value distorts” rationale. Full JSON is preserved in the Validation Case Matrix. | P04 supported code, exact values, trace, total, CO4, and citations; did not find the mathematical rationale in PY103-S05 0029–0033 or PY103-S06 0034–0038. | P04 **Partly Correct**; EXECUTED; correction required |
| VC-17 | P03 V3 correction retest | The answer retained `[4, 6, 10]`, code, and total 20; explanation was restricted to source demonstrations. Full JSON is preserved in the Validation Case Matrix. | P04 checked initialization against PY103-S05 line 0030 and accumulator task choice against PY103-S06 line 0038; exact accumulation trace, CO4, and source mapping supported. | P04 **Correct**; EXECUTED |

### Root-cause classification

- **VC-14:** P03 generation weakness (changed supplied input and produced an invalid index/contradictory trace), with a P04 weakness in the original self-verification that accepted it. Question ambiguity, unsupported source reference, and CO mapping were not the cause.
- **VC-17:** Initial P03 generation weakness (code and trace used different lists), then a separate unsupported-claim defect in the first V3 retry. P04 claim-level verification identified the unsupported rationale as Partly Correct. Question, valid outcome, and source ranges were not the cause.
- **Resolution:** VC-14 is accepted only on the P03 V3 output independently checked Correct. VC-17 is accepted only on the corrected P03 V3 output independently checked Correct; the preceding Partly Correct output remains preserved and is not accepted evidence.
