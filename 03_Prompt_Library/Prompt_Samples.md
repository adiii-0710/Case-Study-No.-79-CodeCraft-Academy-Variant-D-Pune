# Prompt Samples — CodeCraft Academy

These are illustrative expected outputs based on the existing fictional notes. They are not test results. Source references use the stable IDs and numbered lines in `02_Course_Materials`.

## Sample input set

Course: Python Fundamentals (`CCA-PY-101`). Topic: Values and types / input conversion.  
Outcomes: `CCA-PY-101-CO2` — declare `int`, `float`, `str`, and `bool` values and identify their types; `CCA-PY-101-CO4` — convert user input to a numeric type and format a result.  
Notes: `PY101-S02` lines 0010–0017 and `PY101-S05` lines 0035–0040.

Relevant note content: `float` represents decimal numbers; `type(value)` reports a value's type. `input(prompt)` returns entered text as a string. Convert numeric text with `int(text)` or `float(text)`; the notes show `price = float(input("Price: ")); print(price * 1.1)`.

## Summary example (P01)

Expected output:

```json
{
  "course_id": "CCA-PY-101",
  "course_name": "Python Fundamentals",
  "topic": "Reading input and converting types",
  "summary_points": [
    "input(prompt) returns the text entered by the learner as a string.",
    "Convert numeric text to a whole number with int(text) or to a decimal number with float(text).",
    "A conversion succeeds only when the text is a valid representation for that numeric type."
  ],
  "outcome_ids": ["CCA-PY-101-CO4"],
  "sources": [{"source_id": "PY101-S05", "line_start": 35, "line_end": 40}]
}
```

## Practice question examples (P02)

Expected output:

```json
{
  "course_id": "CCA-PY-101",
  "topic": "Types and input conversion",
  "questions": [
    {
      "question_id": "Q-PY101-01",
      "question_text": "What type is 2.5, and which expression can report the type of a value?",
      "course_outcome_id": "CCA-PY-101-CO2",
      "difficulty": "introductory",
      "expected_answer_outline": "2.5 is a float; type(2.5) reports its type.",
      "sources": [{"source_id": "PY101-S02", "line_start": 10, "line_end": 17}]
    },
    {
      "question_id": "Q-PY101-02",
      "question_text": "What type of value does input(\"Price: \") return, and which conversion in the notes would make entered decimal price text numeric?",
      "course_outcome_id": "CCA-PY-101-CO4",
      "difficulty": "practice",
      "expected_answer_outline": "input returns a string; float(text) converts valid decimal text to a float.",
      "sources": [{"source_id": "PY101-S05", "line_start": 35, "line_end": 40}]
    }
  ]
}
```

## Model answer example (P03)

Question `Q-PY101-02`: What type does `input` return, and how can entered decimal price text be converted?

Expected output:

```json
{
  "question_id": "Q-PY101-02",
  "course_outcome_id": "CCA-PY-101-CO4",
  "answer_text": "input returns a string. Convert valid decimal price text with float(text), for example price = float(input(\"Price: \" )).",
  "reasoning": "The notes state that input returns text as a string and demonstrate converting a price input with float().",
  "sources": [{"source_id": "PY101-S05", "line_start": 35, "line_end": 40}]
}
```

## Answer verification example (P04)

Proposed answer for `Q-PY101-02`: “`input` returns a string; `float(text)` converts valid decimal text to a float.”

Expected output:

```json
{
  "question_id": "Q-PY101-02",
  "course_outcome_id": "CCA-PY-101-CO4",
  "verdict": "Correct",
  "claim_checks": [
    {
      "claim": "input returns a string",
      "status": "supported",
      "explanation": "The note states that input returns what the learner types as a string."
    },
    {
      "claim": "float(text) converts valid decimal text to a float",
      "status": "supported",
      "explanation": "The note identifies float(text) for decimal numbers and gives a price-input example."
    }
  ],
  "sources": [{"source_id": "PY101-S05", "line_start": 35, "line_end": 40}],
  "explanation": "Both material claims are supported by the cited lines."
}
```

## Course outcome mapping example (P05)

Expected output for both sample questions:

```json
{
  "course_id": "CCA-PY-101",
  "mappings": [
    {
      "question_id": "Q-PY101-01",
      "course_outcome_id": "CCA-PY-101-CO2",
      "mapping_status": "mapped",
      "alignment_reason": "The question checks recognition of a float value and use of type(), both included in CO2.",
      "sources": [{"source_id": "PY101-S02", "line_start": 10, "line_end": 17}]
    },
    {
      "question_id": "Q-PY101-02",
      "course_outcome_id": "CCA-PY-101-CO4",
      "mapping_status": "mapped",
      "alignment_reason": "The question checks input conversion to a numeric type, as required by CO4.",
      "sources": [{"source_id": "PY101-S05", "line_start": 35, "line_end": 40}]
    }
  ],
  "uncovered_outcome_ids": ["CCA-PY-101-CO1", "CCA-PY-101-CO3"]
}
```
