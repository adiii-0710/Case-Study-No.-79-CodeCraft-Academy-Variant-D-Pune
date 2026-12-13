# Python Control Flow

Course ID: CCA-PY-102  
Description: Make programs choose actions and repeat work using conditions and loops.

## Course Outcomes

- CO1: Write an `if`/`elif`/`else` chain that classifies a supplied numeric value into the stated cases.
- CO2: Use a `for` loop and `range` to process a stated number of values and verify the iteration count.
- CO3: Use a `while` loop with an update that terminates for a stated input and explain its stopping condition.
- CO4: Apply `break` or `continue` to a loop and predict which iterations are skipped or ended.

## Lesson Notes

### PY102-S01 — Conditions and indentation

0001 | Control flow is the order in which a program's instructions run.
0002 | A condition is an expression whose result is `True` or `False`.
0003 | An `if` statement runs its indented body only when its condition is true.
0004 | Python uses indentation, conventionally four spaces, to mark a block of code.
0005 | Example: `temperature = 19` followed by `if temperature > 25: print("Warm")`.
0006 | In a file, put the `print` on the next line and indent it four spaces under the `if`.
0007 | A colon ends the `if` header; leaving it out causes a syntax error.

### PY102-S02 — Choosing among cases

0008 | `elif` adds another condition checked only if earlier conditions were false.
0009 | `else` provides a fallback body when no earlier branch matched.
0010 | Branches are checked from top to bottom, and at most one body in a chain runs.
0011 | Example: `score = 73`; classify as `"high"` for `score >= 80`, `"pass"` for `score >= 50`, else `"retry"`.
0012 | Put more specific or higher-threshold cases first to prevent a broad case from catching them early.
0013 | Example code: `if score >= 80: label = "high"` / `elif score >= 50: label = "pass"` / `else: label = "retry"`.
0014 | The example assigns `"pass"` for 73 because 73 is below 80 but at least 50.

### PY102-S03 — Combining and nesting decisions

0015 | Conditions may combine comparisons with `and`, `or`, and `not`.
0016 | Example: `if age >= 13 and has_permission: print("Enrolled")` requires both facts.
0017 | Nested `if` statements place one decision inside another indented block.
0018 | Use nesting when the second question matters only after the first is satisfied.
0019 | Example: first check `account_active`; inside that branch, check `balance >= fee` before printing `"Access granted"`.
0020 | A decision table with input cases and expected labels can reveal missing boundary cases.

### PY102-S04 — Repeating with `for` and `range`

0021 | A loop repeats a block; a `for` loop visits each item in an iterable sequence.
0022 | `range(stop)` produces integers starting at 0 and ending before `stop`.
0023 | `range(start, stop)` starts at `start`; `range(start, stop, step)` also sets the increment.
0024 | Example: `for day in range(1, 4): print(day)` prints 1, 2, and 3: three iterations.
0025 | The stop value is excluded, so `range(1, 4)` does not include 4.
0026 | Example: `total = 0; for value in [2, 4, 6]: total += value` leaves `total` equal to 12.
0027 | A loop variable takes the next item on each iteration; choose a name related to that item.

### PY102-S05 — Repeating with `while`

0028 | A `while` loop repeats as long as its condition remains true.
0029 | Update at least one value used by the condition so the loop can eventually stop.
0030 | Example: `count = 1; while count <= 3: print(count); count += 1` prints 1, 2, and 3.
0031 | In a normal script, put the loop body and increment on separate indented lines.
0032 | If `count += 1` is omitted in that example, the condition stays true and the loop does not finish.
0033 | Before running a `while` loop, identify its initial condition, update, and stopping value.

### PY102-S06 — Changing loop flow

0034 | `break` immediately exits the nearest enclosing loop.
0035 | `continue` skips the rest of the current iteration and moves to the next one.
0036 | Example: `for n in range(1, 6): if n == 4: break; print(n)` prints 1, 2, 3.
0037 | Example: skip even values with `if n % 2 == 0: continue`; later statements run only for odd values.
0038 | Use these statements sparingly; a clear loop condition is often easier to understand.

### PY102-S07 — Accumulators and loop tracing

0039 | An accumulator stores a running result, commonly starting at 0 for addition.
0040 | Example: `total = 0`; for each `price` in `[3, 5, 2]`, set `total = total + price`; the result is 10.
0041 | A counter tracks how many events occurred; increment it once for each matching event.
0042 | Trace a loop with columns for iteration, loop value, condition, and accumulator value.
0043 | Check an empty sequence too: a `for` loop over it runs zero times, leaving the initial accumulator unchanged.
