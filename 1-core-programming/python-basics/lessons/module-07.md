# Module 7 — Functions

## What you'll learn

- Define/call functions; parameters and returns.
- `*args`, `**kwargs`, default args; scope rules.
- Lambdas & docstrings.

## Cheat sheet

```python
def greet(name="World"):
    return f"Hello, {name}"

def add(*nums):
    return sum(nums)

def apply(op, **kw):
    return op(**kw)

```
## Mini project idea

- Build a **number guessing** or **flashcards** CLI with loops and functions.
