# Reverse Nodes in k-Group (LeetCode #25) ✅

[Link to Problem on LeetCode](https://leetcode.com/problems/reverse-nodes-in-k-group/)

---

## Problem Statement:

Given the head of a linked list, reverse the nodes of the list k at a time and return the modified list.

If the number of nodes is not a multiple of k, then the remaining nodes at the end should remain unchanged.

You may not alter the values in the nodes, only the nodes themselves may be changed.

## Examples:

**Example 1:**

Input: head = [1,2,3,4,5], k = 2

Output: [2,1,4,3,5]

**Example 2:**

Input: head = [1,2,3,4,5], k = 3

Output: [3,2,1,4,5]

## Key Assumptions & Constraints:

- The number of nodes in the list is n.
- 1 <= k <= n <= 5000.
- 0 <= Node.val <= 1000.
- Only complete groups of k nodes are reversed.
- Remaining nodes are left unchanged.

---

## Approach & Thought Process:

- **Iterative Approach (Optimal O(n) Approach):**

  i. Create a dummy node pointing to the head.

  ii. Initialize a `prev` pointer at the dummy node.

  iii. Check whether k nodes are available in the current group.

  iv. If fewer than k nodes remain, stop the process.

  v. Reverse the current group of k nodes using pointer manipulation.

  vi. Connect the reversed group with the previous and next parts of the linked list.

  vii. Move the `prev` pointer to the end of the reversed group.

  viii. Repeat until no complete group remains.

  ix. Return `dummy.next`.

- **Why This Approach Helps:**
  - Reverses nodes without modifying their values.
  - Uses constant extra space.
  - Handles incomplete groups correctly.
  - Avoids recursion.

---

## Time & Space Complexity:

- **Time Complexity:** O(n)
  (Each node is visited a constant number of times.)

- **Space Complexity:** O(1)
  (Only a constant number of pointers are used.)

---


## Solution

See [`Solution.java`](Solution.java) for the Java implementation (LeetCode submission version, without main class).

