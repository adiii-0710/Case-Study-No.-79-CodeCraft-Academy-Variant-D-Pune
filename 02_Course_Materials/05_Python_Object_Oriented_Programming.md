# Python Object-Oriented Programming

Course ID: CCA-PY-105  
Description: Model simple entities with classes, objects, attributes, methods, and controlled state changes.

## Course Outcomes

- CO1: Define a class with an initializer and create two instances with different attribute values.
- CO2: Write and call an instance method that reads or updates an object's state.
- CO3: Distinguish class attributes from instance attributes in a short example.
- CO4: Explain how encapsulation and inheritance support a supplied beginner-level design.

## Lesson Notes

### PY105-S01 — Classes and objects

0001 | A class describes a kind of object, including data and operations that its objects can use.
0002 | An object is one instance created from a class; each instance can hold its own state.
0003 | Class names conventionally use CapWords, such as `StudyCard`.
0004 | Example: `class StudyCard:` followed by an indented `pass` defines an initially empty class.
0005 | Create an instance by calling the class: `card = StudyCard()`.
0006 | A class is useful when several related values and behaviors belong together.

### PY105-S02 — Initializers and instance attributes

0007 | `__init__` is an initializer Python calls when a new instance is constructed.
0008 | Its first parameter is conventionally named `self` and refers to the new instance.
0009 | Example: `class StudyCard:` / `def __init__(self, prompt, answer):` / `self.prompt = prompt` / `self.answer = answer`.
0010 | `self.prompt` and `self.answer` are instance attributes stored on that particular card.
0011 | Create two cards with `first = StudyCard("2 + 2?", "4")` and `second = StudyCard("Capital of Peru?", "Lima")`.
0012 | `first.prompt` is `"2 + 2?"`; `second.prompt` is independent and is `"Capital of Peru?"`.
0013 | An attribute name after `self.` is how a method reads or assigns state on that object.

### PY105-S03 — Instance methods

0014 | An instance method is a function defined in a class that operates on an instance.
0015 | Its first parameter is `self`; call it through an object, such as `card.show_prompt()`.
0016 | Example: `def show_prompt(self): return self.prompt` inside `StudyCard` returns that card's prompt.
0017 | The object is supplied as `self` automatically when the method is called through the object.
0018 | Example: `def replace_answer(self, new_answer): self.answer = new_answer` updates one card's answer.
0019 | After `first.replace_answer("four")`, `first.answer` changes while `second.answer` remains `"Lima"`.

### PY105-S04 — Class and instance attributes

0020 | A class attribute is defined directly in the class body and shared through the class by instances.
0021 | An instance attribute is usually assigned through `self` and belongs to one instance.
0022 | Example: `class StudyCard: category = "review"`; every card can read `card.category`.
0023 | Assigning `first.category = "math"` creates or changes an instance attribute for `first`, leaving `second.category` as `"review"`.
0024 | Use class attributes for values intended to be shared; use instance attributes for per-object data.

### PY105-S05 — Encapsulation and readable interfaces

0025 | Encapsulation groups state with methods that define how that state is used or changed.
0026 | A class's public methods form an interface other code can call without managing every internal detail.
0027 | Python uses a leading underscore, as in `_attempts`, as a convention that an attribute is intended for internal use.
0028 | The underscore is a signal to programmers, not a strict access barrier enforced by Python.
0029 | Example: expose `record_attempt()` to update an attempt count rather than asking every caller to edit internal steps.
0030 | A clear interface reduces accidental inconsistent state and makes class behavior easier to explain.

### PY105-S06 — Inheritance

0031 | Inheritance lets a new class reuse and specialize behavior from a parent class.
0032 | Example: `class TimedCard(StudyCard):` defines `TimedCard` as a child class of `StudyCard`.
0033 | A child instance can use inherited methods such as `show_prompt` when no replacement is needed.
0034 | A child class can define an additional method, such as `time_limit_seconds`, for its specialized behavior.
0035 | Inheritance expresses an “is a kind of” relationship; use it only when the relationship is meaningful.
0036 | Beginners can prefer a small number of clear classes over a deep inheritance hierarchy.

### PY105-S07 — Designing and tracing objects

0037 | Identify candidate objects by looking for entities with both relevant data and behavior.
0038 | For a study card, prompt and answer are data; showing the prompt and replacing an answer are behaviors.
0039 | When tracing an object call, identify the instance, method, `self`, changed attribute, and resulting value.
0040 | Create two instances during a trace to check whether state is truly per object or unintentionally shared.
