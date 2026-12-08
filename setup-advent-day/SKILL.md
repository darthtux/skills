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

use the skill fetch-advent-part-1 to fetch the first part of the days script.
The skill requires the current day being worked on as well as the year.
The year can be retrieved from the name of the project folder `advent-of-code-YEAR` where YEAR is the year being worked on.

### example-input.txt

Populated with the example data from part-1.txt (user should copy from part-1.txt)

### part-2.txt

Empty file - user will paste the part 2 problem description here

### solution-1.py

Set file permissions to 0750.
Python script to solve part 1 with the following template:

```python
#!/usr/bin/env python3
"""Solve Day X, Part 1: <placeholder description>."""

import argparse
from collections import Counter


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument(
        "-t",
        "--test",
        action="store_true",
        help="Use example-input.txt instead of input.txt",
    )
    args = parser.parse_args()

    input_file = "example-input.txt" if args.test else "input.txt"

    # Read the input file
    with open(f"day-X/{input_file}", "r") as f:
        data = [line.strip() for line in f if line.strip()]

    # Your solution here


if __name__ == "__main__":
    main()
```

### solution-2.py

Set file permissions to 0750.
Executable python script to solve part 2 with the following template:

```python
#!/usr/bin/env python3
"""Solve Day X, Part 2: <placeholder description>."""

import argparse
from collections import Counter


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument(
        "-t",
        "--test",
        action="store_true",
        help="Use example-input.txt instead of input.txt",
    )
    args = parser.parse_args()

    input_file = "example-input.txt" if args.test else "input.txt"

    # Read the input file
    with open(f"day-X/{input_file}", "r") as f:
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
- Both solution files are ready to run with `python3 day-X/solution-1.py` (uses input.txt) and `python3 day-X/solution-1.py -t` (uses example-input.txt)
