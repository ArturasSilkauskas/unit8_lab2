# Reflection - AI Number Program Lab

## Student Name:
Arturas Silkauskas

## GitHub Repository Link:
https://github.com/ArturasSilkauskas/unit8_lab2

## Iteration 1

What the AI code does:
- Sums all integers in the input array and returns 0 if the array is empty or null.

Tests passed/failed:
- 1 passed (testSingleValue); 3 failed (testBasicArray, testNegativeNumbers, testEmptyArray).

What surprised you:
- Because the method name findResult is generic, the AI guessed a common array summation algorithm rather than finding the maximum value, though it incidentally passed the single-element test.

Commit message:
- Iteration 1: AI-generated implementation

---

## Iteration 2

What changed:
- Replaced the summation loop with a comparison loop that initializes max to values[0] and updates max whenever a larger integer is found.

What improved:
- Arrays containing positive numbers, negative numbers, or a single element now return the exact maximum value (3 of 4 tests pass).

What still failed and why:
- testEmptyArray failed with an ArrayIndexOutOfBoundsException because accessing values[0] crashes when the array has length 0.

Commit message:
- Iteration 2: largest value implementation

---

## Iteration 3

Final behavior:
- 

What was fixed:
- 

What you learned:
- 

Commit message:
- 

---

## Final Reflection

- How did AI responses change across prompts?
- How did testing affect your changes?
- What did version control help you understand?