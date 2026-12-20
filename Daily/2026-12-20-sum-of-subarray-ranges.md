# [2104] Sum of Subarray Ranges

**Difficulty:** Medium &nbsp;·&nbsp; **Daily Challenge:** 2026-12-20 &nbsp;·&nbsp; [Open on LeetCode](https://leetcode.com/problems/sum-of-subarray-ranges/)

**Topics:** Array, Stack, Monotonic Stack

> 🧠 Auto-generated study note. Read it, understand it, then **paste the solution yourself** on LeetCode. Nothing here is auto-submitted.

---

## Original Problem

You are given an integer array nums. The range of a subarray of nums is the difference between the largest and smallest element in the subarray.

Return the sum of all subarray ranges of nums.

A subarray is a contiguous non-empty sequence of elements within an array.

Example 1:

Input: nums = [1,2,3]
Output: 4
Explanation: The 6 subarrays of nums are the following:
[1], range = largest - smallest = 1 - 1 = 0
[2], range = 2 - 2 = 0
[3], range = 3 - 3 = 0
[1,2], range = 2 - 1 = 1
[2,3], range = 3 - 2 = 1
[1,2,3], range = 3 - 1 = 2
So the sum of all ranges is 0 + 0 + 0 + 1 + 1 + 2 = 4.

Example 2:

Input: nums = [1,3,3]
Output: 4
Explanation: The 6 subarrays of nums are the following:
[1], range = largest - smallest = 1 - 1 = 0
[3], range = 3 - 3 = 0
[3], range = 3 - 3 = 0
[1,3], range = 3 - 1 = 2
[3,3], range = 3 - 3 = 0
[1,3,3], range = 3 - 1 = 2
So the sum of all ranges is 0 + 0 + 0 + 2 + 0 + 2 = 4.

Example 3:

Input: nums = [4,-2,-3,4,1]
Output: 59
Explanation: The sum of all subarray ranges of nums is 59.

Constraints:

- 1 <= nums.length <= 1000

- -10^9 <= nums[i] <= 10^9

Follow-up: Could you find a solution with O(n) time complexity?

**Examples / sample tests:**

```
[1,2,3]
[1,3,3]
[4,-2,-3,4,1]
```

---

## Problem Summary
We need to find the sum of the **range** (maximum minus minimum) across all possible contiguous subarrays of a given array `nums`. A naive nested loop approach takes $O(n^2)$ time, but we can solve this optimally in **$O(n)$ time** using monotonic stacks.

## Intuition
The range of a subarray is defined as $\text{max} - \text{min}$. By linearity of summation, the total sum of ranges equals:
$$\sum (\text{max of subarray}) - \sum (\text{min of subarray})$$
This means we can compute the sum of all subarray **maximums** and subtract the sum of all subarray **minimums**. 
To do this in $O(n)$, we ask for each element: *"For how many subarrays is this element the absolute minimum (or maximum)?"* Using a **monotonic stack**, we can efficiently find the previous and next elements that are smaller (or larger), which tells us the exact left and right boundaries of all subarrays where our current element reigns supreme.

## Approach
1. Compute the **Sum of Subarray Minimums**:
   - Use a monotonic increasing stack to find the span (left and right boundaries) for each element where it acts as the minimum.
   - For each element at index `i`, count how many subarrays have `nums[i]` as their minimum: `(i - left_bound) * (right_bound - i)`.
   - Add `nums[i] * count` to our minimum sum.
2. Compute the **Sum of Subarray Maximums**:
   - Repeat the exact same logic using a monotonic decreasing stack to find where each element acts as the maximum.
3. Return `Sum of Maximums - Sum of Minimums`.

## Visualization
```mermaid
graph TD
    subgraph "Monotonic Stack Concept"
        A["Array: [1, 2, 3]"] --> B["Find bounds where each element is Min/Max"]
        B --> C["Element '2' is min in subarrays: [2], [2, 3]"]
        C --> D["Contribution = nums[i] * left_count * right_count"]
    end
```

## Dry Run
Let's trace `nums = [1, 2, 3]` for **Minimums**:
- `nums[0] = 1`: Left boundary = -1, Right boundary = 3. Count = $(0 - (-1)) \times (3 - 0) = 3$. Contribution = $1 \times 3 = 3$.
- `nums[1] = 2`: Left boundary = 0, Right boundary = 3. Count = $(1 - 0) \times (3 - 1) = 2$. Contribution = $2 \times 2 = 4$.
- `nums[2] = 3`: Left boundary = 1, Right boundary = 3. Count = $(2 - 1) \times (3 - 2) = 1$. Contribution = $3 \times 1 = 3$.
- Total Sum of Minimums = $3 + 4 + 3 = 10$.

For **Maximums**:
- `nums[0] = 1`: Count = 1. Contribution = $1 \times 1 = 1$.
- `nums[1] = 2`: Count = 2. Contribution = $2 \times 2 = 4$.
- `nums[2] = 3`: Count = 3. Contribution = $3 \times 3 = 9$.
- Total Sum of Maximums = $1 + 4 + 9 = 14$.

Result = `Sum(Max) - Sum(Min)` = $14 - 10 = 4$.

## Complexity
- **Time Complexity:** $O(n)$. Each element is pushed and popped from the monotonic stack at most once.
- **Space Complexity:** $O(n)$ to store the stack and boundary arrays.

## Edge Cases
- **Single element array (`[5]`):** Returns `0` correctly because max equals min.
- **Duplicate elements (`[3, 3, 3]`):** Handled cleanly by strict/non-strict inequality checks in the stack to prevent double-counting identical values.
- **Negative numbers (`[-2, -3, 4]`):** Monotonic stack logic remains completely valid regardless of sign.

## Solution
```python
class Solution:
    def subArrayRanges(self, nums: list[int]) -> int:
        n = len(nums)
        
        # Helper to calculate sum of minimums
        def sumOfMinimums():
            stack = []
            left = [-1] * n
            right = [n] * n
            
            for i in range(n):
                while stack and nums[stack[-1]] >= nums[i]:
                    stack.pop()
                if stack:
                    left[i] = stack[-1]
                stack.append(i)
                
            stack = []
            for i in range(n - 1, -1, -1):
                while stack and nums[stack[-1]] > nums[i]:
                    stack.pop()
                if stack:
                    right[i] = stack[-1]
                stack.append(i)
                
            total_min = 0
            for i in range(n):
                left_count = i - left[i]
                right_count = right[i] - i
                total_min += nums[i] * left_count * right_count
            return total_min

        # Helper to calculate sum of maximums
        def sumOfMaximums():
            stack = []
            left = [-1] * n
            right = [n] * n
            
            for i in range(n):
                while stack and nums[stack[-1]] <= nums[i]:
                    stack.pop()
                if stack:
                    left[i] = stack[-1]
                stack.append(i)
                
            stack = []
            for i in range(n - 1, -1, -1):
                while stack and nums[stack[-1]] < nums[i]:
                    stack.pop()
                if stack:
                    right[i] = stack[-1]
                stack.append(i)
                
            total_max = 0
            for i in range(n):
                left_count = i - left[i]
                right_count = right[i] - i
                total_max += nums[i] * left_count * right_count
            return total_max

        return sumOfMaximums() - sumOfMinimums()
```

## Why This Works
By splitting the range calculation into $\sum \text{max} - \sum \text{min}$ and using monotonic stacks to find how many subarrays each element bounds, we avoid the exponential blowup of checking every single subarray, reducing an $O(n^2)$ problem to $O(n)$ by counting contributions element-by-element.

---
<sub>Generated 2026-12-20 05:31 UTC by the Daily LeetCode Explainer (Gemini) • language: Python • not submitted automatically.</sub>
