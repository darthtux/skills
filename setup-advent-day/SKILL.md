---
name: setup-advent-day
description: Setup a new Advent of Code day with input.txt, part-1.txt, part-2.txt, solution-1.py, and solution-2.py files
---

# Setup Advent of Code Day

When you want to set up a new Advent of Code day, use this skill to create the necessary file structure.

## Steps to setup a day

1. Create the day directory (e.g., `day-1/`, `day-2/`, etc.)
2. Create the following files:

### input.txt
Empty file - user will paste their puzzle input here

### part-1.txt
Empty file - user will paste the part 1 problem description here

### part-2.txt
Empty file - user will paste the part 2 problem description here

### solution-1.py

Executable python script to solve part 1 with the following template:

```python
#!/usr/bin/env python3
"""Solve Day X, Part 1: <placeholder description>."""

from collections import Counter

def main():
    # Read the input file
    with open("day-X/input.txt", "r") as f:
        data = [line.strip() for line in f if line.strip()]

    # Your solution here

if __name__ == "__main__":
    main()
```

### solution-2.py

Executable python script to solve part 2 with the following template:

```python
#!/usr/bin/env python3
"""Solve Day X, Part 2: <placeholder description>."""

from collections import Counter

def main():
    # Read the input file
    with open("day-X/input.txt", "r") as f:
        data = [line.strip() for line in f if line.strip()]

    # Your solution here

if __name__ == "__main__":
    main()
```

## Notes

- Replace `day-X` with the actual day number (e.g., `day-1`, `day-25`)
- The solution files use `data` as the variable name for the parsed input
- Use `line.strip()` to remove whitespace including newlines
- Filter out empty lines with `if line.strip()`
- Adjust the parsing logic based on your input format (integers, strings, CSV, etc.)
- Both solution files are ready to run with `python3 day-X/solution-1.py` and `python3 day-X/solution-2.py`
