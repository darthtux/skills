---
name: learn-from-solution
description: Review a solved problem and propose updates to existing skills or new skill creation
---

# Learn From Solution

After solving an Advent of Code problem, use this skill to review the solution and propose improvements to existing skills or new skill creation.

## Steps

1. Read the solved solution file (solution-1.py or solution-2.py)
2. Read the problem description from part-1.txt or part-2.txt
3. Analyze the solution approach, patterns used, and code structure
4. Review existing skills to identify gaps or opportunities for improvement
5. Propose specific changes:
   - Update existing skills if they can be improved
   - Suggest new skill creation for recurring patterns
6. Present the proposals to the user for confirmation

## Guidelines

- Focus on actionable, specific improvements
- Consider code patterns that might be reusable across problems
- Think about skill granularity - too broad vs too narrow
- Only propose changes that would meaningfully improve the workflow
- Present user-friendly descriptions of proposed changes

## Example Output

**Analysis:**
- Solution used BFS algorithm for pathfinding
- Code pattern: parsing input with regex, using deque for BFS

**Proposed Skill Update:**
- Update `solve-part` skill to include a `bfs` template option
- Add helper function for common BFS patterns

**Proposed New Skill:**
- Name: `solve-bfs-problem`
- Description: Solve problems requiring breadth-first search
- Includes: graph traversal pattern, visited set, queue management

**Ready for user confirmation before implementation.**
