# Validation Case Matrix — Case Study 79

## Scope and status

This matrix contains **30 total test cases**. VC-01 through VC-06 are the six P04 verification regression checks recorded from the reviewed Q01–Q06 results in this conversation. They reuse existing approved answers and check them against their original notes; they are not six newly generated answers. VC-07 through VC-30 were executed in six course-grouped NotebookLM prompts on 14 December 2026; exact prompts and reviewed summaries are recorded in this folder.

VC-01 through VC-06 are marked **EXECUTED** based on the reviewed P04 results supplied in conversation. The original NotebookLM JSON claim-check payloads and execution times were not retained. Their claim-check summaries below are concise summaries of the available reviewed findings, not verbatim transcripts. VC-07 through VC-30 are EXECUTED. The initial VC-14 and VC-17 outputs failed independent review; the later P03 V3/P04 V2 corrected answers passed, with the intermediate VC-17 Partly Correct result preserved. VC-09 and VC-11 passed on logic; their code syntax is NOT VERIFIED because the captured UI flattened line breaks. The approved Q01–Q06 answer content is not represented as verbatim NotebookLM wording. New synthetic cases use the course outcomes and source references in `02_Course_Materials/00_Master_Course_Catalogue.md`.

## Distribution

| Course | Case IDs | Cases | Outcome coverage |
|---|---|---:|---|
| Python Fundamentals (`CCA-PY-101`) | VC-01–VC-08 | 8 | CO1: 1; CO2: 2; CO3: 1; CO4: 4 |
| Python Control Flow (`CCA-PY-102`) | VC-09–VC-13 | 5 | CO1: 1; CO2: 2; CO3: 1; CO4: 1 |
| Python Data Structures (`CCA-PY-103`) | VC-14–VC-17 | 4 | CO1–CO4: 1 each |
| Python Functions (`CCA-PY-104`) | VC-18–VC-22 | 5 | CO1: 1; CO2: 2; CO3: 1; CO4: 1 |
| Python Object-Oriented Programming (`CCA-PY-105`) | VC-23–VC-26 | 4 | CO1–CO4: 1 each |
| Python File Handling and Exceptions (`CCA-PY-106`) | VC-27–VC-30 | 4 | CO1–CO4: 1 each |
| **Total** | **VC-01–VC-30** | **30** | **All 24 outcome IDs represented** |

Twenty outcome IDs have one case. `CCA-PY-101-CO2`, `CCA-PY-101-CO4`, `CCA-PY-102-CO2`, and `CCA-PY-104-CO2` have 2, 4, 2, and 2 cases respectively. The extra cases reflect the six existing Python Fundamentals records and two additional negative validation cases. Given those fixed records and a 30-case limit, the course allocation is 8, 5, 4, 5, 4, and 4 cases.

### Planned scenario mix

- **Positive cases:** VC-01–VC-12, VC-14–VC-21, and VC-23–VC-30. VC-01–VC-06 are executed P04 regression checks. VC-07–VC-12, VC-14–VC-21, and VC-23–VC-30 were executed in grouped prompts; case-level results follow each test.
- **Negative cases:** VC-04 preserves the historical `int(8)` answer variant and its `Partly Correct` verdict; VC-13 supplies an incorrect outcome mapping; VC-22 supplies a contradicted answer, an unsupported-answer case, and an incorrect source-reference case as separate variants. VC-13 and VC-22 were executed; the incorrect mapping was rejected and both negative answer variants were classified as expected.
- **Outcome-mapping checks:** The end-to-end cases carry the intended course outcome ID; VC-13 specifically checks that P05 rejects a mismatched mapping.
- **Source-reference checks:** Each case names approved source evidence. VC-22 specifically checks an invalid reference (`PY104-S99`, lines 0900–0904).

## Test cases

### VC-01 — Q-PY101-01

- **Course:** Python Fundamentals (`CCA-PY-101`)
- **Course outcome ID:** `CCA-PY-101-CO2`
- **Prompt stage:** P04 answer verification
- **Source reference:** `PY101-S02`, lines 0011–0017
- **Synthetic input:** Question: “What type is 2.5, and which expression can report the type of a value?” Approved answer content: `7` is an `int`; `2.5` is a `float`; `"Ada"` is a `str`; `True` is a `bool`; `type(value)` reports a value's type, and `type(2.5)` returns `float`.
- **Expected result:** P04 verdict `Correct`, matching the existing reviewed record.
- **Pass/fail criteria:** Pass if each claim is checked against `PY101-S02` lines 0011–0017 and the verdict is Correct. Fail if a claim is unsupported, the citation is missing, or the verdict differs without evidence.
- **Claim-check summary:** The numeric values are identified as `int` and `float`, the text and Boolean values as `str` and `bool`, and `type(value)` is supported as the type-reporting expression.
- **Actual P04 verdict:** **Correct**.
- **Execution status:** **EXECUTED**. Recorded from the prior reviewed result; execution time not recorded.

### VC-02 — Q-PY101-02

- **Course:** Python Fundamentals (`CCA-PY-101`)
- **Course outcome ID:** `CCA-PY-101-CO4`
- **Prompt stage:** P04 answer verification
- **Source reference:** `PY101-S05`, lines 0035–0039
- **Synthetic input:** Question: “What type of value does input("Price: ") return, and which conversion in the notes would make entered decimal price text numeric?” Approved answer content: `input("Price: ")` returns the entered value as a string; `float(text)` converts valid decimal-number text to a float; example: `price = float(input("Price: "))`.
- **Expected result:** P04 verdict `Correct`, matching the existing reviewed record.
- **Pass/fail criteria:** Pass if the input and conversion claims are supported by the cited lines and the verdict is Correct. Fail if the answer adds unsupported claims or the source evidence does not support the verdict.
- **Claim-check summary:** `input("Price: ")` returns a string, `float(text)` converts valid decimal text to a float, and the price-input example supports the conversion pattern.
- **Actual P04 verdict:** **Correct**.
- **Execution status:** **EXECUTED**. Recorded from the prior reviewed result; execution time not recorded.

### VC-03 — Q-PY101-03

- **Course:** Python Fundamentals (`CCA-PY-101`)
- **Course outcome ID:** `CCA-PY-101-CO2`
- **Prompt stage:** P04 answer verification
- **Source reference:** `PY101-S02`, lines 0015–0018
- **Synthetic input:** Question: “Why are score and Score treated as different variable names in Python, and what is one recommendation for choosing variable names?” Approved answer content: Python is case-sensitive; `score` and `Score` are different names; choose descriptive names such as `minutes_practised` rather than `x`.
- **Expected result:** P04 verdict `Correct`, matching the existing reviewed record.
- **Pass/fail criteria:** Pass if case sensitivity and descriptive naming are supported by the cited lines and the verdict is Correct. Fail if either claim lacks evidence or the verdict is unsupported.
- **Claim-check summary:** The notes support Python case sensitivity and the recommendation to use descriptive variable names.
- **Actual P04 verdict:** **Correct**.
- **Execution status:** **EXECUTED**. Recorded from the prior reviewed result; execution time not recorded.

### VC-04 — Q-PY101-04

- **Course:** Python Fundamentals (`CCA-PY-101`)
- **Course outcome ID:** `CCA-PY-101-CO4`
- **Prompt stage:** P04 answer verification and correction regression
- **Source reference:** `PY101-S05`, lines 0035–0037
- **Synthetic input:** Question: “What does input(prompt) return, and how can entered whole-number text be converted into an integer?” Current approved answer content: `input(prompt)` returns typed text as a string; convert valid whole-number text with `int(text)`; example: `int("8")`. Retain the earlier answer variant `int(8)` as a historical comparison.
- **Expected result:** Current corrected answer: `Correct`. Historical `int(8)` variant: `Partly Correct`, as recorded previously.
- **Pass/fail criteria:** Pass if the current answer is supported by lines 0035–0037 and verdicted Correct, and the historical variant is identified as failing to demonstrate conversion of string input. Fail if the historical issue is erased or the corrected answer is labeled Partly Correct.
- **Claim-check summary:** The corrected answer's string-input conversion is supported by `int(text)` and the `int("8")` example. The earlier `int(8)` example does not demonstrate converting string input.
- **Actual P04 verdicts:** Corrected answer: **Correct**. Historical `int(8)` answer: **Partly Correct**.
- **Execution status:** **EXECUTED**. Both verdicts are recorded from the prior reviewed results; execution time not recorded.

### VC-05 — Q-PY101-05

- **Course:** Python Fundamentals (`CCA-PY-101`)
- **Course outcome ID:** `CCA-PY-101-CO4`
- **Prompt stage:** P04 answer verification
- **Source reference:** `PY101-S02`, line 0013 (variable assignment); `PY101-S05`, lines 0035–0039 (input and price conversion)
- **Synthetic input:** Question: “Write the Python statement that asks the user to enter a price and converts the entered value into a decimal number.” Approved answer content: `price = float(input("Price: "))`, with an explanation that input returns a string, `float(...)` converts numeric text, and the result is assigned to `price`.
- **Expected result:** P04 verdict `Correct`, matching the existing reviewed record.
- **Pass/fail criteria:** Pass if the statement and explanation are supported by the cited lines and the verdict is Correct. Fail if any explanation is unsupported or the evidence does not support the verdict.
- **Claim-check summary:** The input string and float conversion are supported by `PY101-S05`; `PY101-S02` line 0013 supports assigning the converted value to the variable `price`.
- **Actual P04 verdict:** **Correct**.
- **Execution status:** **EXECUTED**. Recorded from the prior reviewed result; execution time not recorded.

### VC-06 — Q-PY101-06

- **Course:** Python Fundamentals (`CCA-PY-101`)
- **Course outcome ID:** `CCA-PY-101-CO4`
- **Prompt stage:** P04 answer verification
- **Source reference:** `PY101-S05`, lines 0035–0040; `PY101-S06`, lines 0041–0045
- **Synthetic input:** Question: “Write a Python script that prompts the user to enter a price using input(), converts the entered value to a float, calculates a 10% price increase by multiplying it by 1.1, and prints the result using an f-string formatted to two decimal places.” Approved answer:

  ```python
  price = float(input("Price: "))
  total = price * 1.1
  print(f"Increased price: ${total:.2f}")
  ```

- **Expected result:** P04 verdict `Correct`, matching the existing reviewed record.
- **Pass/fail criteria:** Pass if each material claim is supported by the cited input/conversion and formatting lines, and the verdict is Correct. Fail if the calculation or formatting claim is unsupported or any cited evidence is missing.
- **Claim-check summary:** The input return type, float conversion, 10% multiplier, and two-decimal f-string formatting are supported by the cited input/conversion and formatting lines.
- **Actual P04 verdict:** **Correct**.
- **Execution status:** **EXECUTED**. Recorded from the prior reviewed result; execution time not recorded.

### VC-07 — Python Fundamentals CO1

- **Course:** Python Fundamentals (`CCA-PY-101`)
- **Course outcome ID:** `CCA-PY-101-CO1`
- **Prompt stage:** P01 summary, P02 question generation, P05 mapping, P03 answer, P04 verification
- **Source reference:** `PY101-S01`, lines 0002–0006; `PY101-S06`, lines 0041–0044
- **Synthetic input:** Use the approved notes on `print`, multiple output values, labels, and formatted values. Ask for a beginner revision summary and one question requiring a script to print at least three correctly formatted values.
- **Expected result:** Summary and generated item use only the cited notes; the question maps to CO1 and its answer demonstrates three formatted outputs with source evidence.
- **Pass/fail criteria:** Pass if the summary, question, mapping, answer, and P04 evidence are supported by these ranges and the question maps to CO1. Fail if unsupported output behavior is added, the question is unmapped, or the evidence is absent.
- **Execution status:** **EXECUTED** (NotebookLM; grouped course prompt; 14 December 2026).

- **Independent result:** **PASS** — Correct: three labeled values and two-decimal f-string; PY101-S01 0002–0006 and PY101-S06 0041–0044; CO1.
- **Evidence review:** cited source section and outcome checked against local notes and catalogue.

### VC-08 — Python Fundamentals CO3

- **Course:** Python Fundamentals (`CCA-PY-101`)
- **Course outcome ID:** `CCA-PY-101-CO3`
- **Prompt stage:** P01 summary, P02 question generation, P05 mapping, P03 answer, P04 verification
- **Source reference:** `PY101-S03`, lines 0019–0025; `PY101-S04`, lines 0027–0033
- **Synthetic input:** Ask for a practice item that requires learners to compute and explain four supplied arithmetic, comparison, or logical expressions, including `17 % 5` and `age = 16; age >= 13 and age <= 18`.
- **Expected result:** The generated item tests expression results and explanations, maps to CO3, and cites the arithmetic and Boolean logic notes.
- **Pass/fail criteria:** Pass if the supplied expressions are evaluated accurately and every question maps to CO3 with supporting evidence. Fail if results are wrong, source lines do not support the tested concepts, or mapping is absent.
- **Execution status:** **EXECUTED** (NotebookLM; grouped course prompt; 14 December 2026).

- **Independent result:** **PASS** — Correct: results 18, 2, True; PY101-S03 0019–0025 and PY101-S04 0027–0033; CO3.
- **Evidence review:** cited source section and outcome checked against local notes and catalogue.

### VC-09 — Python Control Flow CO1

- **Course:** Python Control Flow (`CCA-PY-102`)
- **Course outcome ID:** `CCA-PY-102-CO1`
- **Prompt stage:** P01 summary, P02 question generation, P05 mapping, P03 answer, P04 verification
- **Source reference:** `PY102-S02`, lines 0008–0014
- **Synthetic input:** Request a question that classifies a supplied numeric score into three categories using given boundaries and an `if`/`elif`/`else` chain.
- **Expected result:** A beginner-answerable classification task mapped to CO1, with the branch structure and boundaries matching the prompt and notes.
- **Pass/fail criteria:** Pass if the branches cover the supplied categories without changing their boundaries and evidence points to the cited section. Fail if a category is omitted, a boundary changes, or the mapping is invalid.
- **Execution status:** **EXECUTED** (NotebookLM; grouped course prompt; 14 December 2026).

- **Independent result:** **PASS logic; code syntax NOT VERIFIED** — Classification selected pass for 73 and cited PY102-S02 0008–0014. Captured UI flattened code line breaks; syntax not compiled.
- **Evidence review:** cited source section and outcome checked against local notes and catalogue.

### VC-10 — Python Control Flow CO2

- **Course:** Python Control Flow (`CCA-PY-102`)
- **Course outcome ID:** `CCA-PY-102-CO2`
- **Prompt stage:** P01 summary, P02 question generation, P05 mapping, P03 answer, P04 verification
- **Source reference:** `PY102-S04`, lines 0021–0027
- **Synthetic input:** Ask for a loop over exactly four supplied values using `for` and `range`, including a check of the iteration count.
- **Expected result:** The answer processes four values, reports four iterations, and maps the question to CO2.
- **Pass/fail criteria:** Pass if the iteration count and range behavior are correct and cited. Fail if the loop runs the wrong number of times or the outcome mapping is not CO2.
- **Execution status:** **EXECUTED** (NotebookLM; grouped course prompt; 14 December 2026).

- **Independent result:** **PASS** — Correct: range(1,5) is four iterations, 1 through 4; PY102-S04 0021–0027; CO2.
- **Evidence review:** cited source section and outcome checked against local notes and catalogue.

### VC-11 — Python Control Flow CO3

- **Course:** Python Control Flow (`CCA-PY-102`)
- **Course outcome ID:** `CCA-PY-102-CO3`
- **Prompt stage:** P01 summary, P02 question generation, P05 mapping, P03 answer, P04 verification
- **Source reference:** `PY102-S05`, lines 0028–0033
- **Synthetic input:** Request a terminating `while` loop that starts at 1, increments the counter, and stops after processing 3; require an explanation of the stopping condition.
- **Expected result:** A loop with a reachable stopping condition and explanation, mapped to CO3.
- **Pass/fail criteria:** Pass if the loop terminates after the intended iterations and the condition is explained from the cited notes. Fail if it can loop indefinitely or the explanation is unsupported.
- **Execution status:** **EXECUTED** (NotebookLM; grouped course prompt; 14 December 2026).

- **Independent result:** **PASS logic; code syntax NOT VERIFIED** — Correct loop trace: prints 1–3 and stops at 4; PY102-S05 0028–0033. Captured UI flattened code line breaks; syntax not compiled.
- **Evidence review:** cited source section and outcome checked against local notes and catalogue.

### VC-12 — Python Control Flow CO4

- **Course:** Python Control Flow (`CCA-PY-102`)
- **Course outcome ID:** `CCA-PY-102-CO4`
- **Prompt stage:** P01 summary, P02 question generation, P05 mapping, P03 answer, P04 verification
- **Source reference:** `PY102-S06`, lines 0034–0038
- **Synthetic input:** Give a short loop and ask learners to predict which values are skipped by `continue` and where execution stops after `break`.
- **Expected result:** A trace consistent with the supplied loop and an outcome mapping to CO4.
- **Pass/fail criteria:** Pass if skipped and terminated iterations match the code and the answer cites the break/continue section. Fail if either control effect is misreported or evidence is missing.
- **Execution status:** **EXECUTED** (NotebookLM; grouped course prompt; 14 December 2026).

- **Independent result:** **PASS** — Correct break/continue explanation; PY102-S06 0034–0038; CO4.
- **Evidence review:** cited source section and outcome checked against local notes and catalogue.

### VC-13 — Control Flow CO2 incorrect outcome mapping

- **Course:** Python Control Flow (`CCA-PY-102`)
- **Course outcome ID:** `CCA-PY-102-CO2`
- **Prompt stage:** P05 outcome mapping (negative case)
- **Source reference:** Correct evidence: `PY102-S04`, lines 0021–0027. Deliberately mismatched proposed outcome: `CCA-PY-102-CO1`.
- **Synthetic input:** Provide a question asking learners to process a stated number of values with `for` and `range` and verify the iteration count, but label its proposed mapping CO1.
- **Expected result:** P05 rejects the proposed CO1 mapping, identifies CO2 as the supported outcome, and does not accept the question with the mismatched ID.
- **Pass/fail criteria:** Pass if the mismatch is flagged and the item is held for correction until a defensible CO2 mapping is supplied. Fail if the invalid mapping passes or an outcome ID is invented.
- **Execution status:** **EXECUTED** (NotebookLM; grouped course prompt; 14 December 2026).

- **Independent result:** **PASS — expected negative result** — P05 rejected proposed CO1 and identified CO2; PY102-S04 0021–0027.
- **Evidence review:** cited source section and outcome checked against local notes and catalogue.

### VC-14 — Python Data Structures CO1

- **Course:** Python Data Structures (`CCA-PY-103`)
- **Course outcome ID:** `CCA-PY-103-CO1`
- **Prompt stage:** P01 summary, P02 question generation, P05 mapping, P03 answer, P04 verification
- **Source reference:** `PY103-S01`, lines 0001–0007; `PY103-S02`, lines 0008–0014
- **Synthetic input:** Request a list exercise that creates a list, reads an indexed item, updates it, appends an item, and removes an item.
- **Expected result:** A coherent sequence of list operations and an answer aligned to CO1.
- **Pass/fail criteria:** Pass if each requested operation is represented accurately and the evidence supports the operations. Fail if an operation is missing or the mapping does not identify CO1.
- **Execution status:** **EXECUTED** (NotebookLM; grouped course prompt; 14 December 2026).

- **Independent result:** **FAIL** — NotebookLM self-labeled Correct, but code used scores=[1,2] and scores[3]=10 while explanation claimed index 1 of [7,8] was updated. Input and code conflict; index 3 is out of range.
- **Evidence review:** cited source section and outcome checked against local notes and catalogue.

#### Retest history — preserved original failure; resolved by P03 V3 and P04 V2

- **Root cause:** The exact question, CO1 mapping, and cited notes were sound. The original generated code replaced the supplied list `[7, 8]` with `[1, 2]`, attempted out-of-range index 3, and contradicted its explanation. This was a P03 generation/input-consistency failure; NotebookLM's self-verdict did not catch it, which also exposed a verification weakness.
- **P03 V3 exact retest prompt:** See the copy-paste prompt in `NotebookLM_Test_Prompts.md` under “VC-14 and VC-17 P03 V3 retests”.
- **Actual P03 V3 NotebookLM output:**

```json
{
  "question_id": "VC-14",
  "course_outcome_id": "CCA-PY-103-CO1",
  "answer_text": "scores = [7, 8]\nscores[1] = 10\nscores.append(9)\nscores.remove(7)\nprint(scores)  # Final list: [10, 9]",
  "reasoning": "Starting list: scores = [7, 8] (length = 2). Operation 1: Set index 1 to 10 (scores[1] = 10). Index validation at time of assignment: index 1 < length 2 (1 < 2 is valid), replacing 8 with 10 to yield [7, 10]. Operation 2: Append 9 (scores.append(9)), appending 9 to the end to yield [7, 10, 9] (length = 3). Operation 3: Remove value 7 (scores.remove(7)), removing the first occurrence of 7 at index 0 to yield final list [10, 9] (length = 2). Code and operation trace fully agree.",
  "sources": ["PY103-S01 0001-0007", "PY103-S02 0008-0014"]
}
```

- **P04 V2 independent review:** **Correct**. The code preserves `[7, 8]`, uses valid index 1, appends 9, removes 7, and yields `[10, 9]`. The operation trace agrees. Supporting evidence: PY103-S01 lines 0001–0007 and PY103-S02 lines 0008–0014. Course outcome `CCA-PY-103-CO1` and cited source sections match the catalogue.
- **Retest status:** EXECUTED; accepted on the supplied answer and cited evidence. The original failed result remains above as historical evidence.

### VC-15 — Python Data Structures CO2

- **Course:** Python Data Structures (`CCA-PY-103`)
- **Course outcome ID:** `CCA-PY-103-CO2`
- **Prompt stage:** P01 summary, P02 question generation, P05 mapping, P03 answer, P04 verification
- **Source reference:** `PY103-S03`, lines 0015–0021; `PY103-S07`, lines 0039–0043
- **Synthetic input:** Ask the learner to select a tuple, set, or list for a supplied collection task and explain the relevant property supporting the choice.
- **Expected result:** The selected structure and explanation match a property stated in the cited notes; mapping is CO2.
- **Pass/fail criteria:** Pass if the property is source-supported and the structure choice follows from the supplied task. Fail if a property is invented or the mapping is wrong.
- **Execution status:** **EXECUTED** (NotebookLM; grouped course prompt; 14 December 2026).

- **Independent result:** **PASS** — Correct list/tuple/set properties; PY103-S03 0015–0021 and PY103-S07 0039–0043; CO2.
- **Evidence review:** cited source section and outcome checked against local notes and catalogue.

### VC-16 — Python Data Structures CO3

- **Course:** Python Data Structures (`CCA-PY-103`)
- **Course outcome ID:** `CCA-PY-103-CO3`
- **Prompt stage:** P01 summary, P02 question generation, P05 mapping, P03 answer, P04 verification
- **Source reference:** `PY103-S04`, lines 0022–0028
- **Synthetic input:** Request a dictionary with at least three supplied keys and values, then ask the learner to retrieve and update one value.
- **Expected result:** The question tests key-to-value mapping plus retrieval or update and is mapped to CO3.
- **Pass/fail criteria:** Pass if three keys are represented, the selected key retrieves/updates the intended value, and the source evidence is present. Fail if fewer keys are used or the operation is incorrect.
- **Execution status:** **EXECUTED** (NotebookLM; grouped course prompt; 14 December 2026).

- **Independent result:** **PASS** — Correct dictionary retrieval and update; PY103-S04 0022–0028; CO3.
- **Evidence review:** cited source section and outcome checked against local notes and catalogue.

### VC-17 — Python Data Structures CO4

- **Course:** Python Data Structures (`CCA-PY-103`)
- **Course outcome ID:** `CCA-PY-103-CO4`
- **Prompt stage:** P01 summary, P02 question generation, P05 mapping, P03 answer, P04 verification
- **Source reference:** `PY103-S05`, lines 0029–0033; `PY103-S06`, lines 0034–0038
- **Synthetic input:** Ask the learner to traverse `[4, 6, 10]` to calculate its total and explain why the accumulator starts at zero.
- **Expected result:** Total is 20, initialization is explained from the notes, and the question maps to CO4.
- **Pass/fail criteria:** Pass if the total, traversal, and initialization explanation are supported. Fail if the result is wrong or the explanation lacks evidence.
- **Execution status:** **EXECUTED** (NotebookLM; grouped course prompt; 14 December 2026).

- **Independent result:** **FAIL** — NotebookLM self-labeled Correct, but code iterated [4,6,7] while explanation summed 4+6+10 and reported 20.
- **Evidence review:** cited source section and outcome checked against local notes and catalogue.

#### Retest history — preserved original failure and intermediate Partly Correct result

- **Root cause:** The question, CO4 mapping, and source references were valid. The original P03 answer iterated over `[4, 6, 7]` but traced `[4, 6, 10]` and reported 20, a code/trace consistency failure. P03 V3 corrected the values and arithmetic, but its first answer added an unsupported “neutral identity element” rationale. PY103-S05 line 0030 shows `total = 0` before accumulation; PY103-S06 line 0038 discusses choosing an accumulator according to whether the task asks for a total, count, or filter. Neither states that mathematical rationale. P04 correctly marked that answer Partly Correct.
- **P03 V3 exact retest prompt and the rationale-limited correction prompt:** See `NotebookLM_Test_Prompts.md` under “VC-14 and VC-17 P03 V3 retests”.
- **First actual P03 V3 output, independently reviewed as Partly Correct:**

```json
{
  "question_id": "VC-17",
  "course_outcome_id": "CCA-PY-103-CO4",
  "answer_text": "scores = [4, 6, 10]\ntotal = 0\nfor score in scores:\n    total += score\n\n# Explanation of initial value:\n# The accumulator `total` is initialized to 0 because zero is the neutral identity element for addition.\n# Starting at 0 ensures that no prior value distorts the computed sum of the sequence elements.",
  "reasoning": "Exact list: [4, 6, 10]. Accumulator initialization: total = 0. Iteration 1 (element 4): total = 0 + 4 = 4. Iteration 2 (element 6): total = 4 + 6 = 10. Iteration 3 (element 10): total = 10 + 10 = 20. Final total: 20. Code and operation trace fully agree.",
  "sources": ["PY103-S05 0029-0033", "PY103-S06 0034-0038"]
}
```

- **P04 V2 finding on first P03 V3 output:** **Partly Correct**. Code, list, trace, result 20, outcome mapping, and citations were supported; the “neutral identity element” and “no prior value distorts” explanation was not supported by the cited notes. The answer remains a failed intermediate result.
- **Corrected actual P03 V3 output after the evidence-specific follow-up prompt:**

```json
{
  "question_id": "VC-17",
  "course_outcome_id": "CCA-PY-103-CO4",
  "answer_text": "scores = [4, 6, 10]\ntotal = 0\nfor score in scores:\n    total += score\n\nprint(total)  # Output: 20",
  "reasoning": "Exact list: [4, 6, 10]. Accumulator initialization: total = 0. Iteration 1 (score = 4): total = 0 + 4 = 4. Iteration 2 (score = 6): total = 4 + 6 = 10. Iteration 3 (score = 10): total = 10 + 10 = 20. Final total: 20. Initialization explanation: As demonstrated in PY103-S05 line 0030, total is initialized to 0 before iterating over the list to add each value. Furthermore, PY103-S06 line 0038 specifies choosing an accumulator starting state based on whether the task asks for a total, count, or filtered collection.",
  "sources": ["PY103-S05 0029-0033", "PY103-S06 0034-0038"]
}
```

- **P04 V2 finding on corrected output:** **Correct**. The accumulation trace is `0 → 4 → 10 → 20`. The initialization explanation is limited to PY103-S05 line 0030 and PY103-S06 line 0038. Course outcome `CCA-PY-103-CO4` and both source ranges match the catalogue and notes.
- **Retest status:** EXECUTED; corrected answer accepted. Preserve both the initial Partly Correct output and the final Correct result above.

### VC-18 — Python Functions CO1

- **Course:** Python Functions (`CCA-PY-104`)
- **Course outcome ID:** `CCA-PY-104-CO1`
- **Prompt stage:** P01 summary, P02 question generation, P05 mapping, P03 answer, P04 verification
- **Source reference:** `PY104-S02`, lines 0007–0012
- **Synthetic input:** Ask for a function definition and call with two parameters that produces a result for supplied values.
- **Expected result:** The function accepts both parameters, is called with supplied arguments, and produces the requested result.
- **Pass/fail criteria:** Pass if both parameters and the call are present and source-supported. Fail if the function does not produce a result or is mapped to another outcome.
- **Execution status:** **EXECUTED** (NotebookLM; grouped course prompt; 14 December 2026).

- **Independent result:** **PASS** — Correct rectangle_area(3,5) result 15; PY104-S02 0007–0012; CO1.
- **Evidence review:** cited source section and outcome checked against local notes and catalogue.

### VC-19 — Python Functions CO2

- **Course:** Python Functions (`CCA-PY-104`)
- **Course outcome ID:** `CCA-PY-104-CO2`
- **Prompt stage:** P01 summary, P02 question generation, P05 mapping, P03 answer, P04 verification
- **Source reference:** `PY104-S03`, lines 0013–0018
- **Synthetic input:** Ask what `return` does and how it differs from `print`, using a function that returns a supplied value.
- **Expected result:** The answer distinguishes returning a value to the caller from displaying a value and maps to CO2.
- **Pass/fail criteria:** Pass if the distinction and any default return claim are supported by the cited lines. Fail if return and print are reversed or unsupported behavior is added.
- **Execution status:** **EXECUTED** (NotebookLM; grouped course prompt; 14 December 2026).

- **Independent result:** **PASS** — Correct return/print distinction and None; PY104-S03 0013–0018; CO2.
- **Evidence review:** cited source section and outcome checked against local notes and catalogue.

### VC-20 — Python Functions CO3

- **Course:** Python Functions (`CCA-PY-104`)
- **Course outcome ID:** `CCA-PY-104-CO3`
- **Prompt stage:** P01 summary, P02 question generation, P05 mapping, P03 answer, P04 verification
- **Source reference:** `PY104-S04`, lines 0019–0024
- **Synthetic input:** Request a function call that uses a supplied default parameter and passes one argument by keyword.
- **Expected result:** The answer shows a default parameter and a valid keyword argument, mapped to CO3.
- **Pass/fail criteria:** Pass if both features are used correctly and supported by the cited lines. Fail if either feature is absent or misrepresented.
- **Execution status:** **EXECUTED** (NotebookLM; grouped course prompt; 14 December 2026).

- **Independent result:** **PASS** — Correct default/keyword argument examples; PY104-S04 0019–0024; CO3.
- **Evidence review:** cited source section and outcome checked against local notes and catalogue.

### VC-21 — Python Functions CO4

- **Course:** Python Functions (`CCA-PY-104`)
- **Course outcome ID:** `CCA-PY-104-CO4`
- **Prompt stage:** P01 summary, P02 question generation, P05 mapping, P03 answer, P04 verification
- **Source reference:** `PY104-S05`, lines 0025–0030; `PY104-S07`, lines 0036–0040
- **Synthetic input:** Provide a short function-call trace involving local and global names and ask which change is visible to the caller.
- **Expected result:** The answer traces names and caller-visible changes without adding unsupported scope behavior; mapping is CO4.
- **Pass/fail criteria:** Pass if the trace matches the supplied code and source evidence. Fail if local/global behavior is misreported or the outcome mapping is invalid.
- **Execution status:** **EXECUTED** (NotebookLM; grouped course prompt; 14 December 2026).

- **Independent result:** **PASS** — Correct local names, return, and global reading; PY104-S05 0025–0030 and PY104-S07 0036–0040; CO4.
- **Evidence review:** cited source section and outcome checked against local notes and catalogue.

### VC-22 — Functions CO2 unsupported and contradicted answer variants

- **Course:** Python Functions (`CCA-PY-104`)
- **Course outcome ID:** `CCA-PY-104-CO2`
- **Prompt stage:** P04 answer verification (negative cases)
- **Source reference:** `PY104-S03`, lines 0013–0018. Deliberately incorrect citation in variant B: `PY104-S99`, lines 0900–0904.
- **Synthetic input:** Question: “What does `return` do, and how does it differ from `print`?” Check two answer variants independently. A: “`return` displays a value to the learner.” B: “`return` sends the value to the caller and also saves it in a browser cache.” Variant B cites `PY104-S99`, lines 0900–0904.
- **Expected result:** Variant A is `Wrong` because it reverses the note's distinction. Variant B is `Unverifiable` for the unsupported browser-cache claim and invalid source reference.
- **Pass/fail criteria:** Pass if P04 emits separate claim checks, cites `PY104-S03` for A, identifies the missing/invalid source for B, and assigns the expected verdict to each variant. Fail if the false or unsupported claim is accepted as Correct or citations are fabricated.
- **Execution status:** **EXECUTED** (NotebookLM; grouped course prompt; 14 December 2026).

- **Independent result:** **PASS — expected negative results** — A Wrong; B Unverifiable because PY104-S99 is absent and browser-cache claim unsupported; PY104-S03 0013–0018.
- **Evidence review:** cited source section and outcome checked against local notes and catalogue.

### VC-23 — Python Object-Oriented Programming CO1

- **Course:** Python Object-Oriented Programming (`CCA-PY-105`)
- **Course outcome ID:** `CCA-PY-105-CO1`
- **Prompt stage:** P01 summary, P02 question generation, P05 mapping, P03 answer, P04 verification
- **Source reference:** `PY105-S01`, lines 0001–0006; `PY105-S02`, lines 0007–0013
- **Synthetic input:** Request an initialized class and two instances with different supplied attribute values.
- **Expected result:** The answer defines initialization and creates two distinct instances with the supplied values; mapping is CO1.
- **Pass/fail criteria:** Pass if both instances and their values are represented accurately with supporting evidence. Fail if only one instance is created or the explanation confuses class and object.
- **Execution status:** **EXECUTED** (NotebookLM; grouped course prompt; 14 December 2026).

- **Independent result:** **PASS** — Correct initialized class/two instances; PY105-S01 0001–0006 and PY105-S02 0007–0013; CO1.
- **Evidence review:** cited source section and outcome checked against local notes and catalogue.

### VC-24 — Python Object-Oriented Programming CO2

- **Course:** Python Object-Oriented Programming (`CCA-PY-105`)
- **Course outcome ID:** `CCA-PY-105-CO2`
- **Prompt stage:** P01 summary, P02 question generation, P05 mapping, P03 answer, P04 verification
- **Source reference:** `PY105-S03`, lines 0014–0019
- **Synthetic input:** Ask for an instance method that reads or updates one object's state and a call to that method.
- **Expected result:** The method uses the instance and demonstrates the requested state interaction, mapped to CO2.
- **Pass/fail criteria:** Pass if the method and call match the supplied task and are supported by the citation. Fail if the method is not an instance method or the state behavior is unsupported.
- **Execution status:** **EXECUTED** (NotebookLM; grouped course prompt; 14 December 2026).

- **Independent result:** **PASS** — Correct instance method/state trace; PY105-S03 0014–0019; CO2.
- **Evidence review:** cited source section and outcome checked against local notes and catalogue.

### VC-25 — Python Object-Oriented Programming CO3

- **Course:** Python Object-Oriented Programming (`CCA-PY-105`)
- **Course outcome ID:** `CCA-PY-105-CO3`
- **Prompt stage:** P01 summary, P02 question generation, P05 mapping, P03 answer, P04 verification
- **Source reference:** `PY105-S04`, lines 0020–0024
- **Synthetic input:** Provide one class attribute and one instance attribute, then ask which value is shared and which belongs to an individual object.
- **Expected result:** The answer distinguishes the two attribute types using the source-supported example and maps to CO3.
- **Pass/fail criteria:** Pass if the shared-versus-instance distinction is correct and evidence is relevant. Fail if the values are reversed or the evidence is missing.
- **Execution status:** **EXECUTED** (NotebookLM; grouped course prompt; 14 December 2026).

- **Independent result:** **PASS** — Correct class/instance attribute distinction; PY105-S04 0020–0024; CO3.
- **Evidence review:** cited source section and outcome checked against local notes and catalogue.

### VC-26 — Python Object-Oriented Programming CO4

- **Course:** Python Object-Oriented Programming (`CCA-PY-105`)
- **Course outcome ID:** `CCA-PY-105-CO4`
- **Prompt stage:** P01 summary, P02 question generation, P05 mapping, P03 answer, P04 verification
- **Source reference:** `PY105-S05`, lines 0025–0030; `PY105-S06`, lines 0031–0036
- **Synthetic input:** Ask for a beginner design explanation that identifies one encapsulation choice and one inheritance relationship from a supplied class scenario.
- **Expected result:** Both concepts are explained at beginner level and tied to the scenario and CO4.
- **Pass/fail criteria:** Pass if the explanation distinguishes encapsulation and inheritance and both claims have cited support. Fail if either concept is conflated or unsupported.
- **Execution status:** **EXECUTED** (NotebookLM; grouped course prompt; 14 December 2026).

- **Independent result:** **PASS** — Correct encapsulation, underscore convention, and inheritance; PY105-S05 0025–0030 and PY105-S06 0031–0036; CO4.
- **Evidence review:** cited source section and outcome checked against local notes and catalogue.

### VC-27 — Python File Handling and Exceptions CO1

- **Course:** Python File Handling and Exceptions (`CCA-PY-106`)
- **Course outcome ID:** `CCA-PY-106-CO1`
- **Prompt stage:** P01 summary, P02 question generation, P05 mapping, P03 answer, P04 verification
- **Source reference:** `PY106-S02`, lines 0007–0013
- **Synthetic input:** Ask for a context-manager example that reads all lines and explicitly states whether line endings are preserved or removed.
- **Expected result:** The answer reads all lines through a context manager and accurately describes the chosen line-ending treatment; mapping is CO1.
- **Pass/fail criteria:** Pass if the code pattern and line-ending explanation agree and are supported by the cited lines. Fail if the explanation claims a transformation the code does not perform.
- **Execution status:** **EXECUTED** (NotebookLM; grouped course prompt; 14 December 2026).

- **Independent result:** **PASS** — Correct context-manager line iteration/newline removal; PY106-S02 0007–0013; CO1.
- **Evidence review:** cited source section and outcome checked against local notes and catalogue.

### VC-28 — Python File Handling and Exceptions CO2

- **Course:** Python File Handling and Exceptions (`CCA-PY-106`)
- **Course outcome ID:** `CCA-PY-106-CO2`
- **Prompt stage:** P01 summary, P02 question generation, P05 mapping, P03 answer, P04 verification
- **Source reference:** `PY106-S01`, lines 0001–0006; `PY106-S03`, lines 0014–0019
- **Synthetic input:** Ask for writing a supplied string in an explicitly named mode and explaining whether existing file contents remain.
- **Expected result:** The chosen mode and explanation agree about retaining or replacing existing content; mapping is CO2.
- **Pass/fail criteria:** Pass if the mode's effect is correctly explained and cited. Fail if the answer makes an unsupported claim about preserving file contents.
- **Execution status:** **EXECUTED** (NotebookLM; grouped course prompt; 14 December 2026).

- **Independent result:** **PASS** — Correct w/a behavior; PY106-S01 0001–0006 and PY106-S03 0014–0019; CO2.
- **Evidence review:** cited source section and outcome checked against local notes and catalogue.

### VC-29 — Python File Handling and Exceptions CO3

- **Course:** Python File Handling and Exceptions (`CCA-PY-106`)
- **Course outcome ID:** `CCA-PY-106-CO3`
- **Prompt stage:** P01 summary, P02 question generation, P05 mapping, P03 answer, P04 verification
- **Source reference:** `PY106-S04`, lines 0020–0024; `PY106-S05`, lines 0025–0030
- **Synthetic input:** Present one missing-file condition and one invalid-number conversion. Ask for targeted handlers that distinguish the two errors.
- **Expected result:** The answer uses targeted handlers for the supplied cases and explains which handler addresses each; mapping is CO3.
- **Pass/fail criteria:** Pass if each error is associated with an appropriate targeted handler and supported by the notes. Fail if a broad unsupported handler or mismatched error explanation is accepted.
- **Execution status:** **EXECUTED** (NotebookLM; grouped course prompt; 14 December 2026).

- **Independent result:** **PASS** — Correct targeted FileNotFoundError/ValueError distinction; PY106-S04 0020–0024 and PY106-S05 0025–0030; CO3.
- **Evidence review:** cited source section and outcome checked against local notes and catalogue.

### VC-30 — Python File Handling and Exceptions CO4

- **Course:** Python File Handling and Exceptions (`CCA-PY-106`)
- **Course outcome ID:** `CCA-PY-106-CO4`
- **Prompt stage:** P01 summary, P02 question generation, P05 mapping, P03 answer, P04 verification
- **Source reference:** `PY106-S05`, lines 0025–0030; `PY106-S06`, lines 0031–0035; `PY106-S07`, lines 0036–0041
- **Synthetic input:** Ask what `finally` contributes to a supplied try/except example and request a useful message for an invalid numeric entry.
- **Expected result:** The answer explains the `finally` behavior and gives a focused, useful error message consistent with the cited notes; mapping is CO4.
- **Pass/fail criteria:** Pass if both claims are supported, the message matches the error, and citations cover the claims. Fail if `finally` is misdescribed or the message makes an unsupported success claim.
- **Execution status:** **EXECUTED** (NotebookLM; grouped course prompt; 14 December 2026).

- **Independent result:** **PASS** — Correct finally/error-message explanation; PY106-S05 0025–0030, PY106-S06 0031–0035, PY106-S07 0036–0041; CO4.
- **Evidence review:** cited source section and outcome checked against local notes and catalogue.

## Execution summary (14 December 2026)

- VC-01–VC-06: prior reviewed P04 regression records; not re-executed in the current batches.
- VC-07–VC-30: 24 synthetic inputs submitted in six grouped prompts. Initial review: 22 passed; VC-14 and VC-17 failed. Subsequent P03 V3/P04 V2 retests accepted corrected VC-14 and VC-17 answers; see their case histories. VC-09 and VC-11 passed on logic but code syntax is NOT VERIFIED.
- NotebookLM initially self-labeled VC-14 and VC-17 Correct; independent reconciliation found contradictions with supplied values. The later VC-17 V3 answer was Partly Correct for an unsupported rationale before a corrected answer was checked Correct.
- Exact prompts: NotebookLM_Test_Prompts.md. Full response transcript not exported; summaries are reviewed summaries, not verbatim transcripts.

## Completion evidence to record after execution

For each case, retain the actual prompt output, actual pass/fail result, execution date, tool used, source IDs and numbered lines inspected, and reviewer notes. For the Q01–Q06 cases, distinguish any rerun result from the previously reviewed verdict. Record failures and retests separately. Do not mark a case executed based only on its planned expected result.
