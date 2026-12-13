# [1844] Replace All Digits with Characters

**Difficulty:** Easy &nbsp;·&nbsp; **Daily Challenge:** 2026-12-13 &nbsp;·&nbsp; [Open on LeetCode](https://leetcode.com/problems/replace-all-digits-with-characters/)

**Topics:** String

> 🧠 Auto-generated study note. Read it, understand it, then **paste the solution yourself** on LeetCode. Nothing here is auto-submitted.

---

## Original Problem

You are given a 0-indexed string s that has lowercase English letters in its even indices and digits in its odd indices.

You must perform an operation shift(c, x), where c is a character and x is a digit, that returns the x^th character after c.

- For example, shift('a', 5) = 'f' and shift('x', 0) = 'x'.

For every odd index i, you want to replace the digit s[i] with the result of the shift(s[i-1], s[i]) operation.

Return s after replacing all digits. It is guaranteed that shift(s[i-1], s[i]) will never exceed 'z'.

Note that shift(c, x) is not a preloaded function, but an operation to be implemented as part of the solution.

Example 1:

Input: s = "a1c1e1"
Output: "abcdef"
Explanation: The digits are replaced as follows:
- s[1] -> shift('a',1) = 'b'
- s[3] -> shift('c',1) = 'd'
- s[5] -> shift('e',1) = 'f'

Example 2:

Input: s = "a1b2c3d4e"
Output: "abbdcfdhe"
Explanation: The digits are replaced as follows:
- s[1] -> shift('a',1) = 'b'
- s[3] -> shift('b',2) = 'd'
- s[5] -> shift('c',3) = 'f'
- s[7] -> shift('d',4) = 'h'

Constraints:

- 1 <= s.length <= 100

- s consists only of lowercase English letters and digits.

- shift(s[i-1], s[i]) <= 'z' for all odd indices i.

**Examples / sample tests:**

```
"a1c1e1"
"a1b2c3d4e"
```

---

## Problem Summary
We are given a string where even-indexed characters are lowercase letters and odd-indexed characters are digits. We need to replace each digit with a new letter obtained by shifting the preceding letter forward in the alphabet by the digit's numerical value.

## Intuition
Python makes character math very easy because characters are backed by ASCII codes. To "shift" a character $c$ by an integer amount $x$, we can convert $c$ to its ASCII integer using `ord(c)`, add $x$, and convert it back to a character using `chr()`. Since only odd indices hold digits, we can loop through the string with a step of 2, transforming every adjacent letter-digit pair.

## Approach
1. Convert the input string $s$ into a list of characters (since Python strings are immutable).
2. Loop through the string using index $i$ starting at 1, incrementing by 2 up to the end of the string.
3. For each index $i$, the character at $i-1$ is the base letter, and $s[i]$ is the digit string.
4. Convert $s[i]$ to an integer $x$.
5. Compute the shifted character using `chr(ord(s[i-1]) + x)` and assign it back to $s[i]$.
6. Join the list back into a string and return it.

## Visualization
```mermaid
graph TD
    subgraph "Index Iteration (i = 1, 3, 5...)"
        A["s[i-1] (Letter)"] -->|ord()| B[ASCII Code]
        C["s[i] (Digit)"] -->|int()| D[Shift Amount x]
        B --> E["ASCII + x"]
        D --> E
        E -->|chr()| F["New Character"]
    end
```

## Dry Run
Input: `s = "a1c1e1"`

| Step | `i` | `s[i-1]` (Letter) | `s[i]` (Digit) | Shift $x$ | Computed Character `chr(ord(prev) + x)` | State of List / String |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Start | - | - | - | - | - | `['a', '1', 'c', '1', 'e', '1']` |
| 1 | 1 | `'a'` (97) | `'1'` | 1 | `chr(97 + 1) = 'b'` | `['a', 'b', 'c', '1', 'e', '1']` |
| 2 | 3 | `'c'` (99) | `'1'` | 1 | `chr(99 + 1) = 'd'` | `['a', 'b', 'c', 'd', 'e', '1']` |
| 3 | 5 | `'e'` (101) | `'1'` | 1 | `chr(101 + 1) = 'f'` | `['a', 'b', 'c', 'd', 'e', 'f']` |

Final Result: `"abcdef"`

## Complexity
- **Time Complexity:** $O(n)$, where $n$ is the length of the string $s$. We iterate through the string once with a step of 2.
- **Space Complexity:** $O(n)$ to store the mutable character list and the final returned string.

## Edge Cases
- **Minimum length ($n = 1$):** A single-character string like `"a"` has no odd indices, so the loop won't run, correctly returning `"a"`.
- **Shift by zero:** Digits like `'0'` result in $x = 0$, leaving the original character unchanged (`chr(ord(c) + 0) == c`).
- **Maximum character boundary:** Guaranteed by constraints never to exceed `'z'`.

## Solution
```python
class Solution:
    def replaceDigits(self, s: str) -> str:
        # Convert string to list because strings are immutable in Python
        chars = list(s)
        
        # Iterate over odd indices (1, 3, 5, ...)
        for i in range(1, len(chars), 2):
            # Shift the character at i-1 forward by the integer value of chars[i]
            chars[i] = chr(ord(chars[i-1]) + int(chars[i]))
            
        # Join the list back into a single string
        return "".join(chars)
```

## Why This Works
By leveraging Python's built-in `ord()` and `chr()` functions, we map characters directly to their underlying ASCII numbers, perform constant-time integer addition for the shift operation, and safely mutate the string in-place via a list.

---
<sub>Generated 2026-12-13 13:46 UTC by the Daily LeetCode Explainer (Gemini) • language: Python • not submitted automatically.</sub>
