# [278] First Bad Version

**Difficulty:** Easy &nbsp;·&nbsp; **Daily Challenge:** 2027-01-01 &nbsp;·&nbsp; [Open on LeetCode](https://leetcode.com/problems/first-bad-version/)

**Topics:** Binary Search, Interactive

> 🧠 Auto-generated study note. Read it, understand it, then **paste the solution yourself** on LeetCode. Nothing here is auto-submitted.

---

## Original Problem

You are a product manager and currently leading a team to develop a new product. Unfortunately, the latest version of your product fails the quality check. Since each version is developed based on the previous version, all the versions after a bad version are also bad.

Suppose you have n versions [1, 2, ..., n] and you want to find out the first bad one, which causes all the following ones to be bad.

You are given an API bool isBadVersion(version) which returns whether version is bad. Implement a function to find the first bad version. You should minimize the number of calls to the API.

Example 1:

Input: n = 5, bad = 4
Output: 4
Explanation:
call isBadVersion(3) -> false
call isBadVersion(5) -> true
call isBadVersion(4) -> true
Then 4 is the first bad version.

Example 2:

Input: n = 1, bad = 1
Output: 1

Constraints:

- 1 <= bad <= n <= 2^31 - 1

**Examples / sample tests:**

```
5
4
1
1
```

---

## Problem Summary
We have versions numbered $1$ to $n$, where a single bad version causes all subsequent versions to fail. Using a provided `isBadVersion(v)` API, we need to find the **first** bad version while minimizing API calls.

## Intuition
If version `x` is bad, we know for a fact that version `x + 1`, `x + 2`, ..., `n` are also bad. Conversely, if version `x` is good, then `x - 1`, `x - 2`, ..., `1` must be good. Because the versions are sorted by state (all `False`s followed by all `True`s), we can immediately eliminate half the search space with a single query, exactly like looking up a word in a dictionary. This makes **Binary Search** the ideal tool.

## Approach
1. Initialize two pointers: `left = 1` and `right = n`.
2. Loop while `left < right`:
   - Compute the middle version: `mid = left + (right - left) // 2` (prevents integer overflow in other languages, good habit in Python).
   - Call `isBadVersion(mid)`.
3. If `isBadVersion(mid)` is `True`, the first bad version is at `mid` or to its left, so set `right = mid`.
4. If it is `False`, the first bad version must be to its right, so set `left = mid + 1`.
5. When `left == right`, the loop terminates, and `left` points to our first bad version. Return it.

## Visualization

```mermaid
graph TD
    subgraph Versions [1 to 5, Bad = 4]
        A["1 (Good)"] --> B["2 (Good)"]
        B --> C["3 (Good)"]
        C --> D["4 (Bad)"]
        D --> E["5 (Bad)"]
    end
    style C fill:#d4edda,stroke:#28a745
    style D fill:#f8d7da,stroke:#dc3545
```

Binary search homes in on the boundary where `isBadVersion` transitions from `False` to `True`.

## Dry Run
**Input:** `n = 5`, `bad = 4`

| Iteration | `left` | `right` | `mid` | `isBadVersion(mid)` | Action |
| :---: | :---: | :---: | :---: | :---: | :--- |
| 1 | 1 | 5 | 3 | `isBadVersion(3) -> False` | Good, move `left` to `mid + 1` (`4`) |
| 2 | 4 | 5 | 4 | `isBadVersion(4) -> True` | Bad, move `right` to `mid` (`4`) |
| 3 | 4 | 4 | - | Loop terminates (`left == right`) |

**Final Result:** `4`

## Complexity
- **Time Complexity:** $O(\log n)$ because the search space is halved at each step.
- **Space Complexity:** $O(1)$ since only a few pointer variables are stored.

## Edge Cases
- **`n = 1`:** Loop doesn't run (`left == right`), correctly returns `1`.
- **First version is bad (`bad = 1`):** `right` quickly shrinks down to `1`.
- **Last version is bad (`bad = n`):** `left` creeps all the way up to `n`.

## Solution
```python
# The isBadVersion API is already defined for you.
# def isBadVersion(version: int) -> bool:

class Solution:
    def firstBadVersion(self, n: int) -> int:
        left, right = 1, n
        
        while left < right:
            mid = left + (right - left) // 2
            if isBadVersion(mid):
                right = mid      # The first bad version is at mid or to the left
            else:
                left = mid + 1   # The first bad version is to the right
                
        return left
```

## Why This Works
The invariant of our search space is that the target first bad version is always trapped within the inclusive range `[left, right]`. By shrinking `right` to `mid` when `mid` is bad, and `left` to `mid + 1` when `mid` is good, we safely discard impossible elements without ever skipping the true answer, guaranteeing convergence when `left == right`.

---
<sub>Generated 2027-01-01 07:30 UTC by the Daily LeetCode Explainer (Gemini) • language: Python • not submitted automatically.</sub>
