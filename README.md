# Exercise 03 — Loops & Iteration

## What you'll learn
- `for` loops and `range()`
- `while` loops
- `break` and `continue`
- Looping over lists and strings

## Your task

Open `solution.py` and implement each function.

## How to run the tests

```bash
pytest
```

## Hints
- `range(5)` gives you 0, 1, 2, 3, 4
- `range(1, 6)` gives you 1, 2, 3, 4, 5
- `for char in "hello":` loops over each character
- Use `break` to exit a loop early, `continue` to skip to the next iteration

## Example

```python
def count_down(n):
    result = []
    while n > 0:
        result.append(n)
        n -= 1
    return result
```
