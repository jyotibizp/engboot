# Module 9 — Error Handling & Exceptions

## What you'll learn

- Exception model, `try/except/else/finally`.
- Raising and creating custom exceptions.
- Error-handling patterns.

## Cheat sheet

```python
try:
    x = 10/0
except ZeroDivisionError:
    x = None
finally:
    print("done")

```
## Mini project idea

- Build a **log file cleaner** that reads, filters, and writes cleaned output with error handling.
