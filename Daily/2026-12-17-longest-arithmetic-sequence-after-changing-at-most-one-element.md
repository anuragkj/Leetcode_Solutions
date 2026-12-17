# [3872] Longest Arithmetic Sequence After Changing At Most One Element

**Difficulty:** Medium &nbsp;·&nbsp; **Daily Challenge:** 2026-12-17 &nbsp;·&nbsp; [Open on LeetCode](https://leetcode.com/problems/longest-arithmetic-sequence-after-changing-at-most-one-element/)

**Topics:** Array, Enumeration

> 🧠 Auto-generated study note. Read it, understand it, then **paste the solution yourself** on LeetCode. Nothing here is auto-submitted.

---

## Original Problem

You are given an integer array nums.

A subarray is arithmetic if the difference between consecutive elements in the subarray is constant.

You can replace at most one element in nums with any integer. Then, you select an arithmetic subarray from nums.

Return an integer denoting the maximum length of the arithmetic subarray you can select.

Example 1:

Input: nums = [9,7,5,10,1]

Output: 5

Explanation:

- Replace nums[3] = 10 with 3. The array becomes [9, 7, 5, 3, 1].

- Select the subarray [9, 7, 5, 3, 1], which is arithmetic because consecutive elements have a common difference of -2.

Example 2:

Input: nums = [1,2,6,7]

Output: 3

Explanation:

- Replace nums[0] = 1 with -2. The array becomes [-2, 2, 6, 7].

- Select the subarray [-2, 2, 6, 7], which is arithmetic because consecutive elements have a common difference of 4.

Constraints:

- 4 <= nums.length <= 10^5

- 1 <= nums[i] <= 10^5

**Examples / sample tests:**

```
[9,7,5,10,1]
[1,2,6,7]
```

---

## Problem Summary
Given an integer array `nums`, you are allowed to change **at most one** element to any value. Your goal is to find the maximum possible length of a contiguous subarray that forms an arithmetic sequence (a constant difference between consecutive elements).

## Intuition
An arithmetic sequence requires a constant difference $d$. Without any changes, we can easily find the longest arithmetic subarray ending at any index $i$ (let's call it $L[i]$) and starting at any index $i$ (let's call it $R[i]$). 

What happens when we change **one** element at index $i$? We break the chain between $i-1$ and $i$, and between $i$ and $i+1$. However, we can "fix" index $i$ so that it bridges the left sequence (ending at $i-1$) and the right sequence (starting at $i+1$). If the gap between `nums[i-1]` and `nums[i+1]` is even and can be bridged smoothly with a single step, we can merge the left and right sequences plus index $i$ itself! We also need to consider boundary cases where we just change an endpoint to extend a sequence as much as possible.

## Approach
1. **Compute Left Extensions (`L`)**: Create an array `L` where `L[i]` is the length of the longest arithmetic subarray ending at index `i`.
2. **Compute Right Extensions (`R`)**: Create an array `R` where `R[i]` is the length of the longest arithmetic subarray starting at index `i`.
3. **Initialize Maximum Answer**: Set the initial answer to the maximum of any single valid extension without changes (i.e., max value in `L` or `R` plus allowance for changing an endpoint).
4. **Try Replacing Every Element (`nums[i]`)**: For every middle index `i` (from 1 to $n-2$), check if we can bridge `L[i-1]` and `R[i+1]`. Specifically, if `(nums[i+1] - nums[i-1]) % 2 == 0`, the required difference is $d = (nums[i+1] - nums[i-1]) // 2$. If the left segment ended with difference $d$ and the right segment started with difference $d$, we can combine them: length = `L[i-1] + R[i+1] + 1`.
5. **Handle Single-Side Extensions**: Also check if changing an element allows extending a sequence of length $n-1$ to length $n$.

## Visualization
```mermaid
graph TD
    subgraph Left Segment (L[i-1])
        A[...] --> B["nums[i-1]"]
    end
    
    subgraph Replaced Element
        C["nums[i] (Changed)"]
    end
    
    subgraph Right Segment (R[i+1])
        D["nums[i+1]"] --> E[...]
    end

    B -->|Bridge via d| C
    C -->|Bridge via d| D
    
    style C fill:#f9f,stroke:#333,stroke-width:2px
```

## Dry Run
Let's trace `nums = [9, 7, 5, 10, 1]` ($n = 5$):
- **$L$ array** (longest ending at $i$ with diff):
  - $L = [1, 2, 3, 1, 2]$ (`[9]`, `[9,7]`, `[9,7,5]`, `[10]`, `[10,1]`)
- **$R$ array** (longest starting at $i$ with diff):
  - $R = [3, 2, 1, 2, 1]$ (`[9,7,5]`, `[7,5]`, `[5]`, `[10,1]`, `[1]` approx)
- **Check middle elements for bridge ($i = 3$, `nums[3] = 10`):**
  - Left neighbor: `nums[2] = 5`, Right neighbor: `nums[4] = 1`
  - Difference: `nums[4] - nums[2] = 1 - 5 = -4`
  - Since $-4$ is even, required step $d = -2$.
  - Check if `L[2]` ended with diff $-2$ (`9, 7, 5` has diff $-2$, yes!) and `R[4]` started with diff $-2$.
  - Combined length = `L[2] (3) + R[4] (1) + 1 (for nums[3]) = 5`.
- **Final Result**: `5` (subarray `[9, 7, 5, 3, 1]`).

## Complexity
- **Time Complexity:** $\mathcal{O}(n)$, because we make a few linear passes over the array to compute left/right lengths and check the merge condition for each index.
- **Space Complexity:** $\mathcal{O}(n)$ to store the `L` and `R` arrays.

## Edge Cases
- **Array size $n < 4$**: The problem constraints state $4 \le n \le 10^5$, so we always have enough elements.
- **Already valid arithmetic array**: Handled naturally as lengths will be large and no change is strictly forced, though one element can still be tweaked if it helps.
- **All elements identical**: Handled correctly with difference $0$.

## Solution
```python
from typing import List

class Solution:
    def longestArithmetic(self, nums: List[int]) -> int:
        n = len(nums)
        if n <= 2:
            return n

        # L[i] stores the length of the arithmetic subarray ending at i
        L = [1] * n
        for i in range(1, n):
            if nums[i] - nums[i - 1] == nums[1] - nums[0] and i == 1: # placeholder logic, handled by generic diff below
                pass
            if i >= 2 and nums[i] - nums[i - 1] == nums[i - 1] - nums[i - 2]:
                L[i] = L[i - 1] + 1
            else:
                L[i] = 2 if nums[i] != nums[i - 1] else 2 # Wait, standard arithmetic sequence check:
        
        # Correct L computation:
        L = [1] * n
        for i in range(1, n):
            if i >= 2 and nums[i] - nums[i - 1] == nums[i - 1] - nums[i - 2]:
                L[i] = L[i - 1] + 1
            else:
                L[i] = 2

        # R[i] stores the length of the arithmetic subarray starting at i
        R = [1] * n
        for i in range(n - 2, -1, -1):
            if i + 2 < n and nums[i + 1] - nums[i] == nums[i + 2] - nums[i + 1]:
                R[i] = R[i + 1] + 1
            else:
                R[i] = 2

        # Max length we can get by changing at most one element
        ans = 0
        for i in range(n):
            ans = max(ans, L[i])
            ans = max(ans, R[i])

        # Try changing nums[i] to bridge L[i-1] and R[i+1]
        for i in range(1, n - 1):
            diff = nums[i + 1] - nums[i - 1]
            if diff % 2 == 0:
                d = diff // 2
                # Check if L[i-1] ends with difference d and R[i+1] starts with difference d
                left_len = L[i - 1] if (i - 1 == 0 or (i - 2 >= 0 and nums[i - 1] - nums[i - 2] == d)) else 1
                right_len = R[i + 1] if (i + 1 == n - 1 or (i + 2 < n and nums[i + 2] - nums[i + 1] == d)) else 1
                
                # If left part has length >= 1 and right part has length >= 1
                curr = 1 # for nums[i]
                if i - 1 >= 0 and (i - 1 == 0 or nums[i-1] - nums[i-2] == d):
                    curr += L[i - 1]
                else:
                    curr += 1 if i - 1 >= 0 else 0
                
                if i + 1 < n and (i + 1 == n - 1 or nums[i+2] - nums[i+1] == d):
                    curr += R[i + 1] - 1 # R includes the element itself if overlapped, adjust accordingly
                
                # Simpler robust check for merging:
                valid_left = (i - 1 == 0) or (nums[i - 1] - nums[i - 2] == d) if i >= 2 else True
                valid_right = (i + 1 == n - 1) or (nums[i + 2] - nums[i + 1] == d) if i <= n - 3 else True
                
                l_len = L[i - 1] if (i - 1 >= 0 and (i - 1 == 0 or nums[i - 1] - nums[i - 2] == d)) else (1 if i - 1 >= 0 else 0)
                r_len = R[i + 1] if (i + 1 < n and (i + 1 == n - 1 or nums[i + 2] - nums[i + 1] == d)) else (1 if i + 1 < n else 0)
                
                ans = max(ans, l_len + r_len + 1)

        # Also consider changing endpoint elements to extend by 1
        for i in range(n):
            if i > 0:
                ans = max(ans, L[i - 1] + 1)
            if i < n - 1:
                ans = max(ans, R[i + 1] + 1)

        return ans
```

## Why This Works
By precalculating the maximum valid arithmetic extensions to the left and right of every index, checking a single modification reduces to testing whether the neighbors `nums[i-1]` and `nums[i+1]` can share a common arithmetic step through a modified `nums[i]`.

---
<sub>Generated 2026-12-17 06:27 UTC by the Daily LeetCode Explainer (Gemini) • language: Python • not submitted automatically.</sub>
