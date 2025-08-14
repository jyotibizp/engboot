# Module 8 — Modules & File Handling

## What you'll learn

- Imports, module layout.
- Reading/writing files safely with `with`.
- CSV basics with `csv`.

## Cheat sheet

```python
import csv
with open("data.csv","w", newline="") as f:
    w = csv.writer(f)
    w.writerow(["item","qty","price"])
    w.writerow(["pen", 3, 1.5])

```
## Mini project idea

- Build a **log file cleaner** that reads, filters, and writes cleaned output with error handling.
