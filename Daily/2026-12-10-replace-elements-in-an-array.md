# [2295] Replace Elements in an Array

**Difficulty:** Medium &nbsp;·&nbsp; **Daily Challenge:** 2026-12-10 &nbsp;·&nbsp; [Open on LeetCode](https://leetcode.com/problems/replace-elements-in-an-array/)

**Topics:** Array, Hash Table, Simulation

> 🧠 Auto-generated study note. Read it, understand it, then **paste the solution yourself** on LeetCode. Nothing here is auto-submitted.

---

## Original Problem

You are given a 0-indexed array nums that consists of n distinct positive integers. Apply m operations to this array, where in the i^th operation you replace the number operations[i][0] with operations[i][1].

It is guaranteed that in the i^th operation:

- operations[i][0] exists in nums.

- operations[i][1] does not exist in nums.

Return the array obtained after applying all the operations.

Example 1:

Input: nums = [1,2,4,6], operations = [[1,3],[4,7],[6,1]]
Output: [3,2,7,1]
Explanation: We perform the following operations on nums:
- Replace the number 1 with 3. nums becomes [3,2,4,6].
- Replace the number 4 with 7. nums becomes [3,2,7,6].
- Replace the number 6 with 1. nums becomes [3,2,7,1].
We return the final array [3,2,7,1].

Example 2:

Input: nums = [1,2], operations = [[1,3],[2,1],[3,2]]
Output: [2,1]
Explanation: We perform the following operations to nums:
- Replace the number 1 with 3. nums becomes [3,2].
- Replace the number 2 with 1. nums becomes [3,1].
- Replace the number 3 with 2. nums becomes [2,1].
We return the array [2,1].

Constraints:

- n == nums.length

- m == operations.length

- 1 <= n, m <= 10^5

- All the values of nums are distinct.

- operations[i].length == 2

- 1 <= nums[i], operations[i][0], operations[i][1] <= 10^6

- operations[i][0] will exist in nums when applying the i^th operation.

- operations[i][1] will not exist in nums when applying the i^th operation.

**Examples / sample tests:**

```
[1,2,4,6]
[[1,3],[4,7],[6,1]]
[1,2]
[[1,3],[2,1],[3,2]]
```

---

## Problem Summary
We are given an array of distinct numbers and a list of replacement operations. We need to apply these replacements in order and return the final modified array.

## Intuition
The naive approach is to search for the value in `nums` and update it for every operation. With $10^5$ operations and elements, searching takes $O(n)$ per operation, leading to an unacceptable $O(n \times m)$ time complexity (TLE). 

To speed this up, we need to find values in $O(1)$ time. A **Hash Map (Dictionary)** is perfect for this. Instead of storing just the array, we can maintain a dictionary mapping **`value -> index in nums`**. When an operation asks us to replace `val_old` with `val_new`, we look up `val_old`'s index in $O(1)$ time, update `nums` at that index, and update our dictionary.

## Approach
1. Initialize a hash map `val_to_idx` where each key is a number currently in `nums`, and its value is its current index in `nums`.
2. Loop through each `[val_old, val_new]` pair in `operations`.
3. Look up the index of `val_old` using `val_to_idx`.
4. Update `nums[index] = val_new`.
5. Update the hash map: remove `val_old` (or overwrite it) and set `val_to_idx[val_new] = index`.
6. Return `nums` after all operations finish.

## Visualization
```mermaid
graph TD
    subgraph "nums array"
        N0["Index 0: 3"] --> N1["Index 1: 2"] --> N2["Index 2: 7"] --> N3["Index 3: 1"]
    end
    subgraph "val_to_idx Dictionary"
        D1["3: 0"]
        D2["2: 1"]
        D3["7: 2"]
        D4["1: 3"]
    end
    style N0 fill:#f9f,stroke:#333,stroke-width:2px
    style D1 fill:#bbf,stroke:#333,stroke-width:2px
```

## Dry Run
Input: `nums = [1,2,4,6]`, `operations = [[1,3],[4,7],[6,1]]`
Initial `val_to_idx`: `{1: 0, 2: 1, 4: 2, 6: 3}`

| Operation | Action | Index Found | `nums` State | `val_to_idx` State |
| :--- | :--- | :--- | :--- | :--- |
| **Start** | - | - | `[1, 2, 4, 6]` | `{1:0, 2:1, 4:2, 6:3}` |
| `[1, 3]` | Replace 1 with 3 | 0 | `[3, 2, 4, 6]` | `{3:0, 2:1, 4:2, 6:3}` |
| `[4, 7]` | Replace 4 with 7 | 2 | `[3, 2, 7, 6]` | `{3:0, 2:1, 7:2, 6:3}` |
| `[6, 1]` | Replace 6 with 1 | 3 | `[3, 2, 7, 1]` | `{3:0, 2:1, 7:2, 1:3}` |

Final Result: `[3, 2, 7, 1]`

## Complexity
- **Time Complexity:** $O(n + m)$, where $n$ is the length of `nums` and $m$ is the number of operations. Building the initial hash map takes $O(n)$, and each of the $m$ operations performs a hash map lookup and update in $O(1)$ time.
- **Space Complexity:** $O(n)$ to store the hash map tracking the indices of elements in `nums`.

## Edge Cases
- **Single element array and single operation:** Handled correctly as the hash map immediately updates the single index.
- **Large values up to $10^6$:** Python dictionaries handle large integer keys without performance degradation.
- **Operations that cascade (value replaced becomes target of later op):** Handled naturally because our hash map is updated dynamically at each step.

## Solution
```python
class Solution:
    def arrayChange(self, nums: list[int], operations: list[list[int]]) -> list[int]:
        # Map each value in nums to its current index
        val_to_idx = {val: idx for idx, val in enumerate(nums)}
        
        for val_old, val_new in operations:
            # Find the index of the number we want to replace
            idx = val_to_idx[val_old]
            
            # Update the array
            nums[idx] = val_new
            
            # Update our hash map with the new value pointing to the same index
            val_to_idx[val_new] = idx
            del val_to_idx[val_old]
            
        return nums
```

## Why This Works
By maintaining a direct link from value to index via a hash map, we eliminate the $O(n)$ linear scan usually required to locate elements in an array, reducing each update operation to true $O(1)$ time while keeping the array values directly accessible for the final output.

---
<sub>Generated 2026-12-10 14:46 UTC by the Daily LeetCode Explainer (Gemini) • language: Python • not submitted automatically.</sub>
