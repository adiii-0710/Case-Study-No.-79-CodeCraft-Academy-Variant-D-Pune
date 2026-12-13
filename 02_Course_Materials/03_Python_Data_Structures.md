# Python Data Structures

Course ID: CCA-PY-103  
Description: Store, retrieve, update, and traverse groups of related Python data.

## Course Outcomes

- CO1: Create and index a list, then update, append, and remove an item while showing the resulting list.
- CO2: Select a tuple, set, or list for a stated use and explain its relevant property.
- CO3: Create a dictionary that maps at least three keys to values and retrieve or update a value by key.
- CO4: Traverse a collection to calculate a count or total and explain the accumulator's initial value.

## Lesson Notes

### PY103-S01 — Lists and indexing

0001 | A list is an ordered, mutable collection written with square brackets.
0002 | Example: `colors = ["blue", "gold", "green"]` stores three strings in order.
0003 | Indexing starts at 0: `colors[0]` is `"blue"`; `colors[2]` is `"green"`.
0004 | `len(colors)` returns the number of items, which is 3 in the example.
0005 | Negative indexes count from the end: `colors[-1]` is the last item.
0006 | Assign to an index to replace an item: `colors[1] = "silver"`.
0007 | An index must refer to an existing position; `colors[3]` raises `IndexError` for a three-item list.

### PY103-S02 — Changing and slicing lists

0008 | `append(item)` adds one item at the end; `insert(index, item)` places an item at a position.
0009 | `remove(value)` removes the first matching value; `pop(index)` removes and returns an item.
0010 | Example: `scores = [7, 8]; scores.append(9)` changes the list to `[7, 8, 9]`.
0011 | Example: `last = scores.pop()` makes `last` equal 9 and leaves `[7, 8]`.
0012 | A slice `items[start:stop]` selects from `start` up to but not including `stop`.
0013 | Example: `[10, 20, 30, 40][1:3]` produces `[20, 30]`.
0014 | Slices create a new list; the original list is not shortened by reading a slice.

### PY103-S03 — Tuples and sets

0015 | A tuple is an ordered collection that cannot be changed after creation.
0016 | Example: `point = (4, 7)` stores an x-coordinate and y-coordinate together.
0017 | Tuple indexing works like list indexing, so `point[0]` is 4.
0018 | A set stores unique values and is useful for membership checks or removing duplicates.
0019 | Example: `unique_tags = {"python", "loops", "python"}` contains `"python"` once.
0020 | Set display order is not a promise; do not use a set when position matters.
0021 | Use a list for an ordered sequence that may change, a tuple for a fixed group, and a set for uniqueness.

### PY103-S04 — Dictionaries

0022 | A dictionary maps unique keys to values and is written with braces and key-value pairs.
0023 | Example: `learner = {"name": "Nila", "points": 14, "active": True}`.
0024 | Retrieve by key with `learner["name"]`; this returns `"Nila"`.
0025 | Assign to an existing key to update it: `learner["points"] = 15`.
0026 | Assign to a new key to add a pair: `learner["unit"] = 2`.
0027 | `get(key, fallback)` safely provides a fallback if a key is absent, such as `learner.get("team", "unassigned")`.
0028 | A missing key used with square brackets raises `KeyError`.

### PY103-S05 — Traversing collections

0029 | A `for` loop can visit each item in a list, tuple, or set.
0030 | Example: `total = 0`; for `score` in `[4, 6, 10]`, add `score` to `total`; the final total is 20.
0031 | `enumerate(items)` supplies both an index and an item: `for index, color in enumerate(colors): ...`.
0032 | `dict.items()` supplies key-value pairs, for example `for name, points in learner.items(): print(name, points)`.
0033 | Use the collection's values directly when a position is not needed; this is easier to read than manual indexes.

### PY103-S06 — Counting and filtering

0034 | A counter begins at 0 and increases when an item meets a condition.
0035 | Example: count passing marks with `count = 0`; for each `mark` in `[42, 68, 75]`, increase count if `mark >= 50`; result: 2.
0036 | A filter keeps only items that satisfy a condition, often by appending them to a new list.
0037 | Example: `even = []`; for each `n` in `[1, 2, 3, 4]`, append `n` when `n % 2 == 0`; result: `[2, 4]`.
0038 | Decide whether a task asks for a total, count, or filtered collection before choosing the accumulator.

### PY103-S07 — Choosing a structure and avoiding surprises

0039 | Pick a structure according to the operations needed: ordering, changeability, uniqueness, or key lookup.
0040 | Lists are mutable, so assigning `other = colors` makes both names refer to the same list.
0041 | Example: after `other = colors; other.append("red")`, `"red"` also appears in `colors`.
0042 | `copy()` makes a shallow list copy: `other = colors.copy()` creates a separate outer list.
0043 | Check boundary indexes, empty collections, and absent dictionary keys when tracing a data task.
