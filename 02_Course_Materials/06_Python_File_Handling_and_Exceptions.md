# Python File Handling and Exceptions

Course ID: CCA-PY-106  
Description: Read and write beginner-friendly text files and handle common errors with explicit exception handling.

## Course Outcomes

- CO1: Open a text file with a context manager and read all lines while preserving or removing line endings as required.
- CO2: Write a sequence of strings to a file using an explicit mode and explain whether old contents are kept.
- CO3: Handle a missing-file or invalid-number exception with a targeted `try`/`except` block.
- CO4: Describe the purpose of `finally` and choose an appropriate error message for a failed file task.

## Lesson Notes

### PY106-S01 — Paths and opening files

0001 | A file is data stored outside a running program, often under a path such as `notes.txt`.
0002 | `open(path, mode, encoding="utf-8")` returns a file object for reading or writing.
0003 | The mode `"r"` opens an existing file for reading; it does not create a missing file.
0004 | The mode `"w"` opens a file for writing and replaces its previous contents, creating it if needed.
0005 | The mode `"a"` appends new content to the end, creating the file if needed.
0006 | Use an explicit encoding such as UTF-8 so text is interpreted consistently.

### PY106-S02 — Reading with a context manager

0007 | A `with` statement manages a resource and closes it automatically when its indented block ends.
0008 | Example: `with open("notes.txt", "r", encoding="utf-8") as file:` then `text = file.read()`.
0009 | `read()` returns all remaining text as one string; `readline()` reads one line.
0010 | Iterating over a file visits one line at a time: `for line in file: print(line)`.
0011 | Text lines commonly end in `\n`; `line.rstrip("\n")` removes that line-ending character.
0012 | For large files, line-by-line iteration avoids loading the entire file into one string.
0013 | A read attempt on a missing path raises `FileNotFoundError`.

### PY106-S03 — Writing text

0014 | `write(text)` writes a string and does not add a newline automatically.
0015 | Example: `with open("summary.txt", "w", encoding="utf-8") as file:` then `file.write("Unit 1 complete\n")`.
0016 | Include `\n` when each written record should occupy its own line.
0017 | The `"w"` mode replaces existing contents, while `"a"` adds after existing contents.
0018 | Example: open `"progress.txt"` with `"a"` and write `"Reviewed loops\n"` to add a progress entry.
0019 | Choose a mode intentionally; opening with `"w"` can discard earlier text.

### PY106-S04 — Exceptions as error signals

0020 | An exception is an object Python raises when an operation cannot continue normally.
0021 | `FileNotFoundError` signals that a requested file path could not be found.
0022 | `ValueError` can occur when converting invalid numeric text, such as `int("many")`.
0023 | An unhandled exception stops the current flow and displays diagnostic information.
0024 | Error messages should tell the learner what action failed and what they can try next.

### PY106-S05 — Handling expected errors

0025 | A `try` block contains an operation that may raise an expected exception.
0026 | An `except SomeError:` block handles that specific error type if it occurs in the `try` block.
0027 | Example: `try: count = int(text)` / `except ValueError: print("Enter a whole number, such as 3.")`.
0028 | A targeted handler preserves visibility of unrelated programming errors.
0029 | Example file read: try `open("notes.txt", "r", encoding="utf-8")`; catch `FileNotFoundError` and explain that the notes file is missing.
0030 | Do not claim a failed operation succeeded; keep the success path separate from the error path.

### PY106-S06 — `else` and `finally`

0031 | An optional `else` block runs only when the `try` block completed without raising a handled exception.
0032 | An optional `finally` block runs whether the operation succeeded or raised an exception.
0033 | `with open(...)` already closes the file, so a `finally` block is usually unnecessary for closing that file.
0034 | `finally` is useful for cleanup that must occur after either success or failure.
0035 | Keep the `try` block focused on the operations expected to fail so the handler has a clear responsibility.

### PY106-S07 — A small safe file workflow

0036 | A simple workflow can read records, transform them, and write a result using separate clear steps.
0037 | Example: open `"scores.txt"` for reading with UTF-8, then loop over lines and convert each stripped line with `int`.
0038 | If the file is missing, report `"Could not find scores.txt; check the file name."` using `FileNotFoundError` handling.
0039 | If a line is not a valid whole number, report that the score file contains an invalid number using `ValueError` handling.
0040 | For a successful workflow, open `"totals.txt"` with `"w"` and write the calculated total plus a newline.
0041 | Document whether the workflow replaces output or appends so the file effect is predictable.

### PY106-S08 — Reasoning about file tasks

0042 | Before running a file operation, identify the path, mode, encoding, and expected existence of the path.
0043 | Trace both a success case and a likely failure case, such as a missing input file.
0044 | A context manager closes its file after the block, including when an exception occurs inside the block.
0045 | Use meaningful variable names such as `input_file`, `line`, and `total_scores` to make the workflow easier to review.
