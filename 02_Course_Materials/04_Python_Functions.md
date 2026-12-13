# Python Functions

Course ID: CCA-PY-104  
Description: Package reusable behavior into functions with parameters, return values, and clear scope.

## Course Outcomes

- CO1: Define and call a function with at least two parameters to produce a result for a supplied example.
- CO2: Return a value from a function and distinguish it from printing that value.
- CO3: Use a default parameter and a keyword argument to call a function with an optional setting.
- CO4: Trace local and global names in a function and identify which assignments change caller-visible state.

## Lesson Notes

### PY104-S01 — Defining and calling a function

0001 | A function is a named block of code that can be called to perform a task.
0002 | Define one with `def`, a name, parentheses, and a colon; indent its body.
0003 | Example: `def greet():` followed by an indented `print("Hello")` defines a function.
0004 | The definition creates the function; `greet()` calls it and runs its body.
0005 | Function names should describe the action, such as `display_menu` or `calculate_area`.
0006 | A function can keep a repeated operation in one place so future changes are made once.

### PY104-S02 — Parameters and arguments

0007 | A parameter is a name in a function definition; an argument is a value supplied by a caller.
0008 | Example: `def greet(name): print(f"Hello, {name}")`; `greet("Ira")` passes `"Ira"` as the argument.
0009 | A function can have multiple parameters, separated by commas.
0010 | Example: `def rectangle_area(width, height): return width * height`.
0011 | Calling `rectangle_area(3, 5)` supplies 3 for `width` and 5 for `height`, producing 15.
0012 | Positional arguments match parameters by order; provide the expected number unless defaults exist.

### PY104-S03 — Returning a result

0013 | `return expression` sends a value back to the caller and ends that function call.
0014 | Example: `def double(number): return number * 2`; `answer = double(6)` stores 12.
0015 | `print` displays a value; `return` makes a value available to code that called the function.
0016 | A function with no explicit `return` returns `None`.
0017 | Example: `def show_double(number): print(number * 2)` displays 12 for input 6 but does not return 12.
0018 | Return results when another part of the program should use them in a later calculation.

### PY104-S04 — Defaults and keyword arguments

0019 | A default parameter value is used when the caller omits that argument.
0020 | Example: `def greet(name, greeting="Hello"): return f"{greeting}, {name}"`.
0021 | `greet("Maya")` returns `"Hello, Maya"`; `greet("Maya", "Welcome")` returns `"Welcome, Maya"`.
0022 | A keyword argument names its parameter: `greet(name="Maya", greeting="Hi")`.
0023 | Parameters with defaults follow required parameters in a function definition.
0024 | Use keyword arguments when they make a call's meaning clearer.

### PY104-S05 — Local names and scope

0025 | Scope is the region of code where a name can be used.
0026 | A parameter and a variable assigned inside a function are local to that function by default.
0027 | Example: `def make_label(item): label = f"Item: {item}"; return label` uses local names `item` and `label`.
0028 | Calling the example returns a label, but the local name `label` is not available outside the function.
0029 | A global name is defined outside functions; reading it inside a function is possible, but changing globals is usually harder to reason about.
0030 | Prefer passing needed values as parameters and returning results explicitly.

### PY104-S06 — Decomposition and docstrings

0031 | Decomposition means breaking a larger task into smaller named functions.
0032 | A helper function should have one clear responsibility, such as validating a score or formatting a report line.
0033 | A docstring is a string at the start of a function body that explains its purpose.
0034 | Example: `def square(n):` then `"""Return n multiplied by itself."""` then `return n * n`.
0035 | Keep input and output decisions at the program boundary when a function is meant to calculate reusable results.

### PY104-S07 — Tracing function calls

0036 | To trace a call, record each argument, its matching parameter, local assignments, and the returned value.
0037 | Example: `def add_tax(price, rate): return price * (1 + rate)`; `add_tax(10, 0.1)` returns 11.0.
0038 | A return statement stops the current function, even if more lines appear after it.
0039 | If a function prints but the caller receives `None`, check whether the body uses `print` instead of `return`.
0040 | Test a function mentally with a typical input, a boundary input, and an input that could expose an assumption.
