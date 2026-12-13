# CodeCraft Academy – AI Study Material & Revision Assistant

**Case Study No. 79 | AI Tools & Prompt Engineering**

An AI-powered study material and revision assistant designed for CodeCraft Academy, a fictional educational institution. The project uses prompt engineering and AI-assisted document analysis to generate study materials, create practice questions, verify answers against approved course notes, and prepare structured revision resources.

## Project Overview

Students often struggle to revise large amounts of course material and identify which topics and learning outcomes they need to practise.

CodeCraft Academy addresses this problem through a structured AI-assisted workflow that transforms approved Python course notes into summaries, practice questions, verified answers, and revision packs.

A key requirement is ensuring that every generated question maps to a specific Course Outcome (CO).

## Objectives

- Generate concise summaries from approved course notes.
- Create topic-based practice questions.
- Generate model answers grounded in the original learning material.
- Verify generated answers against their source notes.
- Map every question to a relevant Course Outcome.
- Prepare structured revision packs.
- Evaluate reliability, responsible AI considerations, and tool effectiveness.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| ChatGPT | Prompt development, content generation, and answer verification |
| NotebookLM | Document-grounded research and source-based checking |
| Markdown | Documentation and prompt templates |
| Microsoft Excel | Verification audit and validation tracking |
| Python | Code examples and validation checks |
| PDF | Final project report |

## Course Coverage

The project includes six Python courses:

1. Python Fundamentals
2. Python Control Flow
3. Python Data Structures
4. Python Functions
5. Python Object-Oriented Programming
6. Python File Handling and Exceptions

**Total coverage: 24 Course Outcomes across six courses.**

## Workflow

The project follows a four-stage workflow:

1. **Course Material Preparation** – Organise and approve source notes.
2. **Content Generation** – Generate summaries and practice questions.
3. **Answer Verification** – Check model answers against original notes and map questions to course outcomes.
4. **Revision Pack Preparation** – Compile reviewed questions, answers, and source references into revision material.

Human review remains an important checkpoint before learning materials are treated as approved.

## Prompt Engineering

The project uses structured prompts built around six components:

- Role
- Context
- Task
- Constraints
- Examples
- Output Format

Five reusable prompt templates cover summarisation, question generation, model answer generation, answer verification, and course outcome mapping.

Prompt versions are documented to track improvements and preserve earlier results.

## Validation and Results

The validation suite contains **30 documented test cases**.

- All 24 course outcomes have accepted, source-backed answer evidence.
- VC-14 and VC-17 were corrected and successfully retested.
- Ten repeated reliability requests returned Correct, although they shared one NotebookLM conversation and are not independent fresh-context trials.
- VC-09 and VC-11 passed logic review, but their original generated code syntax remains unverified.

Validation results and limitations are documented rather than presenting unverified results as successful tests.

## Responsible AI

The project considers:

- Accuracy and hallucination risks
- Source attribution and traceability
- Privacy and safe use of synthetic learning data
- Copyright considerations
- Transparency about AI-generated content
- Human oversight and teacher approval

The revision pack remains subject to teacher review and approval.

## Repository Structure

```text
CodeCraft-Academy/
│
├── 01_Problem_Canvas/
├── 02_Course_Materials/
├── 03_Prompt_Library/
├── 04_Working_Solution/
├── 05_Validation/
├── 06_Tool_Comparison/
├── 07_Responsible_AI/
├── 08_Productivity/
└── 09_Final_Submission/
```

## Key Deliverables

- Problem Canvas and Workflow Map
- Six Python course materials
- Prompt Library and Prompt Version History
- JSON Output Contracts
- Working Revision Pack
- Verification Audit Workbook
- Validation Case Matrix and Execution Log
- Course Outcome Coverage Matrix
- Tool Comparison
- Responsible AI Review
- Productivity Analysis
- Final PDF Report
- Demo Script and Viva Questions
- AI Usage Disclosure

## Project Status

**Development and documentation completed – ready for instructor review.**

Teacher approval is pending. Some additional verification limitations are documented in the final audit.

## Academic Use Disclaimer

This project was developed as part of an academic case study on AI tools and prompt engineering. AI-generated content was checked against the supplied course materials, and the project documents the validation process, limitations, and need for human oversight.

## Author

**Aditya Khare**  
B.Tech – Computer Science and Engineering

---

*Built through structured prompt engineering, source-grounded verification, and responsible AI practices.*
