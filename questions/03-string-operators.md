# Topic 3 — String Operators, Membership & Comparison

**Coverage:** Concatenation (`+`), replication (`*`), membership (`in`, `not in`), type compatibility, lexicographical comparisons, case sensitivity, `ord()` and `chr()`.

**Instructions:** Attempt each question before checking documentation. Unless stated otherwise, assume Python 3. Write exact output including spaces and errors where relevant.

## Q01 · MCQ
Which expression is valid and evaluates to `ababab`?
A. `'ab' + 3`
B. `'ab' * 3`
C. `'ab' * '3'`
D. `'ab' + 3 * 'ab'`

## Q02 · OUTPUT
Predict the output:
```python
print('Py' * 2 + 'thon')
print('3' + '4')
print('3' * 4)
```

## Q03 · ASSERTION–REASON
Assertion (A): `'cat' + 2` raises a `TypeError`.
Reason (R): Concatenation with `+` requires compatible string operands.
Choose the correct assertion–reason option.

## Q04 · DEBUG
Correct the code so that it prints `Score: 90` without causing a type error.
```python
marks = 90
print('Score: ' + marks)
```

## Q05 · OUTPUT
Determine the result of each expression:
```python
print('art' in 'cartoon')
print('Art' in 'cartoon')
print('toon' not in 'cartoon')
print('' in 'abc')
```

## Q06 · MCQ
Which comparison is `True` in Python?
A. `'apple' < 'Apple'`
B. `'B' < 'a'`
C. `'z' < 'A'`
D. `'9' > 'a'`

## Q07 · LOGIC
Explain why `'ant' < 'apple'` is false or true by identifying the first position at which the strings differ.

## Q08 · OUTPUT
Predict the output:
```python
print('A' < 'a')
print('Zoo' < 'apple')
print('ab' < 'aba')
```

## Q09 · CODE
Input a username and a passcode. Print whether the passcode contains the username as a substring. The check must be case-sensitive.

## Q10 · ASSERTION–REASON
Assertion (A): `'PY' in 'PYTHON'` is `True`.
Reason (R): The membership operator checks for a contiguous substring, not merely the presence of the same letters in any order.
Choose the correct option.

## Q11 · OUTPUT
What is printed?
```python
a = 'ha'
b = 3
print(a * b + a)
print((a + a) * b)
```

## Q12 · FIX THE CODE
The goal is to check whether a string contains either `'AI'` or `'ML'`. Correct the condition.
```python
s = 'I study AI'
if 'AI' or 'ML' in s:
    print('Found')
else:
    print('Not found')
```

## Q13 · MCQ
What does `ord('A')` return in standard Python?
A. `'65'`
B. `65`
C. `'A'`
D. `97`

## Q14 · CODE
Input two single characters and print the one with the greater ordinal value using `ord()`. If they are equal, print `Equal`.

## Q15 · OUTPUT
Predict the output:
```python
print(chr(ord('A') + 2))
print(ord('a') - ord('A'))
print(chr(48 + 5))
```

## Q16 · LOGIC
A student claims that `'data' in 'database'` checks whether each letter of `data` appears somewhere in `database`, regardless of order. Explain the actual rule and give a counterexample.

## Q17 · ASSERTION–REASON
Assertion (A): `'Python' != 'python'`.
Reason (R): String equality comparisons are case-sensitive.
Choose the correct option.

## Q18 · DEBUG
This code should print `Valid` only if the code contains neither the username nor the word `admin`. Fix the Boolean expression.
```python
if username not in code or 'admin' not in code:
    print('Valid')
```

## Q19 · OUTPUT
What are the four Boolean results?
```python
s = 'level up'
print('level' in s)
print('Level' in s)
print('up' not in s)
print(' ' in s)
```

## Q20 · CODE
Read two strings and display them in lexicographical order. If they are equal, display `Both are equal`. Do not convert their case.

## Q21 · MCQ
What is the result of `'go' * 0`?
A. `'go'`
B. `'0'`
C. `''`
D. Error

## Q22 · OUTPUT
Predict the output:
```python
s = 'ab'
print(s * -2)
print(s + s * 2)
```

## Q23 · CODE
Write a program that checks whether an input string contains at least one digit character from `'0'` to `'9'` using membership tests and traversal. Do not use `isdigit()`.

## Q24 · LOGIC
Compare `'A10'` and `'A2'` lexicographically. Explain why the result may differ from the numerical comparison of 10 and 2.

## Q25 · ASSERTION–REASON
Assertion (A): `'ab' in 'a_b'` is `False`.
Reason (R): The exact substring `'ab'` does not occur contiguously in `'a_b'`.
Choose the correct option.

## Q26 · FIX THE CODE
The code is intended to produce a line of 25 hyphens. Identify the issue and fix it.
```python
print('-' * '25')
```

## Q27 · CODE
Accept a string and a positive integer `n`. Print a framed heading: 20 `=` characters, the string repeated `n` times on the next line, and another 20 `=` characters.

## Q28 · TRACE
Without executing, evaluate `('A' < 'a') and ('9' < 'A')`, then justify each comparison using ordinal ordering.

## Q29 · CHALLENGE
Create a simple case-sensitive filter: input a sentence and a forbidden substring. Report whether the sentence contains it, and if so, print the sentence repeated twice with ` [BLOCKED]` appended.

## Q30 · CHALLENGE
Input three strings and determine the lexicographically smallest and largest without using `min()` or `max()`. Handle ties explicitly.