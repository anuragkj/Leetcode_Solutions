# [2256] Minimum Average Difference

**Difficulty:** Medium &nbsp;·&nbsp; **Daily Challenge:** 2026-12-08 &nbsp;·&nbsp; [Open on LeetCode](https://leetcode.com/problems/minimum-average-difference/)

**Topics:** Array, Prefix Sum

> 🧠 Auto-generated study note. Read it, understand it, then **paste the solution yourself** on LeetCode. Nothing here is auto-submitted.

---

## Original Problem

You are given a 0-indexed integer array nums of length n.

The average difference of the index i is the absolute difference between the average of the first i + 1 elements of nums and the average of the last n - i - 1 elements. Both averages should be rounded down to the nearest integer.

Return the index with the minimum average difference. If there are multiple such indices, return the smallest one.

Note:

- The absolute difference of two numbers is the absolute value of their difference.

- The average of n elements is the sum of the n elements divided (integer division) by n.

- The average of 0 elements is considered to be 0.

Example 1:

Input: nums = [2,5,3,9,5,3]
Output: 3
Explanation:
- The average difference of index 0 is: |2 / 1 - (5 + 3 + 9 + 5 + 3) / 5| = |2 / 1 - 25 / 5| = |2 - 5| = 3.
- The average difference of index 1 is: |(2 + 5) / 2 - (3 + 9 + 5 + 3) / 4| = |7 / 2 - 20 / 4| = |3 - 5| = 2.
- The average difference of index 2 is: |(2 + 5 + 3) / 3 - (9 + 5 + 3) / 3| = |10 / 3 - 17 / 3| = |3 - 5| = 2.
- The average difference of index 3 is: |(2 + 5 + 3 + 9) / 4 - (5 + 3) / 2| = |19 / 4 - 8 / 2| = |4 - 4| = 0.
- The average difference of index 4 is: |(2 + 5 + 3 + 9 + 5) / 5 - 3 / 1| = |24 / 5 - 3 / 1| = |4 - 3| = 1.
- The average difference of index 5 is: |(2 + 5 + 3 + 9 + 5 + 3) / 6 - 0| = |27 / 6 - 0| = |4 - 0| = 4.
The average difference of index 3 is the minimum average difference so return 3.

Example 2:

Input: nums = [0]
Output: 0
Explanation:
The only index is 0 so return 0.
The average difference of index 0 is: |0 / 1 - 0| = |0 - 0| = 0.

Constraints:

- 1 <= nums.length <= 10^5

- 0 <= nums[i] <= 10^5

**Examples / sample tests:**

```
[2,5,3,9,5,3]
[0]
```

---

## Problem Summary
We need to find an index $i$ in an array where the absolute difference between two averages is minimized: the average of the **first $i+1$ elements** and the average of the **remaining elements** (from $i+1$ to the end). If there's a tie, we return the smallest index.

## Intuition
Naively, for each index $i$, we could sum the left side and divide by $i+1$, then sum the right side and divide by $n - i - 1$. But doing this from scratch takes $O(n)$ work *per index*, resulting in a slow $O(n^2)$ algorithm that will TLE (Time Limit Exceeded).

To speed this up, we need to calculate sums in **$O(1)$ time**. We can achieve this by computing the **total sum** of the array beforehand. As we iterate through each index $i$, the left sum grows incrementally, and the right sum can be instantly found by subtracting the left sum from the total sum. 

## Approach
1. Compute the **total sum** of all elements in `nums`. Let this be `total_sum`.
2. Initialize variables to keep track of `min_avg_diff` (set to infinity) and `best_index` (set to 0).
3. Keep a running tally of `left_sum`, starting at 0.
4. Iterate through each index `i` from $0$ to $n-1$:
   - Add `nums[i]` to `left_sum`.
   - Calculate the left average: `left_sum // (i + 1)`.
   - Calculate the right count: `n - 1 - i`.
   - Calculate the right sum: `total_sum - left_sum`.
   - If `right_count == 0`, the right average is `0`. Otherwise, it is `(total_sum - left_sum) // right_count`.
   - Find the absolute difference between the left and right averages.
   - If this difference is strictly less than `min_avg_diff`, update `min_avg_diff` and `best_index = i`.
5. Return `best_index`.

## Visualization
```mermaid
graph TD
    subgraph Array
        N0[2] --- N1[5] --- N2[3] --- N3[9] --- N4[5] --- N5[3]
    end
    subgraph At index i = 2
        LS["Left Sum = 2 + 5 + 3 = 10\nLeft Avg = 10 / 3 = 3"]
        RS["Right Sum = Total (27) - 10 = 17\nRight Avg = 17 / 3 = 5"]
        Diff["Abs Diff = |3 - 5| = 2"]
    end
    N2 --> LS
    N3 --> RS
```

## Dry Run
Let's trace `nums = [2, 5, 3, 9, 5, 3]`, where `n = 6` and `total_sum = 27`.

| i | `nums[i]` | `left_sum` | Left Avg (`left_sum // (i+1)`) | Right Sum (`27 - left_sum`) | Right Count (`6 - 1 - i`) | Right Avg | Difference | `min_avg_diff` (best) |
|---|---|---|---|---|---|---|---|---|
| 0 | 2 | 2 | $2 // 1 = 2$ | 25 | 5 | $25 // 5 = 5$ | $|2 - 5| = 3$ | 3 (idx 0) |
| 1 | 5 | 7 | $7 // 2 = 3$ | 20 | 4 | $20 // 4 = 5$ | $|3 - 5| = 2$ | 2 (idx 1) |
| 2 | 3 | 10 | $10 // 3 = 3$ | 17 | 3 | $17 // 3 = 5$ | $|3 - 5| = 2$ | 2 (idx 1) |
| 3 | 9 | 19 | $19 // 4 = 4$ | 8 | 2 | $8 // 2 = 4$ | $|4 - 4| = 0$ | **0 (idx 3)** |
| 4 | 5 | 24 | $24 // 5 = 4$ | 3 | 1 | $3 // 1 = 3$ | $|4 - 3| = 1$ | 0 (idx 3) |
| 5 | 3 | 27 | $27 // 6 = 4$ | 0 | 0 | $0$ | $|4 - 0| = 4$ | 0 (idx 3) |

**Final Output:** `3`

## Complexity
- **Time Complexity:** $O(n)$ — We make one pass to compute the total sum and a second single-pass loop to evaluate each index.
- **Space Complexity:** $O(1)$ — We only use a few variables for sums and indices, requiring constant extra space.

## Edge Cases
- **Single element array (`[0]` or `[5]`):** Handled correctly. At $i = 0$, `right_count` is $0$, so the right average evaluates to $0$ as specified in the problem.
- **Large numbers:** Python handles arbitrarily large integers automatically, so no integer overflow issues with `total_sum`.
- **Zeros in the array:** Handled safely via integer division rules.

## Solution
```python
class Solution:
    def minimumAverageDifference(self, nums: list[int]) -> int:
        n = len(nums)
        total_sum = sum(nums)
        
        min_avg_diff = float('inf')
        best_index = 0
        left_sum = 0
        
        for i in range(n):
            left_sum += nums[i]
            
            # Average of the first i + 1 elements
            left_avg = left_sum // (i + 1)
            
            # Average of the remaining n - i - 1 elements
            right_count = n - 1 - i
            if right_count == 0:
                right_avg = 0
            else:
                right_avg = (total_sum - left_sum) // right_count
                
            # Absolute difference
            diff = abs(left_avg - right_avg)
            
            # Update minimum average difference and best index
            if diff < min_avg_diff:
                min_avg_diff = diff
                best_index = i
                
        return best_index
```

## Why This Works
By pre-calculating the total sum, we avoid repeating addition steps. Maintaining a running `left_sum` allows us to compute both prefix and suffix averages in constant $O(1)$ time per loop iteration, transforming an otherwise expensive problem into a swift, single-pass linear scan.

---
<sub>Generated 2026-12-08 11:10 UTC by the Daily LeetCode Explainer (Gemini) • language: Python • not submitted automatically.</sub>
