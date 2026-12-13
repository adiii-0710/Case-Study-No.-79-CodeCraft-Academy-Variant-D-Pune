# Viva Questions and Suggested Answers

1. **What is the project's business question?**  
   Whether generated practice questions cover the course outcomes across six fictional Python courses.

2. **Why keep source IDs and numbered lines?**  
   They let a reviewer trace a generated claim to the exact lesson section and check whether evidence supports it.

3. **What do P01–P05 do?**  
   P01 summarizes a topic; P02 generates questions; P03 drafts answers; P04 verifies claims against notes; P05 maps questions to outcomes and reveals coverage gaps.

4. **What is the source of truth?**  
   The approved original lesson notes and course catalogue. Model output is a draft.

5. **What is the difference between `Wrong` and `Unverifiable`?**  
   Wrong conflicts with the provided evidence; Unverifiable lacks adequate supporting evidence or cites a source that cannot be found.

6. **What happened in Q04?**  
   The historical example used `int(8)`, which does not demonstrate converting the string returned by `input()`. The notes use `int("8")`. The historical answer was Partly Correct; the corrected answer was Correct.

7. **Did the 30 cases all pass?**  
   No. The initial VC-07–VC-30 batch had 22 independent passes and two failures, VC-14 and VC-17. P03 V3/P04 V2 later accepted corrected answers for both; VC-17’s first V3 answer remained Partly Correct due to an unsupported rationale. VC-09/VC-11 passed logic review, but original code syntax remains NOT VERIFIED. VC-01–06 are prior reviewed regression records, not reruns.

8. **Did P03 V2 fix the two failures?**  
   No. P03 V2 repeated the input/code and trace inconsistencies. P03 V3 corrected VC-14, and VC-17 was corrected after P04 identified an unsupported rationale in the first V3 answer. These case-specific retests do not establish broad improvement.

9. **What happens before publication?**  
   Teacher review and approval remain pending. VC-09/VC-11 syntax is unverified because the original code was not retained; ten reliability requests shared one conversation; productivity was not measured; and Excel dropdown interaction was not tested in Excel.

10. **Were productivity gains measured?**  
    No. There are no matched manual and AI-assisted timings, so no productivity improvement is claimed.

11. **Why use synthetic data?**  
    It avoids exposing learner information and keeps the validation inputs reproducible.

12. **What is the main limitation of a source-grounded AI tool?**  
    It can still misread or contradict the sources; citations help trace claims but do not replace independent review.
