# CodeCraft Academy Revision Pack

## Topic 1 — Values, types, and input conversion

**Course:** Python Fundamentals (`CCA-PY-101`)  
**Selected outcomes:** `CCA-PY-101-CO2` (declare `int`, `float`, `str`, and `bool` values and identify their types); `CCA-PY-101-CO4` (convert user input to a numeric type and format a result).

### Topic introduction

This topic introduces values and their types, then shows how text returned by `input()` can be converted to numeric values and formatted for display. The original notes distinguish `int`, `float`, `str`, and `bool`, and provide a price-entry example. Sources: `PY101-S02` 0011–0018; `PY101-S05` 0035–0040; `PY101-S06` 0041–0045.

### AI-generated revision summary

**P01 output (reviewed against the notes; wording condensed from the returned JSON):** Values represent data and have types such as `int`, `float`, `str`, and `bool`. Variables assign names to values, and `type()` identifies a value's type. `input()` returns a string; convert valid numeric text with `int()` or `float()` before numeric operations. Keep input, conversion, calculation, and output as distinct steps. F-strings display expressions and can format decimal places without changing the stored number. **Outcomes:** `CCA-PY-101-CO2`, `CCA-PY-101-CO4`. **Sources:** `PY101-S02` 0010–0018; `PY101-S05` 0035–0040; `PY101-S06` 0041–0045. This is a concise reviewed rendition, not a verbatim transcript.

### Practice questions

The six approved questions below are grouped by topic and retain their reviewed outcome mappings and source references. The approved P03 answer content is recorded for this recovery pack; original NotebookLM JSON wording was not retained verbatim.

#### Q-PY101-01 — Values, types, and variables

**Course outcome:** `CCA-PY-101-CO2`  
**Question:** What type is 2.5, and which expression can report the type of a value?  
**Sources:** `PY101-S02`, lines 0011–0017.

#### Q-PY101-02 — Reading input and converting types

**Course outcome:** `CCA-PY-101-CO4`  
**Question:** What type of value does input("Price: ") return, and which conversion in the notes would make entered decimal price text numeric?  
**Sources:** `PY101-S05`, lines 0035–0039.

#### Q-PY101-03 — Values, types, and variables

**Course outcome:** `CCA-PY-101-CO2`  
**Question:** Why are score and Score treated as different variable names in Python, and what is one recommendation for choosing variable names?  
**Sources:** `PY101-S02`, lines 0015–0018.

#### Q-PY101-04 — Reading input and converting types

**Course outcome:** `CCA-PY-101-CO4`  
**Question:** What does input(prompt) return, and how can entered whole-number text be converted into an integer?  
**Sources:** `PY101-S05`, lines 0035–0037.

#### Q-PY101-05 — Reading input and converting types

**Course outcome:** `CCA-PY-101-CO4`  
**Question:** Write the Python statement that asks the user to enter a price and converts the entered value into a decimal number.  
**Sources:** `PY101-S05`, lines 0035–0039.

#### Q-PY101-06 — Reading input, calculation, and formatting a result

**Course outcome:** `CCA-PY-101-CO4`  
**Question:** Write a Python script that prompts the user to enter a price using input(), converts the entered value to a float, calculates a 10% price increase by multiplying it by 1.1, and prints the result using an f-string formatted to two decimal places.  
**Sources:** `PY101-S05`, lines 0035–0040; `PY101-S06`, lines 0041–0045.

### Model answers

The following are the approved P03 answer content from the reviewed records. They are not represented as verbatim NotebookLM transcripts.

#### Q-PY101-01

- `7` is an `int`.
- `2.5` is a `float`.
- `"Ada"` is a `str`.
- `True` is a `bool`.
- `type(value)` reports the type of a value. For example, `type(2.5)` returns `float`.

**Reasoning:** `PY101-S02` explains integer, float, string, and Boolean values, and that `type(value)` reports a value's type.

#### Q-PY101-02

`input("Price: ")` displays a prompt and returns the entered value as a string. Use `float(text)` to convert valid decimal-number text into a float.

```python
price = float(input("Price: "))
```

**Reasoning:** `PY101-S05` line 0035 explains that `input()` returns a string. Line 0036 explains `float(text)` for decimal numeric text. Line 0039 demonstrates the price input conversion.

#### Q-PY101-03

Python is case-sensitive, so `score` and `Score` are treated as different variable names. Choose descriptive names that explain the purpose of the variable, such as `minutes_practised`, rather than a vague name such as `x`.

**Reasoning:** `PY101-S02` line 0015 explains Python's case sensitivity. Line 0018 recommends descriptive variable names.

#### Q-PY101-04

`input(prompt)` displays a prompt and returns what the person types as a string. Convert valid whole-number text into an integer using `int(text)`.

```python
int("8")
```

**Reasoning:** `PY101-S05` line 0035 states that `input()` returns a string. Line 0036 explains that `int(text)` converts whole-number text. Line 0037 gives `int("8")` as an example.

#### Q-PY101-05

```python
price = float(input("Price: "))
```

- `input("Price: ")` displays the prompt and returns the entered value as a string.
- `float(...)` converts the entered numeric text into a decimal float.
- The converted value is assigned to the variable `price`.

**Reasoning:** `PY101-S05` lines 0035–0036 explain `input()` and `float()` conversion. Line 0039 demonstrates the same price input pattern.

#### Q-PY101-06

```python
price = float(input("Price: "))
total = price * 1.1
print(f"Increased price: ${total:.2f}")
```

- `input()` displays a prompt and returns the entered value as a string.
- `float()` converts the entered string into a decimal float.
- Multiplying the price by `1.1` calculates a 10% increase.
- The f-string format specifier `:.2f` displays two digits after the decimal point.

**Reasoning:** `PY101-S05` lines 0035–0040 explain input, conversion, calculation, and separating the steps. `PY101-S06` lines 0041–0042 explain f-strings and two-decimal formatting.

### Course outcome mapping

| Question ID | Course outcome ID |
|---|---|
| Q-PY101-01 | `CCA-PY-101-CO2` |
| Q-PY101-02 | `CCA-PY-101-CO4` |
| Q-PY101-03 | `CCA-PY-101-CO2` |
| Q-PY101-04 | `CCA-PY-101-CO4` |
| Q-PY101-05 | `CCA-PY-101-CO4` |
| Q-PY101-06 | `CCA-PY-101-CO4` |

### Original source IDs and line references

- `PY101-S02`, lines `0010–0017` — values, types, variables, and `type(value)`.
- `PY101-S05`, lines `0035–0040` — input, numeric conversion, valid representations, and the price example.
- `PY101-S06`, lines `0041–0045` — f-string output and two-decimal formatting.

### Verification verdict

| Question ID | Current P04 verdict | Reviewer finding |
|---|---|---|
| Q-PY101-01 | Correct | The answer's claims about numeric types and the `type()` expression are supported by the original course notes. |
| Q-PY101-02 | Correct | The input return type and float conversion are supported by the original notes. |
| Q-PY101-03 | Correct | Both claims are directly supported by the original notes. |
| Q-PY101-04 | Correct | The corrected answer uses `int("8")` to demonstrate conversion of string input. The earlier generated answer used `int(8)` and was previously marked Partly Correct. |
| Q-PY101-05 | Correct | The statement and explanation are supported by the course notes. |
| Q-PY101-06 | Correct | All five material claims were checked and supported by the original course notes. |

**Q04 correction history:** The earlier generated example used `int(8)` instead of demonstrating conversion of string input with `int("8")`. That earlier answer received a **Partly Correct** verdict. The answer was then corrected to use `int("8")`; the corrected answer received a **Correct** verdict. The historical issue is retained here and is not presented as the original answer.

**Teacher review:** Pending. These six reviewed P03/P04 records do not constitute teacher approval of the revision pack.

## Topic 2 — Returning results from functions

**Course:** Python Functions (`CCA-PY-104`)  
**Selected outcome:** `CCA-PY-104-CO2` (return a value from a function and distinguish it from printing that value).

### Topic introduction

This topic distinguishes a function that returns a value to its caller from one that only prints output. A function without an explicit return statement returns `None`. Source: `PY104-S03`, lines 0013–0018.

### AI-generated revision summary

**P01 output (reviewed against the notes; wording condensed from the returned JSON):** `return` ends a function call and sends a calculated result to the caller, where it can be stored or used in later calculations. `print()` displays output but does not return that displayed value; without an explicit `return`, a function returns `None`. **Outcome:** `CCA-PY-104-CO2`. **Source:** `PY104-S03` 0013–0018. This is a concise reviewed rendition, not a verbatim transcript.

### Practice questions

**VC-19 (validation question):** Distinguish returning a value from printing a value using `double(6)` (which returns 12) and `show_double(6)` (which prints 12 without returning it). **Outcome:** `CCA-PY-104-CO2`. **Source:** `PY104-S03`, lines 0013–0018. This is an executed synthetic validation question, not represented as a newly approved P02 question.

### Model answers

**VC-19 reviewed model answer (condensed from the executed NotebookLM response):**

```python
def double(number):
    return number * 2

answer = double(6)  # answer stores 12

def show_double(number):
    print(number * 2)

result = show_double(6)  # displays 12; result receives None
```

`return` sends a value to the caller; `print` displays output. A function that prints without an explicit `return` returns `None`. This wording is a concise reviewed record, not a verbatim NotebookLM transcript.

### Course outcome mapping

VC-19 maps to `CCA-PY-104-CO2`, which covers distinguishing returned values from printed values. **Mapping status:** supported by the catalogue and `PY104-S03` 0013–0018.

### Original source IDs and line references

- `PY104-S03`, lines `0013–0018` — `return`, `print`, and the default `None` result.

### Verification verdict

**VC-19 P04 verdict:** Correct. The return/print distinction and `None` result are supported by `PY104-S03` 0013–0018. Teacher review remains pending.

## Topic 3 — Targeted exception handling and cleanup

**Course:** Python File Handling and Exceptions (`CCA-PY-106`)  
**Selected outcomes:** `CCA-PY-106-CO3` (handle missing-file or invalid-number errors with targeted handlers); `CCA-PY-106-CO4` (describe `finally` and choose an appropriate error message).

### Topic introduction

This topic covers targeted exception handling, the role of `finally`, and clear error messages. It emphasizes distinguishing an exception path from a successful operation. Sources: `PY106-S04` 0020–0024; `PY106-S05` 0025–0030; `PY106-S06` 0031–0035; `PY106-S07` 0036–0041.

### AI-generated revision summary

**P01 output (reviewed against the notes; wording condensed from the returned JSON):** Targeted `try`/`except` blocks can handle specific failures such as a missing file or invalid numeric text while leaving unrelated errors visible. Error messages should state what failed and how to address it. An optional `else` block runs when the `try` succeeds; `finally` runs whether it succeeds or raises an exception and can support mandatory cleanup. **Outcomes:** `CCA-PY-106-CO3`, `CCA-PY-106-CO4`. **Sources:** `PY106-S04` 0020–0024; `PY106-S05` 0025–0030; `PY106-S06` 0031–0035; `PY106-S07` 0036–0041. This is a concise reviewed rendition, not a verbatim transcript.

### Practice questions

**VC-30 (validation question):** Explain the execution behavior of a `finally` block in exception handling, provide a useful error message for invalid numeric input, and explain why a program must not claim a failed operation succeeded. **Outcome:** `CCA-PY-106-CO4`. **Sources:** `PY106-S05` 0025–0030; `PY106-S06` 0031–0035; `PY106-S07` 0036–0041. This is an executed synthetic validation question, not represented as a newly approved P02 question.

### Model answers

**VC-30 reviewed answer (condensed from the executed NotebookLM response):** A `finally` block runs whether the `try` block succeeds or raises an exception, so it is appropriate for mandatory cleanup. For invalid numeric input, give a focused message that explains what failed and what the learner can try next. Keep the success path separate from the error handler; do not report success after a failed operation. This concise record is not a verbatim NotebookLM transcript.

### Course outcome mapping

VC-30 maps to `CCA-PY-106-CO4`, supported by the catalogue and the cited exception/error-message notes.

### Original source IDs and line references

- `PY106-S04`, lines `0020–0024` — exceptions and common file/conversion errors.
- `PY106-S05`, lines `0025–0030` — targeted `try`/`except` handling.
- `PY106-S06`, lines `0031–0035` — `else`, `finally`, and focused exception blocks.
- `PY106-S07`, lines `0038–0040` — useful error messages and invalid numeric input.

### Verification verdict

**VC-30 P04 verdict:** Correct. NotebookLM cited `PY106-S05` 0025–0030, `PY106-S06` 0031–0035, and `PY106-S07` 0036–0041. Teacher review remains pending.

## Pack status and validation updates

The three topic sections contain source-grounded P01 summaries and the available reviewed question/answer records. Summaries are condensed reviewed renditions rather than verbatim NotebookLM JSON transcripts. VC-14 (`CCA-PY-103-CO1`) and VC-17 (`CCA-PY-103-CO4`) now have corrected P03 V3 answers independently checked **Correct** by P04 V2; their earlier failed outputs and VC-17's intermediate **Partly Correct** answer are preserved in the validation matrix and execution log. The pack is a draft; teacher approval is **PENDING**.

### Validation resolution notes

- **VC-14:** Corrected answer uses the exact supplied list, performs valid index assignment, append, and removal, and yields `[10, 9]`.

  ```python
  scores = [7, 8]
  scores[1] = 10
  scores.append(9)
  scores.remove(7)
  print(scores)  # [10, 9]
  ```

  Trace: `[7, 8]` → `[7, 10]` → `[7, 10, 9]` → `[10, 9]`. Sources: `PY103-S01` lines 0001–0007 and `PY103-S02` lines 0008–0014. P04 verdict: **Correct**.
- **VC-17:** Accepted corrected answer uses `[4, 6, 10]`, initializes `total = 0`, and traces the result 20.

  ```python
  scores = [4, 6, 10]
  total = 0
  for score in scores:
      total += score
  print(total)  # 20
  ```

  Trace: `0 → 4 → 10 → 20`. The notes demonstrate initialization before adding the values and selecting an accumulator according to whether the task asks for a total, count, or filter; they do not provide the earlier “neutral identity element” explanation. Sources: `PY103-S05` lines 0029–0033 and `PY103-S06` lines 0034–0038. P04 verdict: **Correct**. The earlier V3 rationale was unsupported and received **Partly Correct**; it is not treated as accepted evidence.
- Full JSON answer objects and the intervening findings are retained in `05_Validation/Validation_Case_Matrix.md`. Exact copy-paste retest prompts are in `05_Validation/NotebookLM_Test_Prompts.md`.

Teacher review and approval remain **PENDING**.
