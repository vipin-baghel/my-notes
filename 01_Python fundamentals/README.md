# Day 1 · Python fundamentals for SDETs

[Next day](../02_Advanced_PyTest/README.md) · [Practice workbook](Practice.md)

Build the Python skills behind a test framework. Start with objects, functions and error handling. Then use collections and coding patterns to check whether an automated test report can be trusted.

## Study order

| Lesson | Interview question | Practice |
|---|---|---|
| [1. Object-oriented programming in Python](1_Python_OOP_for_SDET.md) | Why create two page objects if the website is the same? | [Lesson 1](Practice.md#lesson-1) |
| [2. Functions, closures and decorators](2_Python_Functions_Closures_Decorators_for_SDET.md) | How can you log every test call without copying the same lines into every test? | [Lesson 2](Practice.md#lesson-2) |
| [3. Iterators and generators](3_Python_Iterators_and_Generators_for_SDET.md) | How would you find the first failed case in a million-line test log? | [Lesson 3](Practice.md#lesson-3) |
| [4. Exception handling for test automation](4_Python_Exception_Handling_for_SDET.md) | A test caught an error and pytest reported a pass. What went wrong? | [Lesson 4](Practice.md#lesson-4) |
| [5. Choosing Python collections](5_Python_Collections_for_SDET_Revised.md) | A report has three rows for three planned tests. How could coverage still be incomplete? | [Lesson 5](Practice.md#lesson-5) |
| [6. Python coding interview patterns](6_Python_Coding_for_SDET_Revised.md) | How would you explain a coding solution before writing it? | [Lesson 6](Practice.md#lesson-6) |
| [7. Day 1 capstone — audit a QA run](SDET_Practical_Assignment_and_Assessment_Revised.md) | How would you design a report that distinguishes a failed test from a broken report? | [Lesson 7](Practice.md#lesson-7) |

## Terms to know

- **Object**  A specific instance with its own data and methods.
- **Callable**  Something you can invoke with parentheses, such as a function.
- **Iterator**  An object that supplies the next value when asked.
- **Assertion**  A check that fails when a stated expectation is false.

## How to study

On your first pass, read through the sample interview answer. Predict the result of the short exercise before checking it. On the second pass, run the worked examples and explain one failure aloud.

Use Python 3.10+ for the core examples. The pytest exercises also need `python -m pip install pytest`. Some examples illustrate an error or a partial function, so run the named files and complete blocks one at a time.

## Extra practice

The main path uses the revised lessons. Keep these earlier exercises in a separate practice folder because the assignments share filenames but use different contracts.

- [More collections examples](5_Python_Collections_for_SDET.md)
- [More coding problems](6_Python_Coding_for_SDET.md)
- [Alternative final assignment](SDET_Practical_Assignment_and_Assessment.md)

## Final interview drill

A runner planned login, checkout and refund. It recorded login once and checkout twice. Explain which data structures expose both the missing test and the duplicate. Then explain why a malformed report should produce a different error from a failed test.

[Next day](../02_Advanced_PyTest/README.md)
