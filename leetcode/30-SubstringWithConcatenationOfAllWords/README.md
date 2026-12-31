# Substring with Concatenation of All Words (LeetCode #30) ✅

[Link to Problem on LeetCode](https://leetcode.com/problems/substring-with-concatenation-of-all-words/)

---

## Problem Statement:

You are given a string `s` and an array of strings `words`. All the strings in `words` have the same length.

A concatenated string is a string that contains all the strings of `words` exactly once, in any order.

Return the starting indices of all concatenated substrings in `s`.

You can return the answer in any order.

## Examples:

**Example 1:**

Input: s = "barfoothefoobarman", words = ["foo","bar"]

Output: [0,9]

Explanation: The substring starting at index 0 is "barfoo", and the substring starting at index 9 is "foobar".

**Example 2:**

Input: s = "wordgoodgoodgoodbestword", words = ["word","good","best","word"]

Output: []

**Example 3:**

Input: s = "barfoofoobarthefoobarman", words = ["bar","foo","the"]

Output: [6,9,12]

---

## Key Assumptions & Constraints:

- 1 <= s.length <= 10⁴
- 1 <= words.length <= 5000
- 1 <= words[i].length <= 30
- All words have the same length.
- `s` and `words[i]` consist of lowercase English letters.

---

## Approach & Thought Process:

- **Sliding Window and HashMap Approach:**

  i. Calculate the length of each word.

  ii. Store the frequency of each word in a HashMap.

  iii. Use a sliding window to check consecutive words in `s`.

  iv. Compare the frequency of words in the current window with the required frequency.

  v. If the window contains all words exactly once, add its starting index to the result.

  vi. Adjust the window when an invalid or extra word is encountered.

- **Why This Approach Helps:**
  - Efficiently searches multiple concatenated words.
  - Handles different word orders.
  - Uses a sliding window to avoid checking every possible substring independently.

---

## Time & Space Complexity:

- **Time Complexity:** O(n × wordLength) approximately, where n is the length of `s`.

- **Space Complexity:** O(m), where m is the number of distinct words.

---

## Solution

[Solution.java](./Solution.java)
