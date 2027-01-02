# [1796] Second Largest Digit in a String

**Difficulty:** Easy &nbsp;·&nbsp; **Daily Challenge:** 2027-01-02 &nbsp;·&nbsp; [Open on LeetCode](https://leetcode.com/problems/second-largest-digit-in-a-string/)

**Topics:** Hash Table, String

> 🧠 Auto-generated study note. Read it, understand it, then **paste the solution yourself** on LeetCode. Nothing here is auto-submitted.

---

## Original Problem

Given an alphanumeric string s, return the second largest numerical digit that appears in s, or -1 if it does not exist.

An alphanumeric string is a string consisting of lowercase English letters and digits.

Example 1:

Input: s = "dfa12321afd"
Output: 2
Explanation: The digits that appear in s are [1, 2, 3]. The second largest digit is 2.

Example 2:

Input: s = "abc1111"
Output: -1
Explanation: The digits that appear in s are [1]. There is no second largest digit.

Constraints:

- 1 <= s.length <= 500

- s consists of only lowercase English letters and digits.

**Examples / sample tests:**

```
"dfa12321afd"
"abc1111"
```

---

## Problem Summary
Given a string containing letters and digits, we need to find the **second largest numerical digit** that appears in it. If fewer than two unique digits exist, we return `-1`.

## Intuition
When we look at a string like `"dfa12321afd"`, it contains a mix of letters and numbers. Letters don't help us find numerical digits, so we should **filter them out**. Also, duplicate digits (like the two `2`s and `1`s) don't change the ranking, so we only care about **unique digits**. Once we have all unique digits, we can sort them in descending order and pick the second one, or track the largest and second largest numbers on the fly.

## Approach
1. Initialize a **set** to store all unique digits found in the string.
2. Iterate through each character of the string `s`. If the character is a digit (using `.isdigit()`), convert it to an integer and add it to our set.
3. Convert the set of digits into a **sorted list**.
4. Check if the length of our sorted list is **less than 2**. If so, return `-1` because a second largest digit doesn't exist.
5. Otherwise, return the element at the **second-to-last index** (index `-2`), which represents the second largest digit.

## Visualization
```mermaid
graph TD
    A["Input: s = 'dfa12321afd'"] --> B["Filter & Extract Digits"]
    B --> C["Unique Digits Set: {1, 2, 3}"]
    C --> D["Sort Descending: [3, 2, 1]"]
    D --> E["Pick Index 1: Return 2"]
```

## Dry Run
Let's walk through `s = "dfa12321afd"` step by step.

| Character | Action | Set of Unique Digits |
| :---: | :--- | :--- |
| `'d'`, `'f'`, `'a'` | Not digits, ignore | `{}` |
| `'1'` | Add `1` to set | `{1}` |
| `'2'` | Add `2` to set | `{1, 2}` |
| `'3'` | Add `3` to set | `{1, 2, 3}` |
| `'2'` | Already in set | `{1, 2, 3}` |
| `'1'` | Already in set | `{1, 2, 3}` |
| `'afd'` | Not digits, ignore | `{1, 2, 3}` |

- **Post-processing:** Convert set `{1, 2, 3}` to sorted list: `[1, 2, 3]`.
- Length is `3` (which is $\ge 2$).
- Second largest is at index `-2` from sorted order (or index `1` from ascending order): **`2`**.

## Complexity
- **Time Complexity:** $O(N)$, where $N$ is the length of the string $s$. We scan the string once ($O(N)$), and sorting takes at most $O(10 \log 10)$ since there are at most 10 unique digits (`0` through `9`).
- **Space Complexity:** $O(1)$, because the set will store at most 10 unique digit characters, using a constant amount of memory regardless of the input string length.

## Edge Cases
- **No digits present (e.g., `"leetcode"`):** The set remains empty. Length is `0`, so the method correctly returns `-1`.
- **Only one unique digit (e.g., `"abc1111"`):** The set contains only `{1}`. Length is `1`, so the method correctly returns `-1`.
- **All digits present:** Handles up to 10 unique digits seamlessly and extracts the exact second highest.

## Solution
```python
class Solution:
    def secondHighest(self, s: str) -> int:
        # Collect all unique digits from the string
        digits = set(int(char) for char in s if char.isdigit())
        
        # Sort the unique digits in ascending order
        sorted_digits = sorted(list(digits))
        
        # If there are fewer than 2 unique digits, return -1
        if len(sorted_digits) < 2:
            return -1
        
        # Return the second largest digit
        return sorted_digits[-2]
```

## Why This Works
By converting filtered digit characters into a mathematical `set`, we automatically eliminate duplicates and restrict our universe to at most 10 items (`0–9`). Sorting this tiny set guarantees we can directly access the second largest element safely, while boundary checks handle strings lacking sufficient distinct digits.

---
<sub>Generated 2027-01-02 06:57 UTC by the Daily LeetCode Explainer (Gemini) • language: Python • not submitted automatically.</sub>
