# Divide Two Integers (LeetCode #29) ✅

[Link to Problem on LeetCode](https://leetcode.com/problems/divide-two-integers/)

---

## Problem Statement:

Given two integers `dividend` and `divisor`, divide two integers without using multiplication, division, or mod operator.

The integer division should truncate toward zero.

Return the quotient after dividing `dividend` by `divisor`.

Assume we are dealing with an environment that could only store integers within the 32-bit signed integer range:

- [−2³¹, 2³¹ − 1]

## Examples:

**Example 1:**

Input: dividend = 10, divisor = 3

Output: 3

Explanation: 10 / 3 = 3.33333..., which is truncated to 3.

**Example 2:**

Input: dividend = 7, divisor = -3

Output: -2

Explanation: 7 / -3 = -2.33333..., which is truncated to -2.

**Example 3:**

Input: dividend = -2147483648, divisor = -1

Output: 2147483647

Explanation: The result exceeds the 32-bit signed integer range, so return 2147483647.

## Key Assumptions & Constraints:

- -2³¹ <= dividend, divisor <= 2³¹ - 1
- divisor != 0
- Division must truncate toward zero.
- Multiplication, division and modulo operators are not allowed.
- The result must fit within the 32-bit signed integer range.

---

## Approach & Thought Process:

- **Bit Manipulation and Subtraction Approach:**

  i. Handle the overflow case when dividend is Integer.MIN_VALUE and divisor is -1.

  ii. Convert both numbers to `long` to avoid integer overflow.

  iii. Determine whether the result should be positive or negative.

  iv. Work with absolute values of dividend and divisor.

  v. Use bit shifting to repeatedly subtract the largest possible multiple of the divisor.

  vi. Accumulate the quotient and apply the correct sign.

  vii. Return the quotient as an integer.

- **Why This Approach Helps:**
  - Avoids multiplication, division and modulo operators.
  - Uses bit manipulation for efficient calculation.
  - Handles integer overflow.
  - Provides an efficient solution.

---

## Time & Space Complexity:

- **Time Complexity:** O(log² n)  
  (Repeated bit shifting and subtraction.)

- **Space Complexity:** O(1)  
  (Only constant extra space is used.)

---

## Solution

[Solution.java](./Solution.java)
