# Remove Duplicates from Sorted Array (LeetCode #26) ✅

[Link to Problem on LeetCode](https://leetcode.com/problems/remove-duplicates-from-sorted-array/)

---

## Problem Statement:

Given an integer array `nums` sorted in non-decreasing order, remove the duplicates in-place such that each unique element appears only once.

The relative order of the elements should be kept the same.

Return the number of unique elements in `nums`.

The first `k` elements of `nums` should contain the unique elements.

## Examples:

**Example 1:**

Input: nums = [1,1,2]

Output: 2, nums = [1,2,_]

Explanation: Your function should return k = 2, with the first two elements being 1 and 2.

**Example 2:**

Input: nums = [0,0,1,1,1,2,2,3,3,4]

Output: 5, nums = [0,1,2,3,4,_,_,_,_,_]

Explanation: Your function should return k = 5, with the first five elements containing the unique elements.

## Key Assumptions & Constraints:

- 1 <= nums.length <= 3 * 10^4
- -100 <= nums[i] <= 100
- nums is sorted in non-decreasing order.
- The solution must modify the array in-place.
- Extra space should be O(1).

---

## Approach & Thought Process:

- **Two-Pointer Approach (Optimal O(n) Approach):**

  i. Initialize a pointer `k = 1` to track the position of the next unique element.

  ii. Traverse the array using another pointer `i` starting from index 1.

  iii. Compare the current element `nums[i]` with the previous element `nums[i - 1]`.

  iv. If both elements are different:
  - Store `nums[i]` at `nums[k]`.
  - Increment `k`.

  v. Continue until the entire array is traversed.

  vi. Return `k` as the total number of unique elements.

- **Why This Approach Helps:**
  - Removes duplicates without using another array.
  - Maintains the original relative order.
  - Uses constant extra space.
  - Efficiently handles sorted arrays.

---

## Time & Space Complexity:

- **Time Complexity:** O(n)
  (The array is traversed once.)

- **Space Complexity:** O(1)
  (Only constant extra space is used.)

---

## Solution

See [`Solution.java`](Solution.java) for the Java implementation (LeetCode submission version, without main class).
