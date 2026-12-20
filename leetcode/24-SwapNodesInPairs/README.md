# Swap Nodes in Pairs (LeetCode #24) ✅

[Link to Problem on LeetCode](https://leetcode.com/problems/swap-nodes-in-pairs/)

---

## Problem Statement:

Given a linked list, swap every two adjacent nodes and return its head.

You must solve the problem without modifying the values in the nodes. Only the nodes themselves may be changed.

## Examples:

**Example 1:**

Input: head = [1,2,3,4]

Output: [2,1,4,3]

Explanation:
- Swap nodes 1 and 2.
- Swap nodes 3 and 4.

**Example 2:**

Input: head = []

Output: []

**Example 3:**

Input: head = [1]

Output: [1]

## Key Assumptions & Constraints:

- The number of nodes in the list is in the range [0, 100].
- 0 <= Node.val <= 100.
- Nodes must be swapped, not their values.
- If an odd number of nodes exists, the last node remains unchanged.

---

## Approach & Thought Process:

- **Iterative Approach (Optimal O(n) Approach):**

  i. Create a dummy node pointing to the head.

  ii. Initialize a `prev` pointer at the dummy node.

  iii. Traverse the linked list while two adjacent nodes exist.

  iv. Identify two nodes:
  - `first = prev.next`
  - `second = first.next`

  v. Swap the nodes by updating their next pointers:
  - `first.next = second.next`
  - `second.next = first`
  - `prev.next = second`

  vi. Move `prev` to the first node and continue.

  vii. Return `dummy.next`.

- **Why This Approach Helps:**
  - Swaps nodes without modifying their values.
  - Uses constant extra space.
  - Handles empty lists and odd-length lists.

---

## Time & Space Complexity:

- **Time Complexity:** O(n)
  (Each node is visited at most once.)

- **Space Complexity:** O(1)
  (Only a constant number of pointers are used.)

---

## Solution

See [`Solution.java`](Solution.java) for the Java implementation (LeetCode submission version, without main class).
