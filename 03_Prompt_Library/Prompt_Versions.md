# Prompt Versions

The table records the V1 templates and three evidence-driven iterations: P03 V1→V2, P04 V1→V2, and P03 V2→V3. Results are limited to the executed cases listed; no broad improvement claim is made.

| Prompt ID | Version | Purpose | Changes | Test status |
|---|---|---|---|---|
| P01 | V1 | Summarise a lesson topic with source evidence and relevant outcomes. | Initial reusable template with six required building blocks and a Topic Summary JSON contract. | EXECUTED for three selected topics; outputs reviewed against notes and condensed into the revision pack; full JSON transcript not retained |
| P02 | V1 | Generate beginner practice questions from approved notes and outcomes. | Initial reusable template requiring outcome mapping and note-supported source references. | Included in grouped NotebookLM requests; no isolated P02 quality result recorded |
| P03 | V1 | Produce a model answer aligned to a question and outcome. | Initial reusable template requiring note-based reasoning and source references. | Grouped run produced VC-14 and VC-17 contradictions; independent review FAIL |
| P04 | V1 | Verify answer claims against original source notes. | Initial reusable template with four verdicts and claim-level evidence checks. | Prior reviewed Q04 record: historical Partly Correct, corrected answer Correct; grouped VC-22 negative check returned expected verdicts |
| P05 | V1 | Map every generated question to an outcome and report uncovered outcomes. | Initial reusable template requiring a mapping record and gap reporting. | Grouped VC-13 rejected the proposed incorrect outcome mapping |
| P03 | V2 | Generate a model answer with consistent runnable code. | Iteration 1 adds value preservation, line-by-line tracing, index bounds, and code/result consistency after VC-14/VC-17 failures. | EXECUTED; FAIL on both retests: changed supplied inputs again and gave contradictory traces |
| P03 | V3 | Generate answers while preserving exact case inputs and reconciling code with trace. | Iteration 3 clarifies that question values are immutable, source examples cannot replace them, and exact starting values/operation trace/final result must agree. After VC-17's unsupported rationale, it also prohibits importing theory absent from notes. | VC-14 P03/P04 Correct; VC-17 first P03 answer Partly Correct due unsupported rationale; corrected answer P03/P04 Correct |
| P04 | V2 | Verify claims, code examples, and type semantics against source lines. | Iteration 2 adds explicit string-versus-integer-literal checks and code/input/output consistency. | EXECUTED; historical `int(8)` Partly Correct and corrected `int("8")` Correct; run R01 corrected answer Correct |

## Documented improvement iterations

### Iteration 1 — P03 V1 to P03 V2

- **Evidence:** VC-14 used a different list from the supplied `[7, 8]`, attempted index 3 on a two-item list, and contradicted its own explanation. VC-17 used `[4, 6, 7]` in code but summed `[4, 6, 10]` in its explanation.
- **Change:** P03 V2 requires preserving exact supplied values, tracing each statement, checking indexes against collection length, and reconciling code with stated outputs before returning the answer.
- **Old/new comparison test:** Reused the exact VC-14 and VC-17 inputs. V1 grouped observations and V2 retests are recorded. V2 again changed `[7, 8]` to `[1, 2]`, used out-of-range index 3, and reported Correct; for VC-17 it used `[5, 8, 9]` in code but traced `[4, 6, 10]` and returned 20. V2 did not resolve the observed weakness; no improvement is claimed.

### Iteration 2 — P04 V1 to P04 V2

- **Evidence:** The prior reviewed Q04 answer used `int(8)` as an example of converting string input; the notes show `int("8")`. Its historical verdict was Partly Correct.
- **Change:** P04 V2 checks example type semantics explicitly and requires checking whether code, supplied input, and claimed result agree.
- **Old/new comparison test:** The V2 run checked the historical `int(8)` and corrected `int("8")` answers against PY101-S05 lines 0035–0037. It returned Partly Correct and Correct respectively, matching the reviewed P04 V1 records. R01 independently returned Correct for the corrected answer. This small evidence set shows matching verdicts; it does not establish a general improvement.

### Iteration 3 — P03 V2 to P03 V3

- **Evidence:** P03 V2 repeated the same class of failure: VC-14's code changed `[7,8]` to `[1,2]` and assigned index 3, while its prose described the supplied values; VC-17's code used `[5,8,9]` while its trace summed `[4,6,10]`. The test questions themselves supply exact values and the source references and outcome mappings are valid.
- **Change:** P03 V3 explicitly makes question values immutable, states that lesson examples cannot substitute values, and requires the answer to report and reconcile exact initial values, operation trace, and final result. The original V1 and V2 prompts and failed results remain intact.
- **Old/new comparison test:** VC-14 P03 V3 preserved `[7,8]`, used valid index 1, and traced the final list `[10,9]`; P04 V2 returned Correct. VC-17's first P03 V3 output used the correct list/code/total but asserted an unsupported “neutral identity element” rationale; P04 V2 returned Partly Correct. The follow-up tightened V3 to use only the note-supported rationale, and the corrected NotebookLM answer cited PY103-S05 line 0030 and PY103-S06 line 0038; P04 V2 returned Correct. The initial Partly Correct result remains recorded. These case-specific results do not establish general prompt improvement.

Full V1 templates are in `Prompt_Library.md`. Output field definitions and examples are in `JSON_Output_Contracts.md`. Sample inputs and expected outputs are in `Prompt_Samples.md`.
