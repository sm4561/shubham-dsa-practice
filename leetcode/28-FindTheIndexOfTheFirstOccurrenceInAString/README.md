# Find the Index of the First Occurrence in a String (LeetCode #28) ✅

[Link to Problem on LeetCode](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/)

---

## Problem Statement:

Given two strings `needle` and `haystack`, return the index of the first occurrence of `needle` in `haystack`, or `-1` if `needle` is not part of `haystack`.

## Examples:

**Example 1:**

Input: haystack = "sadbutsad", needle = "sad"

Output: 0

Explanation: "sad" occurs at index 0 and index 6. The first occurrence is at index 0.

**Example 2:**

Input: haystack = "leetcode", needle = "leeto"

Output: -1

Explanation: "leeto" did not occur in "leetcode".

## Key Assumptions & Constraints:

- 1 <= haystack.length, needle.length <= 10⁴
- `haystack` and `needle` consist of only lowercase English characters.

---

## Approach & Thought Process:

- **Built-in String Search Approach:**

  i. Use Java's `indexOf()` method.

  ii. Pass `needle` as the argument to `haystack.indexOf()`.

  iii. The method searches for the first occurrence of `needle` inside `haystack`.

  iv. Return the index if found; otherwise, return `-1`.

- **Why This Approach Helps:**
  - Simple and efficient implementation.
  - Returns the first occurrence directly.
  - Handles cases where the substring does not exist.

---

## Time & Space Complexity:

- **Time Complexity:** O(n × m) worst case, where n is the length of `haystack` and m is the length of `needle`.

- **Space Complexity:** O(1) auxiliary space.

---

## Solution

[Solution.java](./Solution.java)
