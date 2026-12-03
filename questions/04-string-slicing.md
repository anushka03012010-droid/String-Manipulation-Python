# Topic 4 — String Slicing

**Coverage:** Slice syntax `[start:end:step]`, default boundaries, excluded end, positive and negative indices, positive and negative steps, reverse slices, and out-of-range slice boundaries.

**Instructions:** Attempt each question before checking documentation. Unless stated otherwise, assume Python 3. Write exact output including spaces and errors where relevant.

## Q01 · OUTPUT
Predict the output of all statements:
```python
s = 'NOTEBOOK'
print(s[1:5])
print(s[:4])
print(s[4:])
print(s[:])
```

## Q02 · MCQ
For `s = 'PYTHON'`, which slice gives `YTH`?
A. `s[1:4]`
B. `s[1:3]`
C. `s[2:5]`
D. `s[0:3]`

## Q03 · ASSERTION–REASON
Assertion (A): The end index in a slice is excluded.
Reason (R): A slice `s[a:b]` includes positions starting at `a` and stops before `b`.
Choose the correct option.

## Q04 · OUTPUT
What is printed?
```python
s = 'COMPUTER'
print(s[1:7:2])
print(s[::2])
print(s[::-1])
```

## Q05 · DEBUG
The intention is to print the final three characters in their original order. Correct the slice.
```python
s = 'ELEPHANT'
print(s[-1:-3])
```

## Q06 · MCQ
What does `s[:: -1]` do for a non-empty string `s`?
A. Selects every second character
B. Reverses the string
C. Returns an empty string
D. Raises `IndexError`

## Q07 · TRACE
For `word = 'amazing'`, write the exact result of `word[-1:-5:-2]` and list the indices visited.

## Q08 · CODE
Input a string and print its first half and second half on separate lines. If the length is odd, the second half should contain the extra character.

## Q09 · OUTPUT
Predict the output:
```python
s = 'ABCDEFGHIJ'
print(s[8:2:-2])
print(s[-2:-8:-2])
print(s[2:8:2])
```

## Q10 · ASSERTION–REASON
Assertion (A): `s[0:100]` can be valid even when the string has fewer than 100 characters.
Reason (R): Slice boundaries beyond the string length are clipped rather than causing the same error as an out-of-range single index.
Choose the correct option.

## Q11 · FIX THE CODE
The code should print `FEDC` from `s = 'ABCDEFG'`. Correct the slice.
```python
s = 'ABCDEFG'
print(s[5:2])
```

## Q12 · MCQ
Which slice returns every second character starting at index 1?
A. `s[::2]`
B. `s[1::2]`
C. `s[1:2]`
D. `s[::-2]`

## Q13 · LOGIC
Explain why `s[5:1]` is empty for a default positive step, while `s[5:1:-1]` can return characters.

## Q14 · OUTPUT
Determine the output:
```python
s = 'PYTHON'
print(s[-1:2:-1])
print(s[-1:2:1])
print(s[-6:-2])
```

## Q15 · CODE
Write a program that checks whether a string is a palindrome using only a reverse slice for comparison. Print a clear result.

## Q16 · DEBUG
This program is meant to extract the last four characters. It behaves unexpectedly for short strings. Explain the slice behaviour and write a robust version that also reports when fewer than four characters are available.

## Q17 · OUTPUT
Predict the result of each expression for `s = '1234567'`:
`s[::3]`, `s[1::3]`, `s[::-2]`, `s[-2::-2]`.

## Q18 · ASSERTION–REASON
Assertion (A): A slice with a step of zero is invalid.
Reason (R): The step determines the direction and interval of traversal, so it cannot be zero.
Choose the correct option.

## Q19 · MCQ
Which expression returns the string without its first and last characters, assuming length is at least 2?
A. `s[1:-1]`
B. `s[0:-1]`
C. `s[1:]`
D. `s[-1:1]`

## Q20 · CODE
Input a string and an integer `k`. Display the first `k` characters, the last `k` characters, and the middle portion between them. State how you handle overlap when the string is short.

## Q21 · TRACE
For `s = 'abcdefgh'`, trace the indices selected by `s[6:1:-2]` and write the resulting string.

## Q22 · FIX THE CODE
The following code is intended to reverse only the first five characters. Repair it.
```python
s = 'COMPUTER'
print(s[0:4:-1])
```

## Q23 · LOGIC
A learner says `s[:]` creates a character-by-character modified version of the string. Is that correct? Explain what the slice represents and whether strings are changed.

## Q24 · OUTPUT
What is printed?
```python
s = 'abcdefghij'
print(s[3:3])
print(s[3:3:-1])
print(s[3:4])
```

## Q25 · CODE
Write a program that extracts characters at indices 0, 3, 6, 9, ... using slicing. Then write the equivalent loop-based expression of the same selection.

## Q26 · MCQ
For `s = 'abcdef'`, which expression returns `fed`?
A. `s[-1:-4:-1]`
B. `s[-1:-4]`
C. `s[5:2]`
D. `s[4:1:-1]`

## Q27 · OUTPUT
Predict the output:
```python
s = 'abcdefgh'
print(s[-3:])
print(s[:-3])
print(s[-3::-1])
```

## Q28 · CHALLENGE
Given a string, create and print a new string consisting of its first character, then last character, then second character, then second-last character, continuing inward. Use indexing and slicing only; do not use a loop.

## Q29 · CHALLENGE
Input a string and determine whether its first half is the reverse of its second half. For odd lengths, ignore the central character. Use slices and explain the slices selected.

## Q30 · CHALLENGE
A string is encoded by taking characters at even indices followed by characters at odd indices. Write code to decode this arrangement when the original length is known from the encoded string. Do not use lists.