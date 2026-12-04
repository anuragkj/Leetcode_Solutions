# [3884] First Matching Character From Both Ends

**Difficulty:** Easy &nbsp;·&nbsp; **Daily Challenge:** 2026-12-04 &nbsp;·&nbsp; [Open on LeetCode](https://leetcode.com/problems/first-matching-character-from-both-ends/)

**Topics:** Two Pointers, String

> 🧠 Auto-generated study note. Read it, understand it, then **paste the solution yourself** on LeetCode. Nothing here is auto-submitted.

---

## Original Problem

You are given a string s of length n consisting of lowercase English letters.

Return the smallest index i such that s[i] == s[n - i - 1].

If no such index exists, return -1.

Example 1:

Input: s = "abcacbd"

Output: 1

Explanation:

At index i = 1, s[1] and s[5] are both 'b'.

No smaller index satisfies the condition, so the answer is 1.

Example 2:

Input: s = "abc"

Output: 1

Explanation:

​​​​​​​At index i = 1, the two compared positions coincide, so both characters are 'b'.

No smaller index satisfies the condition, so the answer is 1.

Example 3:

Input: s = "abcdab"

Output: -1

Explanation:

​​​​​​​For every index i, the characters at positions i and n - i - 1 are different.

Therefore, no valid index exists, so the answer is -1.

Constraints:

- 1 <= n == s.length <= 100

- s consists of lowercase English letters.

**Examples / sample tests:**

```
"abcacbd"
"abc"
"abcdab"
```

---

## Problem Summary
Given a string `s`, we need to find the **smallest index `i`** where the character at index `i` equals the character at the symmetric position from the end, `n - i - 1`. If no such index exists, we return `-1`.

## Intuition
The problem asks us to compare characters from both ends of the string simultaneously. As `i` increases from `0` to `n - 1`, the left pointer moves forward (`i`) while its counterpart moves backward (`n - i - 1`). Since we want the **smallest** valid index `i`, we can simply check every index in increasing order from `0` up to `n - 1`. The very first index that satisfies the condition `s[i] == s[n - i - 1]` is our answer.

## Approach
1. Get the length of the string, `n = len(s)`.
2. Iterate through each index `i` from `0` to `n - 1` using a `for` loop.
3. Inside the loop, check if the character at `s[i]` matches `s[n - i - 1]`.
4. The first time this condition is true, immediately return `i`.
5. If the loop finishes without finding any match, return `-1`.

## Visualization
```mermaid
graph TD
    subgraph String s = "abcacbd" (n = 7)
        i0["i = 0: s[0]='a' vs s[6]='d' (No)"]
        i1["i = 1: s[1]='b' vs s[5]='b' (MATCH!) -> Return 1"]
    end
```

## Dry Run
Let's trace `s = "abcacbd"` where `n = 7`. We check indices `i` from `0` to `6`:

| `i` | `n - i - 1` | `s[i]` | `s[n - i - 1]` | Match? | Action |
|:---:|:---:|:---:|:---:|:---:|:---:|
| `0` | `6 - 0 = 6` | `'a'` | `'d'` | No | Continue |
| `1` | `7 - 1 - 1 = 5` | `'b'` | `'b'` | **Yes** | **Return 1** |

**Final Result:** `1`

## Complexity
- **Time Complexity:** $O(n)$ in the worst case, because we might check up to `n` indices, where each lookup is $O(1)$.
- **Space Complexity:** $O(1)$ because we only use a few variables for iteration and string length, requiring no extra data structures.

## Edge Cases
- **Single character string (`s = "a"`):** At `i = 0`, `n - i - 1 = 0`. `s[0] == s[0]` is true, correctly returns `0`.
- **No matching characters (`s = "abcdab"`):** The loop checks all indices, finds no match, and correctly falls through to return `-1`.
- **Even length strings (`s = "abba"`):** Works seamlessly as indices meet in the middle.

## Solution
```python
class Solution:
    def firstMatchingIndex(self, s: str) -> int:
        n = len(s)
        for i in range(n):
            if s[i] == s[n - i - 1]:
                return i
        return -1
```

## Why This Works
By checking indices in strictly increasing order from `0` to `n - 1`, the first time we encounter a position `i` where `s[i] == s[n - i - 1]`, it is guaranteed to be the **smallest** possible valid index due to the left-to-right traversal order.

---
<sub>Generated 2026-12-04 01:23 UTC by the Daily LeetCode Explainer (Gemini) • language: Python • not submitted automatically.</sub>
