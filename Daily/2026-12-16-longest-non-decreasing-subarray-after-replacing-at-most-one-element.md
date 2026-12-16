# [3738] Longest Non-Decreasing Subarray After Replacing at Most One Element

**Difficulty:** Medium &nbsp;·&nbsp; **Daily Challenge:** 2026-12-16 &nbsp;·&nbsp; [Open on LeetCode](https://leetcode.com/problems/longest-non-decreasing-subarray-after-replacing-at-most-one-element/)

**Topics:** Array, Dynamic Programming

> 🧠 Auto-generated study note. Read it, understand it, then **paste the solution yourself** on LeetCode. Nothing here is auto-submitted.

---

## Original Problem

You are given an integer array nums.

You are allowed to replace at most one element in the array with any other integer value of your choice.

Return the length of the longest non-decreasing subarray that can be obtained after performing at most one replacement.

An array is said to be non-decreasing if each element is greater than or equal to its previous one (if it exists).

Example 1:

Input: nums = [1,2,3,1,2]

Output: 4

Explanation:

Replacing nums[3] = 1 with 3 gives the array [1, 2, 3, 3, 2].

The longest non-decreasing subarray is [1, 2, 3, 3], which has a length of 4.

Example 2:

Input: nums = [2,2,2,2,2]

Output: 5

Explanation:

All elements in nums are equal, so it is already non-decreasing and the entire nums forms a subarray of length 5.

Constraints:

- 1 <= nums.length <= 10^5

- -10^9 <= nums[i] <= 10^9​​​​​​​

**Examples / sample tests:**

```
[1,2,3,1,2]
[2,2,2,2,2]
```

---

## Problem Summary
Find the length of the longest contiguous subsegment in `nums` that becomes **non-decreasing** (each element $\ge$ previous) after changing **at most one** element to any value.

## Intuition
We want to find a non-decreasing subarray. Normally, without replacements, we just track adjacent elements where `nums[i] <= nums[i+1]`. 

With **one replacement allowed**, we can "bridge" two separate non-decreasing subarrays together. Imagine a break in the non-decreasing order at index `i`. If we replace `nums[i]`, we can glue the left non-decreasing segment ending at `i-1` and the right non-decreasing segment starting at `i+1` into a single long valid subarray, provided the bridge works (`nums[i-1] <= nums[i+1]`). Even if we don't bridge, the answer could just be a pure non-decreasing segment anywhere in the array.

## Approach
1. **Precompute Prefixes**: Build an array `pref` where `pref[i]` is the length of the longest non-decreasing subarray ending at index `i`.
   - If `nums[i] >= nums[i-1]`, `pref[i] = pref[i-1] + 1`, else `pref[i] = 1`.
2. **Precompute Suffixes**: Build an array `suff` where `suff[i]` is the length of the longest non-decreasing subarray starting at index `i`.
   - If `nums[i] <= nums[i+1]`, `suff[i] = suff[i+1] + 1`, else `suff[i] = 1`.
3. **Initialize Answer**: Start by considering zero replacements: the max of all `pref[i]` and `suff[i]`. Also consider single isolated elements (`ans = 1`).
4. **Try Bridging at Every Index**: For any index `i` (from `1` to `n-2`), we can replace `nums[i]` to connect the left part ending at `i-1` and the right part starting at `i+1`. 
   - If `nums[i-1] <= nums[i+1]`, we can form a valid subarray of length `pref[i-1] + suff[i+1] + 1` (where `+1` accounts for the replaced element `nums[i]`).
   - We can also check if changing `nums[i-1]` allows connecting with `suff[i]` (`pref[i-1] + suff[i]`) or changing `nums[i+1]` allows connecting with `pref[i]` (`pref[i] + suff[i+1]`).
5. Return the maximum length found across all checks.

## Visualization
```mermaid
graph TD
    subgraph "Left Segment (Ends at i-1)"
        A["... <= nums[i-1]"]
    end
    subgraph "Replaced Element"
        B["nums[i] (changed)"]
    end
    subgraph "Right Segment (Starts at i+1)"
        C["nums[i+1] <= ..."]
    end
    
    A -->|"nums[i-1] <= nums[i+1]"| B
    B --> C
```

## Dry Run
Walk-through for `nums = [1, 2, 3, 1, 2]` ($n = 5$):

- `pref` array (non-decreasing ending at `i`): `[1, 2, 3, 1, 2]`
- `suff` array (non-decreasing starting at `i`): `[3, 2, 1, 2, 1]`

| Index $i$ | `nums[i]` | `pref[i]` | `suff[i]` | Check bridge at $i$ (`nums[i-1] <= nums[i+1]`) | Combined Length (`pref[i-1] + suff[i+1] + 1`) | Max Answer Update |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 0 | 1 | 1 | 3 | — | — | max(1, 3) = 3 |
| 1 | 2 | 2 | 2 | — | — | max(3, 2) = 3 |
| 2 | 3 | 3 | 1 | — | — | max(3, 3) = 3 |
| **3** | **1** | **1** | **2** | `nums[2] (3) <= nums[4] (2)`? **False** | — | — |
| *Alternative bridge check around index 3*: Can we connect `pref[3-1]` and `suff[3]`? `nums[2] <= nums[3]`? `3 <= 1` (False). What about replacing `nums[3]` so `nums[2] <= new_val <= nums[4]`? Yes, `pref[2] + suff[4]` = $3 + 1 = 4$. |

Final Result: **4** (subbaray `[1, 2, 3, 3]` formed by replacing `nums[3]=1` with `3`).

## Complexity
- **Time Complexity:** $O(N)$ because we iterate through the array a constant number of times to build prefix/suffix arrays and evaluate potential bridges.
- **Space Complexity:** $O(N)$ for storing the `pref` and `suff` arrays of size $N$.

## Edge Cases
- **Array of length 1 or 2:** Handled naturally; always returns the array length since 0 or 1 replacements can fix/preserve everything.
- **All elements identical:** `pref` and `suff` will cover the whole array, max length is $N$.
- **Strictly decreasing array (e.g., `[3, 2, 1]`):** Zero replacements give length 1, one replacement can at best merge two elements, returning length 2.

## Solution
```python
from typing import List

class Solution:
    def longestSubarray(self, nums: List[int]) -> int:
        n = len(nums)
        if n <= 2:
            return n
        
        pref = [1] * n
        for i in range(1, n):
            if nums[i] >= nums[i-1]:
                pref[i] = pref[i-1] + 1
        
        suff = [1] * n
        for i in range(n - 2, -1, -1):
            if nums[i] <= nums[i+1]:
                suff[i] = suff[i+1] + 1
        
        max_len = max(max(pref), max(suff))
        
        # Consider single element replacements
        for i in range(1, n - 1):
            # Option 1: Keep left part ending at i-1 and right part starting at i+1
            if nums[i-1] <= nums[i+1]:
                max_len = max(max_len, pref[i-1] + suff[i+1] + 1)
            
            # Option 2: Extend left part up to i by replacing nums[i] to match nums[i-1]
            max_len = max(max_len, pref[i-1] + 1)
            
            # Option 3: Extend right part down to i by replacing nums[i] to match nums[i+1]
            max_len = max(max_len, suff[i+1] + 1)
            
        return max_len
```

## Why This Works
Every longest non-decreasing subarray with at most one replacement either lies entirely within a naturally non-decreasing segment (captured by `pref` or `suff`), or it bridges across a single violation index $i$ by changing `nums[i]` to seamlessly connect the maximum valid left prefix and right suffix. Precomputing prefix and suffix lengths allows us to test all such bridging candidates in $O(1)$ time per index.

---
<sub>Generated 2026-12-16 11:53 UTC by the Daily LeetCode Explainer (Gemini) • language: Python • not submitted automatically.</sub>
