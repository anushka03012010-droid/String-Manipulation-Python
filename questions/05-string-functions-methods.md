# Topic 5 — String Functions & Methods

**Coverage:** `len`, `ord`, `chr`, and the methods covered in the PDF: `capitalize`, `count`, `find`, `index`, character-test methods, case conversion, trimming, prefix/suffix tests, title-case methods, `replace`, `join`, `split`, and `partition`.

**Instructions:** Attempt each question before checking documentation. Unless stated otherwise, assume Python 3. Write exact output including spaces and errors where relevant.

## Q01 · MCQ
Which method returns `-1` when a requested substring is absent?
A. `index()`
B. `find()`
C. `count()`
D. `partition()`

## Q02 · OUTPUT
Predict the output:
```python
s = 'ababa'
print(s.count('aba'))
print(s.count('a'))
print(s.count('ab', 1, 5))
```

## Q03 · ASSERTION–REASON
Assertion (A): `find()` and `index()` both return the lowest matching index when the substring exists.
Reason (R): When the substring is absent, `find()` returns `-1`, whereas `index()` raises `ValueError`.
Choose the correct option.

## Q04 · DEBUG
The program should report a missing word without crashing. Fix it using either `find()` or exception handling around `index()`.
```python
s = 'learn Python'
print(s.index('Java'))
```

## Q05 · OUTPUT
What is printed?
```python
s = 'mIxEd CaSe'
print(s.capitalize())
print(s.title())
print(s.swapcase())
```

## Q06 · MCQ
Which string returns `True` for `isalnum()`?
A. `'A 7'`
B. `'A7'`
C. `''`
D. `'A-7'`

## Q07 · OUTPUT
Predict the Boolean results in order:
```python
print('ABC123'.isalnum())
print('ABC 123'.isalpha())
print('123'.isdigit())
print('   '.isspace())
print(''.isspace())
```

## Q08 · ASSERTION–REASON
Assertion (A): `'A12'.isupper()` is `True`.
Reason (R): `isupper()` checks that all cased characters are uppercase; digits do not make the test false.
Choose the correct option.

## Q09 · CODE
Input a line and count uppercase, lowercase, digit, whitespace and other characters separately. Use string testing methods and one traversal.

## Q10 · OUTPUT
What are the results?
```python
s = '  Data Science  '
print(s.lstrip())
print(s.rstrip())
print(s.strip())
```

## Q11 · LOGIC
Explain the difference between `strip('ab')` and `replace('ab', '')`. Give an example where their results differ.

## Q12 · MCQ
Which expression checks whether a string ends with `.py`?
A. `s.endswith('.py')`
B. `s.endswith('.py', 0)` is invalid
C. `s.endwith('.py')`
D. `s.endswith('.PY')` always ignores case

## Q13 · OUTPUT
Predict the result:
```python
s = 'banana'
print(s.find('na'))
print(s.find('na', 3))
print(s.find('NA'))
print(s.count('na'))
```

## Q14 · CODE
Accept a sentence and a target substring. Display its first occurrence index, total non-overlapping occurrence count, and whether it starts or ends with the target.

## Q15 · ASSERTION–REASON
Assertion (A): `capitalize()` changes the original string in place.
Reason (R): String methods that transform text return a new string because strings are immutable.
Choose the correct option.

## Q16 · FIX THE CODE
The intention is to convert the stored string to lowercase. Correct the code so the changed result is retained.
```python
s = 'PYTHON'
s.lower()
print(s)
```

## Q17 · OUTPUT
What is printed?
```python
s = 'one,two,,three,'
print(s.split(','))
print(s.split(',', 2))
print(s.split())
```

## Q18 · MCQ
What does `'-'.join('DOG')` return?
A. `DOG-`
B. `-DOG`
C. `D-O-G`
D. `DOG`

## Q19 · DEBUG
This statement raises an error. Identify the exact cause and rewrite it correctly.
```python
print(','.join(['red', 'blue', 7]))
```

## Q20 · OUTPUT
Predict the tuple:
```python
s = 'key=value=extra'
print(s.partition('='))
print(s.partition(':'))
```

## Q21 · LOGIC
Compare `split(' ')` with `split()` for the string `'A  B   C'`. Explain the difference in the resulting lists.

## Q22 · CODE
Input a full name with irregular leading, trailing and repeated spaces. Produce a cleaned version with single spaces between words and title case. Use methods from the chapter.

## Q23 · ASSERTION–REASON
Assertion (A): `s.replace('x', 'y', 2)` replaces at most the first two occurrences of `'x'`.
Reason (R): The optional `count` argument limits the number of replacements.
Choose the correct option.

## Q24 · OUTPUT
What is printed?
```python
s = 'am am amber am'
print(s.replace('am', 'X', 2))
print(s.count('am'))
```

## Q25 · CODE
Read a sentence and a separator. Use `partition()` to split at the first occurrence of that separator. Display the three returned parts on separate lines; handle a missing separator.

## Q26 · MCQ
Which method returns a tuple containing the text before the first separator, the separator itself, and the remaining text?
A. `split()`
B. `partition()`
C. `join()`
D. `replace()`

## Q27 · OUTPUT
Predict the output:
```python
s = 'python'
print('*'.join(s))
print(''.join(['P', 'Y', 'T', 'H', 'O', 'N']))
```

## Q28 · FIX THE CODE
The goal is to test whether a string contains only alphabetic characters. Fix the method call and explain why the empty string needs attention.
```python
s = 'Hello'
print(s.isalpha)
```

## Q29 · CODE
Accept a comma-separated list of names. Split it, remove extra spaces around each name, capitalize each name, and join the cleaned names using `' | '` as the separator.

## Q30 · CHALLENGE
Build a simple text analyser that reports: number of words, number of occurrences of a chosen substring, first index of that substring, and whether the text is title-cased. Use only chapter methods and explain the edge case when the substring is absent.