# Problem Canvas — CodeCraft Academy (Case Study 79, Variant D)

## 1. User

Beginner Python learners and instructors at CodeCraft Academy in Pune, using six coding courses: Python Fundamentals, Python Control Flow, Python Data Structures, Python Functions, Python Object-Oriented Programming, and Python File Handling and Exceptions.

## 2. Input

Fictional Python lesson notes for the six courses in `02_Course_Materials`, indexed by the master course catalogue. The notes include course outcomes and stable source IDs with numbered lines for evidence.

## 3. Output

A revision pack containing concise course summaries, practice questions with model answers, course-outcome mappings for every question, and source evidence with a verification verdict for each answer.

## 4. Pain Point

Learners and instructors need to know whether questions generated from the lesson notes cover all course outcomes. Without an explicit mapping, an outcome may be omitted or a question may not assess its intended learning objective.

## 5. Success Measure

- The material set covers all six catalogue courses and their listed course outcomes.
- Every generated question is mapped to at least one identified course outcome; no question is left unmapped.
- A coverage check can identify whether each course outcome has at least one mapped question and show any uncovered outcome.
- Every model answer is checked against cited source IDs and numbered lines and receives a verification verdict before inclusion.
- The final revision pack is approved by a human reviewer before it is treated as ready for learners.

These are acceptance criteria for the proposed workflow, not reported achieved results.

## 6. Risk

A generated question may be incorrectly mapped, miss an outcome, or assess only part of an outcome. A model answer may add unsupported information or misread a source. Missing, weak, or mismatched source evidence can make verification unreliable. Human review is needed to resolve these issues before the revision pack is approved.
