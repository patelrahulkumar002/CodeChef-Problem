# Second Max of Three Numbers

## Problem Statement

Write a program that accepts multiple sets of three integers and prints the second-maximum number among each set.

## Problem Link

[CodeChef – Second Max of Three Numbers (SNDMAX)](https://www.codechef.com/practice/course/basic-math/BASICMATH/problems/SNDMAX)

## Input Format

- The first line contains an integer `N`, representing the number of test cases.
- The next `N` lines contain three space-separated integers `A`, `B`, and `C`.

## Output Format

For each test case, print the second-largest number among the three integers on a new line.

## Constraints

- `1 ≤ N ≤ 6`
- `1 ≤ A, B, C ≤ 10000`
- All three integers in each test case are distinct.

## Sample Input

```text
3
1 2 3
10 15 5
100 999 500
```

## Sample Output

```text
2
10
500
```

## Approach

1. Read the number of test cases `N`.
2. For each test case, read three integers `A`, `B`, and `C`.
3. Compare the three numbers to find the second-largest number.
4. Print the second-largest number.

## Algorithm

- If `A` is between `B` and `C`, then `A` is the second maximum.
- Otherwise, if `B` is between `A` and `C`, then `B` is the second maximum.
- Otherwise, `C` is the second maximum.

## Time and Space Complexity

- **Time Complexity:** O(N), where N is the number of test cases.
- **Space Complexity:** O(1), as we use only a constant amount of extra space.

## Language Used

- C++

## Topics

- Basic Programming
- Conditional Statements
- If-Else
- Comparison Operators
- Number Comparison

---

**Platform:** CodeChef  
**Problem Code:** SNDMAX  
**Difficulty:** Basic Math