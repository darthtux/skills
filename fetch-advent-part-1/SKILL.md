---
name: fetch-advent-part-1
description: Fetch the first part of an Advent of Code day from the website and save it to part-1.txt
---

# Fetch Advent of Code Part 1

When you want to fetch the first part of an Advent of Code day, use this skill.

## Steps

1. Ask the user for the day number (1-25)
2. optional the user might specify a year as well. if no year is specified assume the current year.
3. Fetch the problem description using curl from `https://adventofcode.com/YEAR/day/X` where X is the day number and YEAR is the year requested.
4. Extract the problem text from the page
5. Save the problem description to `day-X/part-1.txt`
6. ensure that the lines are removed from the end of the file

```
To play, please identify yourself via one of these services:

[GitHub] [Google] [Twitter] [Reddit] - [How Does Auth Work?]
```

6. Notify the user when complete

## Notes

- The URL format is: `https://adventofcode.com/2026/day/X`
- X is the day number (1-25)
- You need to extract just the problem description, not the full HTML page
- Save the result to the `part-1.txt` file for the appropriate day directory
