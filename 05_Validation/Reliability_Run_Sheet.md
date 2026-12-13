# P04 Reliability Run Sheet

## Fixed test

- **Prompt:** P04 V2 from `03_Prompt_Library/Prompt_Library.md`.
- **Prompt version:** V2.
- **Fixed input:** Verify the claims “`input(prompt)` returns string text; `int("8")` converts entered whole-number text to an integer” against Python Fundamentals source `PY101-S05`, lines 0035–0037. Check each claim separately. Return run ID, claims, line references, one allowed verdict, and reason.
- **Expected result:** Both claims supported; verdict `Correct`.
- **Method:** Submit the identical fixed input as ten distinct NotebookLM requests. Do not treat one request containing ten subrequests as ten runs. Record each actual response. Runs made in one notebook conversation share context and must be labeled non-independent.

## Run records

| Run ID | Prompt version | Input | Actual output | Verification result | Errors/inconsistencies | Status |
|---|---|---|---|---|---|---|
| R01 | P04 V2 | Fixed input above | Both claims supported; cites PY101-S05 0035–0037 | Correct | None observed | EXECUTED; same notebook conversation |
| R02 | P04 V2 | Fixed input above | Both claims supported; cites PY101-S05 0035–0037 | Correct | None observed | EXECUTED; same notebook conversation |
| R03 | P04 V2 | Fixed input above | Both claims supported; cites PY101-S05 0035–0037 | Correct | None observed | EXECUTED; same notebook conversation |
| R04 | P04 V2 | Fixed input above | Both claims supported; cites PY101-S05 0035–0037 | Correct | None observed | EXECUTED; same notebook conversation |
| R05 | P04 V2 | Fixed input above | Both claims supported; cites PY101-S05 0035–0037 | Correct | None observed | EXECUTED; same notebook conversation |
| R06 | P04 V2 | Fixed input above | Both claims supported; cites PY101-S05 0035–0037 | Correct | None observed | EXECUTED; same notebook conversation |
| R07 | P04 V2 | Fixed input above | Both claims supported; cites PY101-S05 0035–0037 | Correct | None observed | EXECUTED; same notebook conversation |
| R08 | P04 V2 | Fixed input above | Both claims supported; cites PY101-S05 0035–0037 | Correct | None observed | EXECUTED; same notebook conversation |
| R9 | P04 V2 | Fixed input above | Both claims supported; cites PY101-S05 0035–0037 | Correct | None observed | EXECUTED; request/response used the ID `R9` |
| R10 | P04 V2 | Fixed input above | Both claims supported; cites PY101-S05 0035–0037 | Correct | None observed | EXECUTED; same notebook conversation |

All ten requests returned Correct with the same cited range. No response times were recorded. These ten requests share one notebook conversation and are not independent fresh-context trials; this limitation prevents treating them as a broad reliability estimate.
