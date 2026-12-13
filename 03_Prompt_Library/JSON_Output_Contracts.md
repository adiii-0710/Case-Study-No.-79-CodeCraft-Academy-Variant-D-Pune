# JSON Output Contracts

All examples below are syntactically valid JSON. Line references are inclusive and refer to the numbered lines in the source-note section named by `source_id`. IDs must match the course catalogue and notes. Use `null` only where a field explicitly allows it; do not replace missing evidence with an invented citation.

## 1. Topic Summary

### Fields

- `course_id` (string): Catalogue course ID.
- `course_name` (string): Catalogue course title.
- `topic` (string): Topic being summarised.
- `summary_points` (array of strings): Concise, note-supported explanations.
- `outcome_ids` (array of strings): Course outcome IDs supported by the summary.
- `sources` (array): Evidence for summary points; each object has `source_id` (string), `line_start` (integer), and `line_end` (integer).

### Example

```json
{
  "course_id": "CCA-PY-104",
  "course_name": "Python Functions",
  "topic": "Returning a result",
  "summary_points": [
    "return sends a value to the caller and ends the function call.",
    "print displays a value; it does not make that value the function result."
  ],
  "outcome_ids": ["CCA-PY-104-CO2"],
  "sources": [
    {"source_id": "PY104-S03", "line_start": 13, "line_end": 18}
  ]
}
```

## 2. Practice Questions

### Fields

- `course_id` (string): Catalogue course ID.
- `topic` (string): Topic assessed.
- `questions` (array): One object per question.
- `question_id` (string): Unique ID within the generated set.
- `question_text` (string): Learner-facing prompt.
- `course_outcome_id` (string): Required ID of at least one outcome assessed by this question.
- `difficulty` (string): Beginner-friendly label such as `introductory` or `practice`.
- `expected_answer_outline` (string): Brief indication of expected evidence in an answer.
- `sources` (array): Source ID and inclusive numbered line range supporting the question.

### Example

```json
{
  "course_id": "CCA-PY-101",
  "topic": "Values and types",
  "questions": [
    {
      "question_id": "Q-PY101-01",
      "question_text": "What type is 2.5, and which expression can report a value's type?",
      "course_outcome_id": "CCA-PY-101-CO2",
      "difficulty": "introductory",
      "expected_answer_outline": "Identify float and show type(2.5).",
      "sources": [{"source_id": "PY101-S02", "line_start": 10, "line_end": 17}]
    }
  ]
}
```

## 3. Model Answer

### Fields

- `question_id` (string): ID of the question being answered.
- `course_outcome_id` (string): Outcome the question maps to.
- `answer_text` (string): Beginner-level answer.
- `reasoning` (string): Short explanation of why the answer follows from the notes.
- `sources` (array): Supporting source ID and inclusive numbered line range.

### Example

```json
{
  "question_id": "Q-PY104-01",
  "course_outcome_id": "CCA-PY-104-CO2",
  "answer_text": "return sends a value back to the caller and ends that function call. print displays a value. A function without an explicit return returns None.",
  "reasoning": "The notes define return as the function result and contrast it with print, which displays a value.",
  "sources": [{"source_id": "PY104-S03", "line_start": 13, "line_end": 18}]
}
```

## 4. Verification Result

### Fields

- `question_id` (string): ID of the answered question.
- `course_outcome_id` (string): Outcome associated with the question.
- `verdict` (string): Exactly one of `Correct`, `Partly Correct`, `Wrong`, or `Unverifiable`.
- `claim_checks` (array): Claim-level checks with `claim` (string), `status` (string), and `explanation` (string).
- `sources` (array): Source ID and inclusive numbered line range used as evidence; can be empty only when no evidence is available.
- `explanation` (string): Overall reason for the verdict.

### Example

```json
{
  "question_id": "Q-PY104-01",
  "course_outcome_id": "CCA-PY-104-CO2",
  "verdict": "Correct",
  "claim_checks": [
    {
      "claim": "return sends a value to the caller and ends the call",
      "status": "supported",
      "explanation": "This matches the lesson definition."
    },
    {
      "claim": "print displays a value",
      "status": "supported",
      "explanation": "The lesson explicitly distinguishes printing from returning."
    }
  ],
  "sources": [{"source_id": "PY104-S03", "line_start": 13, "line_end": 18}],
  "explanation": "The answer's material claims are supported by the cited lesson lines."
}
```

## 5. Course Outcome Mappings

### Fields

- `course_id` (string): Catalogue course ID.
- `mappings` (array): One record for every generated question.
- `question_id` (string): Generated question ID.
- `course_outcome_id` (string): Required valid outcome ID assessed by the question.
- `mapping_status` (string): Must be `mapped` for every question in the returned accepted-question set. Revise or exclude a question with no defensible outcome fit before returning the set; never use a fabricated outcome ID.
- `alignment_reason` (string): Brief explanation of the relationship between the task and outcome.
- `sources` (array): Source ID and inclusive numbered line range supporting the alignment.
- `uncovered_outcome_ids` (array of strings): Outcomes with no mapped question in this question set.

### Example

```json
{
  "course_id": "CCA-PY-101",
  "mappings": [
    {
      "question_id": "Q-PY101-01",
      "course_outcome_id": "CCA-PY-101-CO2",
      "mapping_status": "mapped",
      "alignment_reason": "The question asks learners to identify a value's type and use type(), both in CO2.",
      "sources": [{"source_id": "PY101-S02", "line_start": 10, "line_end": 17}]
    }
  ],
  "uncovered_outcome_ids": ["CCA-PY-101-CO1", "CCA-PY-101-CO3", "CCA-PY-101-CO4"]
}
```
