# Topic 1 — String Foundations, Indexing & Immutability

**Coverage:** String creation and quotation forms, type, length, positive/negative indexing, valid index ranges, IndexError, immutability, and the distinction between a string value and a new string.

**Instructions:** Attempt each question before checking documentation. Unless stated otherwise, assume Python 3. Write exact output including spaces and errors where relevant.

## Q01 · MCQ
Which statement about `s = '''A B'''` is correct?
A. `s` is a list
B. `s` is a string
C. `s` is a tuple
D. `s` is a character

## Q02 · OUTPUT
Predict the exact output:
```python
s = 'COMPUTER'
print(len(s), s[0], s[-1], s[3], s[-3])
```

## Q03 · ASSERTION–REASON
Assertion (A): For a non-empty string `s`, `s[-1]` accesses its final character.
Reason (R): Negative indexing counts positions from the right, beginning at `-1`.
Choose: (a) Both true and R explains A (b) Both true but R does not explain A (c) A true, R false (d) A false, R true.

## Q04 · DEBUG
The code is intended to print the last character, but it fails for some inputs. Identify the flaw and rewrite it safely for an empty string too.
```python
word = input()
print(word[len(word)])
```

## Q05 · OUTPUT
What happens, and why?
```python
s = 'PYTHON'
print(s[6])
```

## Q06 · MCQ
If `s = 'planet'`, which pair refers to the same character?
A. `s[1]` and `s[-1]`
B. `s[0]` and `s[-6]`
C. `s[2]` and `s[-2]`
D. `s[5]` and `s[-5]`

## Q07 · CODE
Write a program that accepts a string and prints its length, first character and last character. It must handle an empty input without raising an exception.

## Q08 · TRACE
For `s = 'LEVEL'`, make a table of `i`, `s[i]` for every valid positive index and every valid negative index. State which indices refer to the same positions.

## Q09 · ASSERTION–REASON
Assertion (A): `s[0] = 'x'` is a valid way to change the first character of a string.
Reason (R): Strings are immutable sequences in Python.
Use the standard four assertion–reason choices.

## Q10 · FIX THE CODE
The programmer wants to replace the first character with `b`. Correct the code without using a list.
```python
s = 'cat'
s[0] = 'b'
print(s)
```

## Q11 · OUTPUT
Predict the output line by line:
```python
s = 'Raipur'
print(s[0], s[-6])
print(s[2], s[-4])
print(len(s))
```

## Q12 · MCQ
For a string of length `n`, the valid negative indices are:
A. `0` through `n-1`
B. `-1` through `-n`
C. `-n-1` through `-1`
D. `-n` through `0`

## Q13 · CODE
Accept a string and display its middle character if its length is odd. If its length is even, display the two middle characters. Do not use slicing.

## Q14 · ERROR ANALYSIS
A student says `s[-len(s)]` always raises `IndexError`. Is the claim correct? Justify using a concrete example and explain the boundary.

## Q15 · OUTPUT
What is printed?
```python
s = 'ABCD'
i = -1
while i >= -len(s):
    print(s[i], end='')
    i -= 1
```

## Q16 · MCQ
Which statement creates a string containing the text `It's Python` correctly?
A. `s = 'It's Python'`
B. `s = "It's Python"`
C. `s = 'It's' Python`
D. `s = '''It's Python`

## Q17 · CODE
Write a program that reads a string and prints the character at a user-supplied index. If the index is invalid, print a clear message instead of terminating with an error.

## Q18 · ASSERTION–REASON
Assertion (A): `len('')` is `0`.
Reason (R): An empty string contains no characters.
Choose the correct assertion–reason option.

## Q19 · OUTPUT
Determine whether each access succeeds or raises an error: `s[0]`, `s[-1]`, `s[4]`, `s[-5]` when `s = 'DATA'`. Explain the boundary cases.

## Q20 · LOGIC
Two variables are assigned `a = 'python'` and `b = a`. Explain what happens to `a` and `b` if `b` is later assigned the new string `'PYTHON'`. Does this mutate the original string?

## Q21 · CODE
Input a string and an integer `k`. Print the character that is `k` positions from the end, where `k = 1` means the final character. Validate the input range.

## Q22 · OUTPUT
Predict the output and explain why the displayed value of `s` does not change:
```python
s = 'coding'
t = s.upper()
print(s)
print(t)
```

## Q23 · MCQ
Which expression gives the second character from the right, provided the string has at least two characters?
A. `s[-2]`
B. `s[-1]`
C. `s[2]`
D. `s[len(s)]`

## Q24 · FIX THE CODE
This program should print all characters at even index positions. Fix the indexing logic and ensure it does not access an invalid position.
```python
s = 'NOTEBOOK'
for i in range(0, len(s) + 1, 2):
    print(s[i])
```

## Q25 · SHORT REASONING
Why can `s[100]` fail while `s[0:100]` may still return a string without an error? Explain the conceptual difference between indexing and slicing.

## Q26 · CODE
Write a program that checks whether the first and last characters of an input string are identical. Treat an empty string as a separate case.

## Q27 · ASSERTION–REASON
Assertion (A): Assigning `s = s + '!'` is allowed even though strings are immutable.
Reason (R): The expression creates a new string and rebinds the variable name.
Choose the correct option and explain.

## Q28 · TRACE
For `s = 'MISSISSIPPI'`, find the characters at indices `0`, `4`, `-4`, and `-1`. Then state the length and the largest valid positive index.

## Q29 · CODE
Without converting the string into another data type, count how many characters it contains by traversing it with a loop. Do not use `len()` in the counting logic.

## Q30 · CHALLENGE
Design a short program that accepts a string and an index. If the index is positive, interpret it normally; if negative, interpret it using Python's negative-index convention. Print the selected character or a helpful invalid-index message.