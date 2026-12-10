**Question 1: Write a function to reverse a string in Python**

Solution 1 - Without slicing

```python
def reverse_string(s: str) -> str:
    reverse = ""
    for ch in s:
        reverse = ch + reverse
    return reverse


s = "reverseString"
print(f"Reversed String : {reverse_string(s)}")
```

```text
Reversed String : gnirtSesrever
```

Solution 2 - Using slicing

```python
def reverse_string(s: str) -> str:
    return s[::-1]


s = "reverseString"
print(f"Reversed String : {reverse_string(s)}")
```

```text
Reversed String : gnirtSesrever
```

Solution 3 - Using `reversed()` and `join()`

```python
def reverse_string_reversed(s: str) -> str:
    return "".join(reversed(s))


s = "reverseString"
print(f"Reversed String : {reverse_string_reversed(s)}")
```

```text
Reversed String : gnirtSesrever
```

**Question 2: Write a program to check if a string is a palindrome**

```python
def reverse_string(s: str) -> str:
    reverse = ""
    for ch in s:
        reverse = ch + reverse
    return reverse


def check_palindrome(s: str) -> bool:
    return s.lower() == reverse_string(s).lower()


my_string = "Level"
print(f"{my_string} is palindrome = {check_palindrome(my_string)}")
```

```text
Level is palindrome = True
```

You can reuse any of the `reverse_string` implementations from **Question 1** inside `check_palindrome()`.

**Question 3: Given a string, count the frequency of each character**

Solution 1 - Case-insensitive

```python
def char_counter(s: str) -> dict:
    frequency_counter = {}
    s = s.lower()
    for ch in s:
        frequency_counter[ch] = s.count(ch)
    return frequency_counter


print(f'{char_counter("Count charachter code")=}')
```

```text
char_counter("Count charachter code")={'c': 4, 'o': 2, 'u': 1, 'n': 1, 't': 2, ' ': 2, 'h': 2, 'a': 2, 'r': 2, 'e': 2, 'd': 1}
```

Solution 2 - Using `collections.Counter`

```python
from collections import Counter


def char_counter_counter(s: str) -> dict:
    return dict(Counter(s))


print(f'{char_counter_counter("Count charachter code")=}')
```

Solution 3 - Single-pass dictionary

```python
def char_counter_single_pass(s: str) -> dict:
    frequency = {}
    for ch in s:
        frequency[ch] = frequency.get(ch, 0) + 1
    return frequency
```

**Question 4: Write a program to check if two strings are anagrams**

```python
anagram_checker = lambda s1, s2: (
    "Anagram"
    if sorted(s1.lower()) == sorted(s2.lower())
    else "Not anagram"
)

print(f'{anagram_checker("Listen", "Silent")=}')
print(f'{anagram_checker("vidisha", "vikram")=}')
```

```text
anagram_checker("Listen", "Silent")='Anagram'
anagram_checker("vidisha", "vikram")='Not anagram'
```

**Question 5: Reverse the order of words but not the characters in each word**

```python
def reverse_words(sentence: str) -> str:
    words = sentence.split()
    return " ".join(words[::-1])


print(f'{reverse_words("Hello World")=}')
```

```text
reverse_words("Hello World")='World Hello'
```

**Question 6: Factorial**

```python
import math


def factorial(num: int) -> int:
    fact = 1
    for i in range(2, num + 1):
        fact *= i
    return fact


print(f"{factorial(4)=}")

# Using lambda
factorial_lambda = lambda n: math.prod(range(2, n + 1))
print(f"Using Lambda {factorial_lambda(4)=}")
```

```text
factorial(4)=24
Using Lambda factorial_lambda(4)=24
```

**Question 7: Fibonacci series**

Print the first `n` Fibonacci numbers:

```python
def fibonacci(n: int) -> list:
    fibonacci_series = []
    x, y = 0, 1
    for _ in range(n):
        fibonacci_series.append(x)
        x, y = y, x + y
    return fibonacci_series


print(f"{fibonacci(10)=}")
```

```text
fibonacci(10)=[0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
```

Print Fibonacci numbers up to a given range:

```python
def fibonacci_while(n: int) -> list:
    fibonacci_series = []
    x, y = 0, 1
    while x <= n:
        fibonacci_series.append(x)
        x, y = y, x + y
    return fibonacci_series


print(f"Range {fibonacci_while(10)=}")
```

```text
Range fibonacci_while(10)=[0, 1, 1, 2, 3, 5, 8]
```

Get the nth Fibonacci number using recursion:

```python
def nth_fibonacci(n: int) -> int:
    if n <= 1:
        return n
    return nth_fibonacci(n - 1) + nth_fibonacci(n - 2)


n = 10
result = nth_fibonacci(n)
print(result)
```

```text
55
```

**Question 8: Prime number**

Check whether `n` is prime:

```python
import math


def is_prime(num: int) -> bool:
    if num < 2:
        return False
    for i in range(2, int(math.sqrt(num)) + 1):
        if num % i == 0:
            return False
    return True


print(f"{is_prime(9)=}")
print(f"{is_prime(4)=}")
```

```text
is_prime(9)=False
is_prime(4)=False
```

Print all prime numbers up to `n`:

```python
def prime_number(num: int) -> bool:
    if num < 2:
        return False
    for i in range(2, int(math.sqrt(num)) + 1):
        if num % i == 0:
            return False
    return True


def list_prime_numbers(n: int) -> list:
    return [x for x in range(2, n) if prime_number(x)]


print(list_prime_numbers(20))
```

```text
[2, 3, 5, 7, 11, 13, 17, 19]
```

**Question 9: Remove duplicates while preserving order**

```python
def duplicate_remover(items: list) -> list:
    return list(dict.fromkeys(items))


print(duplicate_remover(["QA", "Dev", "QA", 44, 2, 44, 5, "Dev", "automation", "99", 99]))
```

```text
['QA', 'Dev', 44, 2, 5, 'automation', '99', 99]
```

**Question 10: Find the second largest element without using built-in sort**

```python
def second_largest(items: list) -> int:
    arr = items.copy()
    for j in range(1, len(arr)):
        for i in range(0, len(arr) - j):
            if arr[i] > arr[i + 1]:
                arr[i], arr[i + 1] = arr[i + 1], arr[i]
    return arr[-2]


print(f"{second_largest([8, 9, 5, 23, 90, 6, 4, 45])=}")
```

```text
second_largest([8, 9, 5, 23, 90, 6, 4, 45])=45
```

**Question 11: Sort a dictionary by value in ascending order**

```python
def dictionary_sorting(unsorted_dict: dict) -> dict:
    return dict(sorted(unsorted_dict.items(), key=lambda item: item[1]))


print(dictionary_sorting({"a": 2, "b": 1, "g": 8, "e": 4, "f": 8, "k": 5}))
```

```text
{'b': 1, 'a': 2, 'e': 4, 'k': 5, 'g': 8, 'f': 8}
```

**Question 12: Pattern - Right half pyramid**

```python
n = 5

for i in range(1, n + 1):
    print("* " * i)
```

```text
*
* *
* * *
* * * *
* * * * *
```

**Question 13: Pattern - Left half pyramid**

```python
n = 5

for i in range(1, n + 1):
    print("  " * (n - i) + "* " * i)
```

```text
        *
      * *
    * * *
  * * * *
* * * * *
```

**Question 14: Pattern - Continuous number right half pyramid**

```python
n = 5
counter = 0

for i in range(1, n + 1):
    for _ in range(i):
        counter += 1
        print(counter, end=" ")
    print()
```

```text
1
2 3
4 5 6
7 8 9 10
11 12 13 14 15
```

**Question 15: Pattern - Number left half pyramid**

```python
n = 5

for i in range(1, n + 1):
    print("  " * (n - i), end="")
    for j in range(1, i + 1):
        print(j, end=" ")
    print()
```

```text
        1
      1 2
    1 2 3
  1 2 3 4
1 2 3 4 5
```

**Question 16: Pattern - Inverted number right half pyramid**

```python
n = 5

for i in range(n, 0, -1):
    for j in range(1, i + 1):
        print(j, end=" ")
    print()
```

```text
1 2 3 4 5
1 2 3 4
1 2 3
1 2
1
```

**Question 17: Pattern - Triangle**

```python
n = 5

for i in range(1, n + 1):
    print(" " * (n - i) + "* " * i)
```

```text
    *
   * *
  * * *
 * * * *
* * * * *
```

**Question 18: Binary search on a sorted list**

```python
def binary_search(sorted_list: list, target: int) -> int:
    left = 0
    right = len(sorted_list) - 1

    while left <= right:
        mid = (left + right) // 2
        if sorted_list[mid] == target:
            return mid
        if sorted_list[mid] > target:
            right = mid - 1
        else:
            left = mid + 1

    return -1


print(f'{binary_search([1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14], 9)=}')
```

```text
binary_search([1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14], 9)=8
```

**Question 19: Find common elements between two lists**

```python
def find_common_elements(list1: list[int], list2: list[int]) -> list[int]:
    return list(dict.fromkeys(item for item in list1 if item in list2))


list_a = [1, 2, 3, 4, 5]
list_b = [4, 5, 6, 7, 8]
common = find_common_elements(list_a, list_b)
print(f"{common = }")
```

```text
common = [4, 5]
```

**Question 20: Bubble sort in ascending order**

```python
def bubble_sort_asc(nums: list[int]) -> list[int]:
    arr = nums.copy()
    n = len(arr)

    for i in range(n):
        for j in range(n - i - 1):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]

    return arr


my_list = [5, 1, 4, 2, 8]
print(f"Sorted (Ascending): {bubble_sort_asc(my_list)}")
```

```text
Sorted (Ascending): [1, 2, 4, 5, 8]
```

If you get any other Python coding questions in interviews, share them in the comments.
