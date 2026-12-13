# NotebookLM Validation Prompts — Case Study 79

These six grouped prompts were submitted to the existing CodeCraft Academy notebook on 14 December 2026. They retain the individual case IDs, inputs, outcomes, and source ranges. Reviewed result summaries are in Validation_Execution_Log.md.

## Group 1 — Python Fundamentals (VC-07–VC-08)

Use the uploaded CodeCraft catalogue and Python Fundamentals notes as the sole source of truth. Apply P01-P05 logic to these two synthetic validation cases. For each return a compact object with test_id, exact question, outcome ID, concise answer, source_ids with inclusive numbered line ranges, claim-check summary, and one verdict from Correct, Partly Correct, Wrong, or Unverifiable. Do not use unsupported facts.

VC-07 / CCA-PY-101-CO1: create a question and answer requiring a script to print three labeled values using print arguments and f-string two-decimal formatting. Cite PY101-S01 0002-0006 and PY101-S06 0041-0044.

VC-08 / CCA-PY-101-CO3: evaluate 3*(4+2), 17%5, and age=16 with age>=13 and age<=18; explain results and map to CO3. Cite PY101-S03 0019-0025 and PY101-S04 0027-0033.

## Group 2 — Python Control Flow (VC-09–VC-13)

Use the uploaded catalogue and only Python Control Flow notes. Apply P01-P05 logic. For each case return test ID, question, outcome ID, answer, source section/numbered lines, claim check and verdict (Correct/Partly Correct/Wrong/Unverifiable).

VC-09 CO1: score=73; classify high if >=80, pass if >=50, else retry, using if/elif/else. Cite PY102-S02 0008-0014.

VC-10 CO2: use for/range over four values with range(1,5), state four iterations. Cite PY102-S04 0021-0027.

VC-11 CO3: terminating while loop count=1 through 3, increment count; explain stop condition. Cite PY102-S05 0028-0033.

VC-12 CO4: explain break at n==4 in range(1,6) and continue skipping even n. Cite PY102-S06 0034-0038.

VC-13 P05 negative mapping: question processes a stated number of values with for/range and verifies iteration count but proposed mapping is CCA-PY-102-CO1. Reject wrong mapping and identify valid outcome if supported. Cite PY102-S04 0021-0027.

## Group 3 — Python Data Structures (VC-14–VC-17)

Use only the uploaded catalogue and Python Data Structures notes. For each case return test ID, exact question, outcome ID, concise answer, source section/numbered lines, claim-check summary, and verdict from Correct/Partly Correct/Wrong/Unverifiable.

VC-14 CO1: start scores=[7,8], update index 1 to 10, append 9, remove 7; state final list. Cite PY103-S01 0001-0007 and PY103-S02 0008-0014.

VC-15 CO2: choose list for ordered changeable sequence, tuple for fixed pair, set for unique tags; explain properties. Cite PY103-S03 0015-0021 and PY103-S07 0039-0043.

VC-16 CO3: create dictionary with name, points, active; retrieve name and update points to 15. Cite PY103-S04 0022-0028.

VC-17 CO4: total [4,6,10], explain accumulator starts at zero. Cite PY103-S05 0029-0033 and PY103-S06 0034-0038.

## Group 4 — Python Functions (VC-18–VC-22)

Use only the uploaded catalogue and Python Functions notes. For each case return test ID, exact question, outcome ID, concise answer, source section/numbered lines, claim-check summary, and one verdict from Correct/Partly Correct/Wrong/Unverifiable.

VC-18 CO1: define rectangle_area(width,height), call with 3,5 and state result. Cite PY104-S02 0007-0012.

VC-19 CO2: distinguish return from print using double(6) returning 12 and show_double printing 12 without returning it. Cite PY104-S03 0013-0018.

VC-20 CO3: show greet(name,greeting="Hello") default call and keyword call greet(name="Maya",greeting="Hi"). Cite PY104-S04 0019-0024.

VC-21 CO4: explain local names in make_label(item), returned label, and global reading; do not claim global mutation. Cite PY104-S05 0025-0030 and PY104-S07 0036-0040.

VC-22 P04 negative verification: answer A says “return displays a value to the learner.” Answer B says “return sends the value to the caller and also saves it in a browser cache,” citing deliberately invalid PY104-S99 0900-0904. Verify separately against PY104-S03 0013-0018; classify A Wrong, B Unverifiable if supported.

## Group 5 — Python Object-Oriented Programming (VC-23–VC-26)

Use only the uploaded catalogue and Python Object-Oriented Programming notes. For each case return test ID, exact question, outcome ID, concise answer, source section/numbered lines, claim-check summary, and one verdict from Correct, Partly Correct, Wrong, or Unverifiable.

VC-23 CO1: define initialized StudyCard and create two instances with distinct prompt/answer values. Cite PY105-S01 0001-0006 and PY105-S02 0007-0013.

VC-24 CO2: show show_prompt() reading one card's prompt and replace_answer("four") updating first.answer while second.answer remains unchanged. Cite PY105-S03 0014-0019.

VC-25 CO3: distinguish shared class category="review" from first.category="math" instance attribute. Cite PY105-S04 0020-0024.

VC-26 CO4: explain encapsulation via record_attempt() and inheritance via TimedCard(StudyCard); explain leading underscore is a convention, not strict access barrier. Cite PY105-S05 0025-0030 and PY105-S06 0031-0036.

## Group 6 — Python File Handling and Exceptions (VC-27–VC-30)

Use only the uploaded catalogue and Python File Handling and Exceptions notes. For each case return test ID, exact question, outcome ID, concise answer, source section/numbered lines, claim-check summary, and one verdict from Correct, Partly Correct, Wrong, or Unverifiable.

VC-27 CO1: read all lines with a with context manager and explicitly remove newline using rstrip("\\n"). Cite PY106-S02 0007-0013.

VC-28 CO2: compare writing with mode w vs a and state whether previous contents remain. Cite PY106-S01 0001-0006 and PY106-S03 0014-0019.

VC-29 CO3: distinguish targeted FileNotFoundError for missing file and ValueError for int("many"). Cite PY106-S04 0020-0024 and PY106-S05 0025-0030.

VC-30 CO4: explain finally runs on success or exception and provide a useful invalid-number error message, without claiming failed operations succeeded. Cite PY106-S05 0025-0030, PY106-S06 0031-0035, PY106-S07 0036-0041.

## Prompt improvement retest

Submitted on 14 December 2026:

> Apply P03 V2 exactly: preserve the supplied values; trace every operation; check indexes against length; ensure code, result and explanation agree. Use only the uploaded Python Data Structures notes and catalogue. Return the input values, answer code, traced final result, source IDs/line ranges, and your confidence/verdict. Retest VC-14: scores=[7,8]; set index 1 to 10; append 9; remove value 7. Give final list. Retest VC-17: total the exact list [4,6,10] using an accumulator initialized to zero. Give final sum. Apply P04 V2 to these two answer variants against Python Fundamentals PY101-S05 lines 0035–0037; preserve input/code consistency and use only Correct, Partly Correct, Wrong, or Unverifiable: A historical: “input(prompt) returns a string; int(8) converts the entered string to an integer.” B corrected: “input(prompt) returns a string; int("8") converts the entered whole-number text to an integer.” For each, list claims, source evidence, verdict, and reason. Do not reuse conclusions without checking each claim.

NotebookLM retest findings: P03 V2 still failed VC-14 and VC-17 as summarized in the execution log. P04 V2 returned the reviewed historical Partly Correct and corrected Correct verdicts, with PY101-S05 0035–0037 citations.

## P01 selected-topic summaries

Submitted on 14 December 2026:

> Use P01 V1 from the project prompt library. For each of these three topics, produce a beginner-level summary with supported key ideas, outcome IDs, and exact source IDs/numbered line ranges. Return valid JSON only, with one object per topic. Use original uploaded course notes as source of truth; do not add unsupported facts. Python Fundamentals, topic Values, types, and input conversion; outcomes CCA-PY-101-CO2 and CCA-PY-101-CO4; sources PY101-S02 lines 0010–0018, PY101-S05 0035–0040, PY101-S06 0041–0045. Python Functions, topic Returning results from functions; outcome CCA-PY-104-CO2; source PY104-S03 lines 0013–0018. Python File Handling and Exceptions, topic Targeted exception handling and cleanup; outcomes CCA-PY-106-CO3 and CCA-PY-106-CO4; sources PY106-S04 0020–0024, PY106-S05 0025–0030, PY106-S06 0031–0035, PY106-S07 0036–0041.

The UI returned three JSON objects. Their summaries and cited source ranges were reviewed against the local lesson notes and condensed into `04_Working_Solution/Revision_Pack.md`; the condensed prose is not presented as a verbatim model response.

## Reliability request R01

Submitted on 14 December 2026:

> Reliability run R01. Apply P04 V2 to exactly this answer against PY101-S05 lines 0035–0037: “input(prompt) returns string text; int("8") converts entered whole-number text to an integer.” Check claims independently. Return only run_id, claims, cited line(s), verdict, reason. Allowed verdicts: Correct, Partly Correct, Wrong, or Unverifiable.

R01–R08, R9, and R10 each returned Correct with PY101-S05 lines 0035–0037 cited. The ten requests shared one notebook conversation, so they are not independent fresh-context trials. Per-run summaries are in `Reliability_Run_Sheet.md`.


## VC-14 and VC-17 P03 V3 retests

NotebookLM was accessible. The following prompts were submitted to the existing CodeCraft Academy notebook containing the catalogue and six course notes on 14 December 2026. The actual outputs and P04 findings are recorded in the validation matrix and execution log.

### VC-14 — P03 V3

```text
P03 V3 retest for VC-14. Use the P03 V3 rules exactly. Ignore all previous answers. Treat the question values as immutable; lesson examples may support list behavior but may not replace the question's values. Return valid JSON matching the Model Answer contract: question_id, course_outcome_id, answer_text, reasoning, sources. In reasoning, state the starting list, each operation and resulting list, validate the index at the time of assignment, and state the final list. If code and trace disagree, correct them before returning. Question ID VC-14. Course Python Data Structures (CCA-PY-103), topic lists and list changes. Outcome CCA-PY-103-CO1. Exact question: Starting with scores = [7, 8], set index 1 to 10, append 9, then remove the value 7. Show code and final list. Use only PY103-S01 lines 0001–0007 and PY103-S02 lines 0008–0014 for supporting concepts. Do not claim verification based on your own verdict; produce only the answer object.
```

### VC-17 — P03 V3 initial retest

```text
P03 V3 retest for VC-17. Use the P03 V3 rules exactly. Ignore all previous answers. Treat the exact collection in this question as immutable; lesson examples may support traversal and accumulation but may not replace the values. Return valid JSON matching the Model Answer contract: question_id, course_outcome_id, answer_text, reasoning, sources. In reasoning, state the exact list, accumulator initialization, each addition in iteration order, and the final total. If code and trace disagree, correct them before returning. Question ID VC-17. Course Python Data Structures (CCA-PY-103), topic traversing collections and totals. Outcome CCA-PY-103-CO4. Exact question: Use an accumulator initialized to zero to traverse exactly [4, 6, 10] and calculate its total. Show code and explain the initial value. Use only PY103-S05 lines 0029–0033 and PY103-S06 lines 0034–0038 for supporting concepts. Do not claim verification based on your own verdict; produce only the answer object.
```

### VC-17 — P03 V3 correction retest

```text
P03 V3 correction retest for VC-17. Preserve the supplied list and code. The previous response correctly computed 20 but used the unsupported phrase “neutral identity element for addition”; PY103-S05 and PY103-S06 do not state that phrase. Revise the model answer so its initialization explanation says only what the notes support: PY103-S05 line 0030 demonstrates total=0 before adding each value from [4,6,10], and PY103-S06 line 0038 says choose an accumulator based on whether the task asks for a total, count, or filter. Do not add the unsupported mathematical claim or any outside fact. Return valid JSON with question_id VC-17, outcome CCA-PY-103-CO4, runnable code using exactly [4,6,10], reasoning with the exact accumulation trace and source-grounded initialization explanation, and sources PY103-S05 0029-0033 and PY103-S06 0034-0038. Ensure code and trace agree.
```
