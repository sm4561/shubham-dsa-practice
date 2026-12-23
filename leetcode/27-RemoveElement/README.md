# Remove Element (LeetCode #27) ✅

[Link to Problem on LeetCode](https://leetcode.com/problems/remove-element/)

---

## Problem Statement:

Given an integer array `nums` and an integer `val`, remove all occurrences of `val` in `nums` in-place.

The order of the elements may be changed. Then return the number of elements in `nums` which are not equal to `val`.

Let the number of elements not equal to `val` be `k`. To get accepted, you need to:

- Change the array `nums` such that the first `k` elements contain the elements which are not equal to `val`.
- Return `k`.

## Examples:

**Example 1:**

Input: nums = [3,2,2,3], val = 3

Output: 2, nums = [2,2,_,_]

Explanation: Your function should return k = 2, with the first two elements being 2.

**Example 2:**

Input: nums = [0,1,2,2,3,0,4,2], val = 2

Output: 5, nums = [0,1,4,0,3,_,_,_]

Explanation: Your function should return k = 5, with the first five elements containing the elements which are not equal to 2.

## Key Assumptions & Constraints:

- 0 <= nums.length <= 100
- 0 <= nums[i] <= 50
- 0 <= val <= 100
- The solution must modify the array in-place.
- Extra space should be O(1).

---

## Approach & Thought Process:

- **Two-Pointer Approach (Optimal O(n) Approach):**

  i. Initialize a pointer `k = 0` to track the position of the next valid element.

  ii. Traverse the array using another pointer `i` starting from index 0.

  iii. Check whether the current element `nums[i]` is different from `val`.

  iv. If `nums[i] != val`:
  - Store `nums[i]` at `nums[k]`.
  - Increment `k`.

  v. Continue until the entire array is traversed.

  vi. Return `k` as the total number of elements not equal to `val`.

- **Why This Approach Helps:**
  - Removes all occurrences of the given value.
  - Modifies the original array without using another array.
  - Uses constant extra space.
  - Efficiently handles all array elements in a single traversal.

---

## Time & Space Complexity:

- **Time Complexity:** O(n)  
  (The array is traversed once.)

- **Space Complexity:** O(1)  
  (Only constant extra space is used.)

---

## Solution

See `Solution.java` Click here to view Solution.java for the Java implementation (LeetCode submission version, without main class).
