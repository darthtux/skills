---
name: solve-part
description: Read part-1.txt or part-2.txt and input.txt from a given Advent of Code day, then update solution-1.py or solution-2.py to solve the problem
---

# Solve Advent of Code Part

When you want to solve part 1 or part 2 of an Advent of Code day, use this skill.

## Steps

1. Read the problem description from `day-X/part-1.txt` or `day-X/part-2.txt`
2. Read the input data from `day-X/input.txt`
3. Analyze the problem and input format
4. Update `day-X/solution-1.py` or `day-X/solution-2.py` with a working solution

## Guidelines

- The solution file already has a template that reads from `day-X/input.txt`
- Parse the input according to the format described in part-1.txt or part-2.txt
- Implement the logic to solve the puzzle
- If the script runs for more than 1 minute, stop the run and review why its taking so long.
- Print the final result with `print(f"Result: {result}")`
- Test the solution by running it with `python3 day-X/solution-1.py` or `python3 day-X/solution-2.py`
- Test the solution by running it with the example data and solution in the `day-X/part-1.txt` or `day-X/part-2.txt`
