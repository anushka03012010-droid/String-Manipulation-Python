# Topic 2 — Traversing a String

**Coverage:** Character-by-character traversal with `for` and `while`, index-controlled loops, `range`, reverse display without constructing a reversed string, and character classification while traversing.

**Instructions:** Attempt each question before checking documentation. Unless stated otherwise, assume Python 3. Write exact output including spaces and errors where relevant.

## Q01 · OUTPUT
Predict the exact output:
```python
s = 'MOKSH'
for ch in s:
    print(ch, end='-')
```

## Q02 · MCQ
Which loop visits every character of a non-empty string `s` exactly once in left-to-right order?
A. `for ch in s:`
B. `for i in range(len(s)-1):`
C. `while i > len(s):`
D. `for i in range(1, len(s)):`

## Q03 · ASSERTION–REASON
Assertion (A): A `for` loop can traverse a string without explicitly maintaining an index.
Reason (R): A string is an iterable sequence of characters.
Choose the correct assertion–reason option.

## Q04 · DEBUG
The loop omits the final character. Find the error and correct it.
```python
s = 'ORBIT'
i = 0
while i < len(s) - 1:
    print(s[i])
    i += 1
```

## Q05 · CODE
Input a string and display its characters in reverse order, one character per line. Do not create a reversed copy or use slicing.

## Q06 · OUTPUT
What is printed?
```python
s = 'LEVEL'
for i in range(len(s)-1, -1, -2):
    print(s[i], end='')
```

## Q07 · CODE
Count uppercase letters, lowercase letters, digits and whitespace characters in an input string using one traversal. Use the relevant string methods.

## Q08 · TRACE
Trace the values of `i` and `s[i]` in this program and write its output:
```python
s = 'PYTHON'
i = len(s) - 1
while i >= 0:
    if i % 2 == 0:
        print(s[i], end='')
    i -= 1
```

## Q09 · MCQ
What is the value of `i` after this loop terminates for `s = 'abc'`?
```python
i = 0
while i < len(s):
    i += 1
```
A. 2  B. 3  C. 4  D. 0

## Q10 · FIX THE CODE
The goal is to print each character with its index. Fix the program.
```python
s = 'MATH'
for i in s:
    print(i, s[i])
```

## Q11 · OUTPUT
Predict the output, including spacing:
```python
s = 'CODE'
for ch in s:
    print(ch * 2, end=' ')
```

## Q12 · LOGIC
A loop uses `range(len(s)-1, 0, -1)`. Which character positions does it visit, and which position is skipped? Explain without running it.

## Q13 · CODE
Input a string and count how many times the letter `'a'` occurs, treating uppercase and lowercase `A` as the same. Do not use `count()` or `lower()`.

## Q14 · ASSERTION–REASON
Assertion (A): `for i in range(len(s)-1, -1, -1)` visits the last index through index `0`.
Reason (R): The stop value in `range()` is excluded.
Choose the correct option.

## Q15 · DEBUG
This program is supposed to count vowels. It gives an incorrect result for some inputs. Identify and fix the logical error.
```python
s = 'Education'
c = 0
for ch in s:
    if ch in 'aeiou':
        c = 1
print(c)
```

## Q16 · CODE
Display only the characters at odd index positions using a `while` loop. The program must work for strings of any length, including empty input.

## Q17 · OUTPUT
What is printed?
```python
s = 'abcdefg'
for i in range(1, len(s), 3):
    print(s[i], end='')
```

## Q18 · MCQ
Which change makes this loop terminate?
```python
i = 0
while i < len(s):
    print(s[i])
```
A. Decrease `i`
B. Increase `i` inside the loop
C. Remove the condition
D. Set `i = len(s) + 1` before the loop

## Q19 · CODE
Read a word and determine whether it is a palindrome by comparing characters from the two ends using indices. Do not use slicing or `[::-1]`.

## Q20 · TRACE
For `s = 'BANANA'`, list the characters printed by:
```python
for i in range(0, len(s), 2):
    print(s[i], end='')
```

## Q21 · ASSERTION–REASON
Assertion (A): A `while` loop is suitable when traversal depends on a changing index.
Reason (R): The programmer must update the index correctly to avoid an infinite loop.
Choose the correct option.

## Q22 · FIX THE CODE
The intention is to print a string from right to left. Correct the `range()` arguments.
```python
s = 'TRAIN'
for i in range(len(s), 0, -1):
    print(s[i], end='')
```

## Q23 · CODE
Count adjacent repeated-character pairs in a string. For example, `bookkeeper` contains the pairs `oo`, `kk`, `ee`, and `ee`. Use index-based traversal.

## Q24 · OUTPUT
Predict the output:
```python
s = 'ABCDE'
for i in range(len(s)):
    if i == 2:
        continue
    print(s[i], end='')
```

## Q25 · LOGIC
A student uses `for ch in s:` and attempts to change `ch` so the corresponding character in `s` changes. Explain why this cannot update the original string and propose a correct approach that builds a new result.

## Q26 · CODE
Input a string and print the characters in positions whose index is a multiple of 3, followed by their indices. Use a `for` loop.

## Q27 · OUTPUT
What is the final value of `total`?
```python
s = 'A1b2C3'
total = 0
for ch in s:
    if ch.isdigit():
        total += int(ch)
print(total)
```

## Q28 · DEBUG
The following code is intended to traverse all characters but prints only the first one. Repair it and explain the missing update.
```python
s = 'STRING'
i = 0
while i < len(s):
    print(s[i])
```

## Q29 · CODE
Accept a string and print two separate sequences: characters at even indices in forward order, then characters at odd indices in reverse order. Use loops, not slices.

## Q30 · CHALLENGE
Write a program that finds the first character that appears twice while scanning from left to right. If no character repeats, print an appropriate message. Do not use `count()` or sets.