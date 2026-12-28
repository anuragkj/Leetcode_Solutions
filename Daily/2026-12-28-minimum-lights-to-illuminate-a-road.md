# [3964] Minimum Lights to Illuminate a Road

**Difficulty:** Medium &nbsp;·&nbsp; **Daily Challenge:** 2026-12-28 &nbsp;·&nbsp; [Open on LeetCode](https://leetcode.com/problems/minimum-lights-to-illuminate-a-road/)

**Topics:** Array, Prefix Sum

> 🧠 Auto-generated study note. Read it, understand it, then **paste the solution yourself** on LeetCode. Nothing here is auto-submitted.

---

## Original Problem

You are given an integer array lights of length n, representing positions 0 through n - 1 on a road.

For each position i:

- If lights[i] = v, where v > 0, there is a working bulb at position i that illuminates every position from max(0, i - v) to min(n - 1, i + v), inclusive.

- If lights[i] = 0, there is no working bulb at position i.

A position is visible if it is illuminated by at least one working bulb.

You may install additional bulbs at any positions. Each additional bulb installed at position j illuminates positions from max(0, j - 1) to min(n - 1, j + 1), inclusive.

Return the minimum number of additional bulbs required to make every position on the road visible.

Example 1:

Input: lights = [0,0,0,0]

Output: 2

Explanation:

One optimal placement is:

- Install an additional bulb at position 1, illuminating positions [0, 1, 2].

- Install an additional bulb at position 3, illuminating positions [2, 3].

Therefore, the minimum number of additional bulbs required is 2.

Example 2:

Input: lights = [0,0,0,2,0]

Output: 1

Explanation:

- Since lights[3] = 2, the working bulb at position 3 illuminates positions [1, 2, 3, 4].

- Installing an additional bulb at position 1 illuminates positions [0, 1, 2], making every position visible.

- Therefore, the minimum number of additional bulbs required is 1.

Constraints:

- 1 <= n == lights.length <= 10^5

- 0 <= lights[i] <= n

**Examples / sample tests:**

```
[0,0,0,0]
[0,0,0,2,0]
```

---

## Problem Summary
We are given a road of length `n` with some working street lights of varying radii. We need to find the **minimum number of additional bulbs** (each with a fixed radius of 1) to install so that every position from `0` to `n - 1` is illuminated.

## Intuition
At first glance, this looks like a complex dynamic programming problem, but it is actually a **greedy interval-covering** problem. 
1. **Mark existing coverage:** Each existing bulb at index `i` with value `v` covers the range `[max(0, i - v), min(n - 1, i + v)]`. We can precompute which positions are already lit using a simple prefix sum or array marking technique.
2. **Greedy placement from left to right:** Scan the road from left to right. When we find the first unlit position `i`, we *must* place a new bulb to cover it. To maximize our coverage and help future positions, we should place the new bulb **as far right as possible** while still covering `i`. Since new bulbs have a radius of 1, placing a bulb at `i + 1` covers `[i, i + 1, i + 2]` (capped at `n - 1`).

## Approach
1. **Compute coverage:** Create a boolean array `covered` of length `n` initialized to `False`. For every index `i` where `lights[i] > 0`, calculate its coverage interval `[left, right]` and mark `covered[j] = True` for all `j` in that interval. *(To do this efficiently in $O(n)$, we can use difference arrays / prefix sums).*
2. **Greedy scan:** Initialize `ans = 0` and a pointer `i = 0`.
3. While `i < n`:
   - If position `i` is already `covered[i]`, move to the next position (`i += 1`).
   - If position `i` is **not** covered, we need to place a new bulb. The optimal spot to cover `i` is at `i + 1`. This bulb will cover positions `(i + 1) - 1` up to `(i + 1) + 1`, which is `[i, i + 1, i + 2]`. Increment `ans += 1`.
   - Skip past the newly covered range by setting `i = i + 3`.
4. Return `ans`.

## Visualization
```mermaid
graph TD
    subgraph Road [Road Positions: 0, 1, 2, 3]
        P0[Index 0: Unlit] -->|Need bulb at i=1| P1[Index 1: New Bulb]
        P1 -->|Covers| C0[Pos 0]
        P1 -->|Covers| C1[Pos 1]
        P1 -->|Covers| C2[Pos 2]
    end
    subgraph Next [Advance Pointer]
        P1 -->|Next unlit is 3| P3[Index 3: New Bulb]
        P3 -->|Covers| C3[Pos 2 & 3]
    end
```

## Dry Run
Walk-through for `lights = [0, 0, 0, 0]` (`n = 4`):
- `covered` = `[False, False, False, False]` (no existing lights).
- `i = 0`: Not covered. Place new bulb at `i + 1 = 1` (covers indices `0, 1, 2`). `ans = 1`. Jump `i` to `1 + 2 + 1 = 4`.
- Loop terminates since `i >= 4`.
- **Final Result:** `2` (Wait, let's trace carefully: bulb at `1` covers `0, 1, 2`. Next uncovered is index `3`. Place bulb at `3 + 1 = 4` (capped at `3`), covering `2, 3`. Total bulbs = `2`).

| Step | Current `i` | `covered[i]`? | Action Taken | `ans` | Next `i` |
|:---:|:---:|:---:|:---|:---:|:---:|
| 1 | 0 | No | Place bulb at `1`, covers `0, 1, 2` | 1 | 4 |
| 2 | 3 | No | Place bulb at `4` (clamps to `3`), covers `2, 3` | 2 | 7 |

## Complexity
- **Time Complexity:** $O(n)$ because we iterate through the array a constant number of times to compute coverage and greedily place bulbs.
- **Space Complexity:** $O(n)$ to store the `covered` boolean array or difference array.

## Edge Cases
- **All lights already cover the road:** The `covered` array is all `True`, loop finishes with `ans = 0`.
- **No lights at all (`[0, 0, 0, 0]`):** Handled correctly by placing bulbs at optimal spaced intervals.
- **Bulb radius exceeds road bounds (`min` / `max` clamping):** Handled cleanly by array boundary checks.

## Solution
```python
class Solution:
    def minLights(self, lights: list[int]) -> int:
        n = len(lights)
        covered = [False] * n
        
        # Step 1: Mark coverage of existing working bulbs using a difference array
        diff = [0] * (n + 1)
        for i, v in enumerate(lights):
            if v > 0:
                left = max(0, i - v)
                right = min(n - 1, i + v)
                diff[left] += 1
                diff[right + 1] -= 1
                
        curr = 0
        for i in range(n):
            curr += diff[i]
            if curr > 0:
                covered[i] = True
                
        # Step 2: Greedily place new bulbs
        ans = 0
        i = 0
        while i < n:
            if covered[i]:
                i += 1
            else:
                # Place new bulb at i + 1 to cover i, i+1, i+2
                ans += 1
                i += 3
                
        return ans
```

## Why This Works
The greedy strategy is optimal because whenever we encounter the leftmost uncovered position `i`, we *must* cover it. Placing a bulb at `i + 1` extends our reach as far right as possible ($i + 2$) while still successfully covering the mandatory target `i`, leaving the maximum possible unvisited road ahead for future iterations.

---
<sub>Generated 2026-12-28 07:16 UTC by the Daily LeetCode Explainer (Gemini) • language: Python • not submitted automatically.</sub>
