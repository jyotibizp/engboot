# Module 5 — Dictionaries & Sets

## What you'll learn

- Dictionaries: create, access, update, iterate.
- Set operations: union, intersection, difference.
- When to use dict vs set.

## Cheat sheet

```python
freq = {}
for w in "a a b".split():
    freq[w] = freq.get(w, 0) + 1

A, B = {1,2,3}, {3,4}
print(A|B, A&B, A-B)

```
## Mini project idea

- Build a **text analyzer**: tokenise text to produce word counts, unique words, and top-N list.
