# Workflow Map — CodeCraft Academy

## Four-stage workflow

### Stage 1: Approved course notes.

- **Input:** The master course catalogue and six fictional Python course note files in `02_Course_Materials`, including course outcomes, stable source IDs, and numbered lines.
- **Output:** The approved source set and an outcome inventory for all six courses.
- **Validation gate 1:** Confirm that all six catalogue courses and their outcomes are present, notes are the approved source version, and source IDs and numbered evidence lines are available. If the check fails, correct or complete the source material, then repeat this gate before proceeding.

### Stage 2: Summarise and generate questions.

- **Input:** The approved notes and outcome inventory from Stage 1.
- **Output:** Course summaries; practice questions and proposed model answers; and a mapping that assigns every question at least one course ID and course outcome ID.
- **Validation gate 2:** Check that every question has an outcome mapping and that every course outcome is covered by at least one question. If any mapping is missing or an outcome is uncovered, revise the summaries/questions/mappings and repeat this gate.

### Stage 3: Check generated answers against original notes.

- **Input:** The generated questions, proposed model answers, outcome mappings, and original approved notes.
- **Output:** Each answer paired with source evidence (source ID and numbered lines) and one verification verdict: **Correct**, **Partly Correct**, **Wrong**, or **Unverifiable**. Record why the verdict applies.
- **Validation gate 3:** Confirm that each answer has relevant source evidence and exactly one verdict, and that the verdict agrees with the cited notes. If evidence is missing or the answer is unsupported or inaccurate, revise the generated item or mapping and recheck it; if the source is inadequate, return it for source correction and approval at Stage 1. A human reviewer examines unresolved or partly supported items before Stage 4.

### Stage 4: Prepare the revision pack.

- **Input:** Summaries and mapped questions that passed Gate 2, plus answers, evidence, and verdicts that passed Gate 3 and human review.
- **Output:** A compiled revision pack grouped by course and outcome, with the source evidence and verification verdict shown alongside each model answer.
- **Validation gate 4:** Check that the pack contains all six courses, all outcomes have mapped questions, and each included answer retains its evidence and verdict. The human reviewer approves the complete pack. If the check or review fails, return the affected content to Stage 2 or Stage 3 for correction, then rebuild and recheck the pack. Only the human-approved pack is the **Final Approved Revision Pack**.

## Mermaid flowchart

```mermaid
flowchart TD
    S1["Stage 1: Approved course notes<br/>Input: catalogue and six note files<br/>Output: approved sources and outcome inventory"] --> G1{"Validation gate 1<br/>Six courses, outcomes, source IDs and numbered lines present?"}
    G1 -- Pass --> S2["Stage 2: Summarise and generate questions<br/>Input: approved sources and outcome inventory<br/>Output: summaries, questions, proposed answers, question-to-outcome mappings"]
    G1 -- Fail --> R1["Correct or complete source material and repeat Stage 1 check"] --> S1
    S2 --> G2{"Validation gate 2<br/>Every question mapped and every outcome covered?"}
    G2 -- Pass --> S3["Stage 3: Check generated answers against original notes<br/>Input: questions, answers, mappings and original notes<br/>Output: source IDs and numbered lines plus verdict: Correct, Partly Correct, Wrong or Unverifiable"]
    G2 -- Fail --> R2["Revise questions or mappings and repeat Stage 2 check"] --> S2
    S3 --> G3{"Validation gate 3<br/>Evidence and verdict recorded and supported?"}
    G3 -- Answer or evidence needs correction --> R3["Revise generated answer or evidence and repeat check"] --> S3
    G3 -- Source inadequate --> R3a["Correct source material and repeat approval check"] --> S1
    G3 -- Pass --> H["Human-review checkpoint<br/>Review evidence, verdicts and unresolved items"]
    H -- Question or mapping needs correction --> R4["Revise question or mapping"] --> S2
    H -- Answer or evidence needs correction --> R4a["Revise answer or evidence"] --> S3
    H -- Reviewed --> S4["Stage 4: Prepare the revision pack<br/>Input: checked summaries, mapped questions, answers and evidence<br/>Output: compiled pack grouped by course and outcome"]
    S4 --> G4{"Validation gate 4<br/>All six courses, outcome coverage, evidence and verdicts present? Human approval?"}
    G4 -- Fail --> R5["Correct affected content, rebuild and repeat final review"] --> S4
    G4 -- Pass --> F["FINAL APPROVED REVISION PACK"]
```

## Justification

- **Stages:** Stage 1 establishes a controlled source and outcome inventory. Stage 2 creates summaries and questions tied to outcomes. Stage 3 checks answers against original notes and records evidence and verdicts. Stage 4 assembles only checked material into a usable revision pack.
- **Validation gates:** Each gate catches a different failure before it can flow forward: incomplete sources, missing question-to-outcome links or outcome coverage, unsupported answers, and an incomplete or unapproved final pack. Failed checks route material back for correction and rechecking.
- **Human review:** A reviewer can judge whether cited passages actually support an answer, resolve partly supported or unverifiable items, and approve the learner-facing pack.
- **Business question:** Comparing the outcome inventory with question mappings shows whether every course outcome has at least one question, and identifies any gap for correction before approval.
