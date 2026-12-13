# Python Fundamentals

Course ID: CCA-PY-101  
Description: A beginner introduction to Python syntax, values, variables, input, and basic expressions.

## Course Outcomes

- CO1: Given a short requirement, write and run a Python script that prints at least three correctly formatted values.
- CO2: Declare variables using appropriate `int`, `float`, `str`, and `bool` values, and identify each value's type.
- CO3: Use arithmetic, comparison, and logical operators to compute and explain the result of at least four expressions.
- CO4: Convert user input to a numeric type and produce a correctly formatted result for a supplied example.

## Lesson Notes

### PY101-S01 — A first script

0001 | A Python program is a sequence of instructions interpreted by the Python runtime.
0002 | `print(value)` writes a readable representation of a value to standard output.
0003 | A string is text enclosed in matching single or double quotation marks.
0004 | Example: `print("Welcome to CodeCraft")` displays `Welcome to CodeCraft`.
0005 | Separate arguments to `print` with commas to display several values with spaces between them.
0006 | Example: `print("Learner:", "Mina", "Level:", 1)` displays `Learner: Mina Level: 1`.
0007 | Comments begin with `#`; Python ignores the comment text when running the program.
0008 | Example: `# show a progress message` documents why the next instruction exists.
0009 | Use descriptive output labels so a person can understand the result without reading the code.

### PY101-S02 — Values, types, and variables

0010 | A value is a piece of data; its type describes the operations that make sense for it.
0011 | `int` represents whole numbers such as `7`; `float` represents decimal numbers such as `2.5`.
0012 | `str` represents text such as `"Ada"`; `bool` represents either `True` or `False`.
0013 | A variable is a name that refers to a value. Assign with `=`: `score = 12`.
0014 | Names can contain letters, digits, and underscores, but cannot begin with a digit.
0015 | Python is case-sensitive: `score` and `Score` are different names.
0016 | `type(value)` reports the value's type, for example `type(2.5)` is `float`.
0017 | Example: `name = "Ari"; lessons = 3; print(name, lessons, type(lessons))`.
0018 | Choose names that describe meaning, such as `minutes_practised`, rather than `x`.

### PY101-S03 — Arithmetic expressions

0019 | An expression combines values and operators to produce a value.
0020 | `+`, `-`, and `*` perform addition, subtraction, and multiplication.
0021 | `/` performs division and produces a `float`; `//` gives the floor quotient.
0022 | `%` gives the remainder, and `**` raises a number to a power.
0023 | Parentheses make evaluation order explicit; exponentiation happens before multiplication and addition.
0024 | Example: `total = 3 * (4 + 2)` gives `18`; `17 % 5` gives `2`.
0025 | Example: `minutes = 95; hours = minutes // 60; remainder = minutes % 60` gives 1 hour and 35 minutes.
0026 | Dividing by zero raises an error, so check that a divisor is nonzero when it may vary.

### PY101-S04 — Comparisons and Boolean logic

0027 | A comparison checks a relationship and produces a Boolean value.
0028 | `==`, `!=`, `<`, `<=`, `>`, and `>=` mean equal, not equal, less, at most, greater, and at least.
0029 | Use `==` to compare values; a single `=` assigns a value to a variable.
0030 | `and` is true when both conditions are true; `or` is true when either condition is true.
0031 | `not` reverses a Boolean value. Parentheses can clarify combined conditions.
0032 | Example: `age = 16; can_join = age >= 13 and age <= 18` gives `True`.
0033 | Example: `has_ticket = False; print(not has_ticket)` displays `True`.
0034 | Comparisons are useful for expressing requirements such as a score being at least 50.

### PY101-S05 — Reading input and converting types

0035 | `input(prompt)` displays a prompt and returns what the person types as a string.
0036 | Convert numeric text with `int(text)` for whole numbers or `float(text)` for decimals.
0037 | Conversion succeeds only when the text has a valid representation, such as `int("8")`.
0038 | Example: `name = input("Name: "); print("Hello,", name)` greets the entered name.
0039 | Example: `price = float(input("Price: ")); print(price * 1.1)` calculates a 10% increase.
0040 | Keep input, conversion, calculation, and output as distinct steps while learning; this makes errors easier to locate.

### PY101-S06 — Formatting a result

0041 | An f-string begins with `f` and places expressions inside braces, such as `f"Hi, {name}"`.
0042 | A format specifier can control decimal places: `f"{amount:.2f}"` shows two digits after the decimal point.
0043 | Example: `items = 3; unit_price = 2.5; total = items * unit_price`.
0044 | Example continuation: `print(f"{items} items cost ${total:.2f}")` displays `3 items cost $7.50`.
0045 | Formatting changes how a value is displayed; it does not change the stored numeric value.

### PY101-S07 — Trace and improve a small script

0046 | To trace a script, write down each variable's value after every assignment.
0047 | Example: `start = 4; start = start + 3; print(start)` displays `7` because the second assignment uses the old value.
0048 | A useful beginner check is to predict the output before running a short script.
0049 | When output is wrong, inspect the input type, operator, variable name, and formatting in that order.
0050 | A short script should use consistent indentation and one clear instruction per line.
