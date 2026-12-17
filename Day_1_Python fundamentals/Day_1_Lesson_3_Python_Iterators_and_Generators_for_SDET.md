# Day 1 -- Lesson 3: Python Iterators & Generators for SDET

**Estimated study time:** 60--90 minutes\
**Level:** Beginner to intermediate\
**Goal:** Learn to process test data, API responses, logs, and large
datasets efficiently without loading everything into memory.

------------------------------------------------------------------------

## 1. Learning objectives

By the end of this lesson, you should be able to:

-   Explain the difference between an iterable, an iterator, and a
    generator.
-   Use `iter()` and `next()` and understand `StopIteration`.
-   Explain the iterator protocol: `__iter__()` and `__next__()`.
-   Build a simple custom iterator.
-   Write generator functions using `yield`.
-   Distinguish `yield` from `return`.
-   Use generator expressions and lazy evaluation.
-   Stream large files and process records in batches.
-   Explain practical uses of iterators and generators in SDET work.

## 2. Why SDETs need iterators and generators

Imagine an API returns one million transaction records. You need to
validate each record, identify failures, and report the first invalid
transaction.

If you load every record into another list, you may use a lot of memory.
Instead, you can process records one at a time.

This is useful when:

-   Reading large log files.
-   Processing XML or PDF validation results.
-   Streaming API or database records.
-   Running large test-data suites.
-   Evaluating large GenAI response datasets.
-   Processing test results without creating unnecessary intermediate
    lists.

**Core idea:** process an item when it is needed rather than creating
and storing every item upfront.

## 3. Iterables

An **iterable** is an object that can return its items one at a time.
Common examples include lists, tuples, strings, sets, and dictionaries.

``` python
test_cases = ["login", "payment", "logout"]

for test_case in test_cases:
    print(test_case)
```

A list is iterable because Python can obtain an iterator from it.

``` python
test_cases = ["login", "payment", "logout"]

test_iterator = iter(test_cases)
print(test_iterator)
```

`iter()` asks an iterable for an iterator.

Remember:

-   Iterable: something you can loop over.
-   Iterator: the object that supplies the next item.

## 4. Iterators and `next()`

An iterator produces values one at a time. Use `next()` to request the
next value.

``` python
test_cases = ["login", "payment", "logout"]
test_iterator = iter(test_cases)

print(next(test_iterator))  # login
print(next(test_iterator))  # payment
print(next(test_iterator))  # logout
```

When there are no more items, `next()` raises `StopIteration`.

``` python
test_cases = ["login"]
test_iterator = iter(test_cases)

print(next(test_iterator))  # login
print(next(test_iterator))  # raises StopIteration
```

You can provide a default value to avoid the exception:

``` python
test_iterator = iter(["login"])

print(next(test_iterator, "NO MORE TEST CASES"))  # login
print(next(test_iterator, "NO MORE TEST CASES"))  # NO MORE TEST CASES
```

## 5. The iterator protocol

An iterator follows two methods:

-   `__iter__()` returns the iterator object.
-   `__next__()` returns the next item, or raises `StopIteration` when
    exhausted.

A simple custom iterator:

``` python
class TestCaseIterator:
    def __init__(self, test_cases):
        self.test_cases = test_cases
        self.index = 0

    def __iter__(self):
        return self

    def __next__(self):
        if self.index >= len(self.test_cases):
            raise StopIteration

        test_case = self.test_cases[self.index]
        self.index += 1
        return test_case


tests = TestCaseIterator(["login", "payment", "logout"])

for test in tests:
    print(test)
```

Expected output:

``` text
login
payment
logout
```

The iterator stores its current position (`index`) so it knows which
item to return next.

## 6. How a `for` loop works internally

This code:

``` python
for test_case in ["login", "payment", "logout"]:
    print(test_case)
```

is conceptually similar to:

``` python
test_cases = ["login", "payment", "logout"]
iterator = iter(test_cases)

while True:
    try:
        test_case = next(iterator)
        print(test_case)
    except StopIteration:
        break
```

Python handles the iterator protocol and `StopIteration` for you in a
normal `for` loop.

## 7. Generators

A **generator** is a convenient way to create an iterator. A generator
function uses `yield` to produce values.

``` python
def get_test_cases():
    yield "login"
    yield "payment"
    yield "logout"


for test_case in get_test_cases():
    print(test_case)
```

Expected output:

``` text
login
payment
logout
```

Calling a generator function does not immediately run its body to
completion. It returns a generator object. The body runs as values are
requested.

## 8. Understanding generator execution

``` python
def sample_generator():
    print("Step 1")
    yield "A"

    print("Step 2")
    yield "B"

    print("Step 3")
    yield "C"


generator = sample_generator()
print("Generator created")

print(next(generator))
print(next(generator))
print(next(generator))
```

Expected output:

``` text
Generator created
Step 1
A
Step 2
B
Step 3
C
```

Execution pauses at each `yield`. When the next value is requested,
execution resumes immediately after the previous `yield`.

## 9. `yield` versus `return`

  -----------------------------------------------------------------------
  `return`                            `yield`
  ----------------------------------- -----------------------------------
  Returns a value and ends the        Produces a value and pauses the
  function.                           function.

  Does not preserve execution state   Preserves local state between
  for another call.                   requests.

  A normal function typically returns A generator can produce a sequence
  one result.                         of results.
  -----------------------------------------------------------------------

Example using `return`:

``` python
def get_status():
    return "PASS"


result = get_status()
print(result)
```

Example using `yield`:

``` python
def get_statuses():
    yield "PASS"
    yield "FAIL"
    yield "SKIP"


for status in get_statuses():
    print(status)
```

Use `return` when you want to finish a function and return its result.
Use `yield` when you want to produce a sequence incrementally.

## 10. Generators with loops

A generator can produce test identifiers without building a complete
list.

``` python
def generate_test_ids(count):
    for number in range(1, count + 1):
        yield f"TEST-{number:04d}"


for test_id in generate_test_ids(5):
    print(test_id)
```

Expected output:

``` text
TEST-0001
TEST-0002
TEST-0003
TEST-0004
TEST-0005
```

Another example:

``` python
def generate_test_users(count):
    for number in range(1, count + 1):
        yield {
            "user_id": number,
            "username": f"test_user_{number}"
        }


for user in generate_test_users(3):
    print(user)
```

This is useful when test data can be generated as the test runner
requests it.

## 11. Generator expressions versus list comprehensions

A list comprehension creates a list immediately:

``` python
squares_list = [number * number for number in range(5)]
print(squares_list)
```

A generator expression produces values lazily:

``` python
squares_generator = (number * number for number in range(5))
print(squares_generator)

for square in squares_generator:
    print(square)
```

  -----------------------------------------------------------------------
  List comprehension                  Generator expression
  ----------------------------------- -----------------------------------
  Uses square brackets `[]`.          Uses parentheses `()`.

  Builds the complete list            Produces values on demand.
  immediately.                        

  Useful when you need to reuse or    Useful for one-pass processing and
  index the collection.               large data.
  -----------------------------------------------------------------------

Choose based on what the program needs; generators are not automatically
better in every situation.

## 12. Lazy evaluation and memory efficiency

Lazy evaluation means a value is computed only when it is requested.

``` python
def generate_numbers():
    for number in range(1, 1_000_001):
        yield number


numbers = generate_numbers()

for number in numbers:
    if number == 3:
        print("Found:", number)
        break
```

The generator does not need to create a list containing all one million
numbers before the loop begins.

A practical SDET example: find the first failed test result.

``` python
def find_first_failure(results):
    for result in results:
        if result.get("status") == "FAIL":
            yield result


test_results = [
    {"test": "login", "status": "PASS"},
    {"test": "payment", "status": "FAIL"},
    {"test": "logout", "status": "FAIL"},
]

first_failure = next(find_first_failure(test_results), None)
print(first_failure)
```

## 13. Streaming a log file

For large log files, read and process one line at a time.

``` python
def read_error_lines(file_path):
    with open(file_path, "r", encoding="utf-8") as file:
        for line in file:
            if "ERROR" in line:
                yield line.rstrip("\n")


for error_line in read_error_lines("application.log"):
    print(error_line)
```

The file is opened when the generator begins execution and is closed
when the `with` block exits, including when iteration finishes normally.
If iteration is stopped early, close the generator when you need
deterministic cleanup:

``` python
error_generator = read_error_lines("application.log")

try:
    first_error = next(error_generator, None)
    print(first_error)
finally:
    error_generator.close()
```

## 14. Processing records in batches

Batching is useful when sending data to an API, validating database
records, or running test data in manageable groups.

``` python
def batch_records(records, batch_size):
    if batch_size <= 0:
        raise ValueError("batch_size must be greater than zero")

    batch = []

    for record in records:
        batch.append(record)

        if len(batch) == batch_size:
            yield batch
            batch = []

    if batch:
        yield batch


records = list(range(1, 11))

for batch in batch_records(records, 3):
    print(batch)
```

Expected output:

``` text
[1, 2, 3]
[4, 5, 6]
[7, 8, 9]
[10]
```

Notice that the final batch may contain fewer items than `batch_size`.

## 15. Generator exhaustion

A generator is generally a one-pass iterator. Once it is exhausted,
calling `next()` again raises `StopIteration`.

``` python
def get_numbers():
    yield 1
    yield 2


numbers = get_numbers()

print(list(numbers))  # [1, 2]
print(list(numbers))  # []
```

To iterate again, call the generator function again:

``` python
numbers = get_numbers()
print(list(numbers))

numbers = get_numbers()
print(list(numbers))
```

If you need repeated access, consider storing the results in a list,
provided the data size makes that practical.

## 16. Advanced generator methods: awareness level

Generators also support methods such as:

-   `send(value)`: sends a value into a generator paused at a `yield`.
-   `close()`: asks the generator to stop; it raises `GeneratorExit`
    inside it.
-   `throw(exception)`: raises an exception at the generator's paused
    point.

These are useful in advanced generator-based workflows. For this lesson,
focus on `yield`, `next()`, iteration, and lazy processing.

## 17. Common mistakes and interview traps

1.  **Confusing iterable and iterator:** a list is iterable;
    `iter(list)` returns an iterator.
2.  **Forgetting exhaustion:** `next()` raises `StopIteration` when no
    values remain.
3.  **Expecting a generator to restart:** a consumed generator does not
    automatically reset.
4.  **Using `return` instead of `yield`:** `return` ends the function;
    `yield` pauses and resumes it.
5.  **Assuming a generator is always faster:** it can reduce memory
    usage, but it is not always the best choice.
6.  **Trying to index a generator:** generators do not support normal
    list indexing.
7.  **Ignoring resource cleanup:** use context managers and close
    generators when early termination makes cleanup important.

## 18. Frequently asked interview questions

**Q1. What is an iterable?**\
An object that can provide an iterator, such as a list, tuple, string,
or dictionary.

**Q2. What is an iterator?**\
An object that returns items one at a time using `__next__()` and
follows the iterator protocol.

**Q3. What is the difference between an iterable and an iterator?**\
An iterable can produce an iterator. An iterator maintains iteration
state and supplies the next value.

**Q4. What does `iter()` do?**\
It obtains an iterator from an iterable.

**Q5. What does `next()` do?**\
It requests the next value from an iterator. It raises `StopIteration`
when exhausted unless a default is supplied.

**Q6. What is a generator?**\
A convenient iterator created by a generator function or generator
expression.

**Q7. What is the difference between `yield` and `return`?**\
`yield` produces a value and pauses execution; `return` ends the
function.

**Q8. What is lazy evaluation?**\
Computing or producing a value only when it is requested.

**Q9. Why use generators for large files?**\
They allow one-pass processing line by line rather than loading the
entire file into memory.

**Q10. Can a generator be reused?**\
An exhausted generator cannot be restarted. Call its generator function
again to create a fresh generator.

## 19. Guided coding exercises

Try each exercise yourself before checking the solution.

### Exercise 1: Generate even numbers

Write a generator that yields even numbers from 2 through a supplied
maximum.

``` python
def even_numbers(maximum):
    for number in range(2, maximum + 1, 2):
        yield number


print(list(even_numbers(10)))
# [2, 4, 6, 8, 10]
```

### Exercise 2: Generate test case names

Generate names such as `test_case_1`, `test_case_2`, and so on.

``` python
def generate_test_case_names(count):
    for number in range(1, count + 1):
        yield f"test_case_{number}"


print(list(generate_test_case_names(3)))
```

### Exercise 3: Filter failed test results

Yield only results whose status is `FAIL`.

``` python
def failed_results(results):
    for result in results:
        if result.get("status") == "FAIL":
            yield result


results = [
    {"name": "login", "status": "PASS"},
    {"name": "payment", "status": "FAIL"},
    {"name": "logout", "status": "FAIL"},
]

for failure in failed_results(results):
    print(failure)
```

### Exercise 4: Create a custom countdown iterator

``` python
class Countdown:
    def __init__(self, start):
        self.current = start

    def __iter__(self):
        return self

    def __next__(self):
        if self.current < 1:
            raise StopIteration

        value = self.current
        self.current -= 1
        return value


for number in Countdown(5):
    print(number)
```

Expected output: `5`, `4`, `3`, `2`, `1`.

### Exercise 5: Batch records

Implement `batch_records(records, batch_size)` so it yields batches and
includes the final partial batch. Reject a batch size of zero or less.

Use the implementation in Section 14 as a reference after trying it
yourself.

## 20. Practical assignment: reusable test data streaming utility

Create a file named `test_data_stream.py` with these functions:

1.  `generate_test_ids(count)` --- yields IDs such as `TEST-0001`.
2.  `generate_test_users(count)` --- yields user dictionaries.
3.  `filter_failed_results(results)` --- yields only failed results.
4.  `batch_records(records, batch_size)` --- yields batches and
    validates the batch size.
5.  `read_error_lines(file_path)` --- yields lines containing `ERROR`.

Suggested project structure:

``` text
day1_lesson3/
    test_data_stream.py
    test_data_stream_test.py
    sample.log
```

Suggested validation tests:

``` python
from test_data_stream import (
    generate_test_ids,
    generate_test_users,
    filter_failed_results,
    batch_records,
)


def test_generate_test_ids():
    assert list(generate_test_ids(3)) == [
        "TEST-0001",
        "TEST-0002",
        "TEST-0003",
    ]


def test_generate_test_users():
    users = list(generate_test_users(2))
    assert len(users) == 2
    assert users[0]["user_id"] == 1


def test_filter_failed_results():
    results = [
        {"name": "login", "status": "PASS"},
        {"name": "payment", "status": "FAIL"},
    ]
    assert list(filter_failed_results(results)) == [
        {"name": "payment", "status": "FAIL"}
    ]


def test_batch_records():
    assert list(batch_records([1, 2, 3, 4, 5], 2)) == [
        [1, 2],
        [3, 4],
        [5],
    ]


def test_batch_records_rejects_invalid_size():
    try:
        list(batch_records([1, 2], 0))
        assert False, "Expected ValueError"
    except ValueError:
        pass
```

You can improve the tests by using `pytest.raises(ValueError)` for the
invalid batch-size case.

## 21. Knowledge check

Answer these without looking at the earlier sections.

1.  Is a Python list an iterable, an iterator, or both?
2.  What does `iter()` return when given a list?
3.  Which exception signals that an iterator has no more values?
4.  Which two methods form the iterator protocol?
5.  What does `yield` do?
6.  What is the main memory advantage of a generator?
7.  Can an exhausted generator be restarted?
8.  What is the difference between `[x for x in data]` and
    `(x for x in data)`?
9.  Why might you process a large log file with a generator?
10. What should `batch_records()` do when the batch size is zero?

### Answer key

1.  A list is an iterable, not itself an iterator.
2.  An iterator.
3.  `StopIteration`.
4.  `__iter__()` and `__next__()`.
5.  Produces a value and pauses the generator.
6.  It can produce values on demand without storing the entire sequence.
7.  No; create a new generator by calling the generator function again.
8.  The first creates a list immediately; the second creates a generator
    expression.
9.  To process lines incrementally without loading the entire file into
    memory.
10. Raise `ValueError` (or another clearly documented validation
    exception).

## 22. Final assessment

Complete this assessment before moving to Lesson 4.

### Part A --- Concepts

Explain in your own words:

1.  Iterable versus iterator.
2.  Iterator protocol.
3.  Generator versus normal function.
4.  `yield` versus `return`.
5.  Lazy evaluation and its value in SDET automation.

### Part B --- Coding

Write these without copying the examples:

1.  A generator that yields IDs from `TEST-0001` to `TEST-0010`.
2.  A generator that yields only failed test results.
3.  A custom iterator that counts down from a given number to 1.
4.  A generator that divides a list of records into batches.
5.  A generator that reads a log file and yields only lines containing
    `ERROR`.

### Part C --- Interview scenario

**Interviewer:** Your automation framework receives one million test
execution records. You need to identify failed tests and send them to a
reporting service in batches of 100. How would you design this
efficiently?

A strong answer should mention:

-   Iterating over the source rather than creating unnecessary copies.
-   Filtering failures lazily with a generator.
-   Batching failures in groups of 100.
-   Sending each batch to the reporting service.
-   Handling API failures and retries separately.
-   Logging progress and ensuring that the final partial batch is sent.

## 23. Quick revision sheet

  Concept                Remember
  ---------------------- --------------------------------------------
  Iterable               Can provide an iterator
  Iterator               Supplies one item at a time
  `iter()`               Gets an iterator
  `next()`               Gets the next item
  `StopIteration`        Signals exhaustion
  `__iter__()`           Returns the iterator
  `__next__()`           Returns the next value
  Generator              Iterator created conveniently with `yield`
  `yield`                Produces a value and pauses
  `return`               Ends the function
  Lazy evaluation        Computes values on demand
  Generator expression   `(expression for item in iterable)`

## 24. Completion criteria

You are ready for Lesson 4 when you can:

-   [ ] Explain iterable, iterator, and generator without memorized
    wording.
-   [ ] Demonstrate `iter()`, `next()`, and `StopIteration`.
-   [ ] Explain `__iter__()` and `__next__()`.
-   [ ] Write a custom iterator.
-   [ ] Write a generator using `yield`.
-   [ ] Explain lazy evaluation and generator exhaustion.
-   [ ] Complete at least 4 of the 5 guided coding exercises.
-   [ ] Score at least 8/10 in the knowledge check.
-   [ ] Explain the one-million-record SDET scenario clearly.

**Do not move to Lesson 4 until you have completed the assessment.**
Share your answers and code for review; the next lesson should begin
only after this lesson is passed.
