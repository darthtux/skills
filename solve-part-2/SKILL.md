---
name: solve-part-2
description: Read part-1.txt or part-2.txt and input.txt from a given Advent of Code day, then update solution-1.py or solution-2.py to solve the problem
---

# Solve Advent of Code Part

When you want to solve part 1 or part 2 of an Advent of Code day, use this skill.

## Steps

1. Read the problem description from `day-X/part-2.txt`
2. Read the input data from `day-X/input.txt`
3. Analyze the problem and input format
4. Review the solution for part 1 in `day-X/solution-1.py` to see if there are parts that can be reused
5. Update `day-X/solution-2.py` with a working solution

## Guidelines

- The solution file already has a template that reads from `day-X/input.txt`
- Parse the input according to the format described in part-2.txt
- Review the solution to part 1 in `day-X/solution-1.py` for parts taht can be reused
- Implement the logic to solve the puzzle
- If the script runs for more than 1 minute, stop the run and review why its taking so long.
- Print the final result with `print(f"Result: {result}")`
- Test the solution by running it with the example data and solution in the `day-X/part-1.txt` or `day-X/part-2.txt`
- After the test data passes run the script on the actual data by running it with `python3 day-X/solution-2.py`

## Testing and Debugging

- When creating temporary test scripts, place them in a `day-X/testing/` folder
- This keeps the day directory organized and makes cleanup simple (just delete the `testing/` folder)
- Examples: `day-6/test_example.py`, `day-6/test_debug.py`, etc.

## Code Quality

- **Separate I/O from logic** - Extract input parsing into its own function; keep `main()` focused on orchestration
- **Single responsibility per function** - Each function should do one thing and do it well
- **Use docstrings over comments** - Explain _why_ a function exists, not _how_ it works (the code should be self-explanatory)
- **Add type hints** - Use `Dict`, `List`, `Set`, etc. for better IDE support and to catch bugs early
