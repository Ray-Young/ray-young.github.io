---
layout: post
title: "Backtracking and Dynamic Programming: Climbing Stairs"
date: 2016-09-08
comments: true
tags: [Algorithm]
---

Backtracking explores possible choices recursively. Dynamic programming can solve a related counting problem by reusing results from smaller subproblems.

## Problem

You are climbing a staircase with `n` steps. On each move, you may climb either one step or three steps. How many distinct sequences of moves reach the top? How can you list those sequences?

## Backtracking

The recursive helper below records a move, explores the remaining distance, and then undoes the move before trying another branch. Restoring both the remaining distance and the current solution is essential: otherwise, one branch can affect the next.

```java
	if (i == 0 && distance > 0) {
		solution.add(1);
		distance--;
		// Restore the state after the recursive call so the next branch is independent.
		helper(results, solution, distance, 1);
		distance++;
	}
	else if (i == 1 && distance >= 3) {
		solution.add(3);
		distance = distance - 3;
		helper(results, solution, distance, 3);
		distance = distance + 3;
		solution.remove(solution.size() - 1);
	}
```

This is a fragment from a larger recursive solution rather than a complete, standalone implementation.

## Dynamic programming

Let `ways(n)` be the number of ways to reach step `n`. The final move must have been either one or three steps, so `ways(n) = ways(n - 1) + ways(n - 3)`, with appropriate base cases. The original implementation fragment below tracks two prior values, but the initialization and loop bounds depend on how those base cases are represented in the surrounding method.

```java
	int three_step_before = 3;
	int one_step_before = 1;
	int all_ways;
	for (int i = 3; i < n; i++) {
	    all_ways = three_step_before + one_step_before;
	    three_step_before = one_step_before;
	    one_step_before = all_ways;
	}
```

Backtracking can enumerate the actual move sequences. Dynamic programming is a better fit when only the count is needed, because it avoids recomputing the same subproblems.
