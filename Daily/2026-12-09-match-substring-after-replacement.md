# [2301] Match Substring After Replacement

**Difficulty:** Hard &nbsp;·&nbsp; **Daily Challenge:** 2026-12-09 &nbsp;·&nbsp; [Open on LeetCode](https://leetcode.com/problems/match-substring-after-replacement/)

**Topics:** Array, Hash Table, String, String Matching

> 🧠 Auto-generated study note. Read it, understand it, then **paste the solution yourself** on LeetCode. Nothing here is auto-submitted.

---

## Original Problem

You are given two strings s and sub. You are also given a 2D character array mappings where mappings[i] = [old_i, new_i] indicates that you may perform the following operation any number of times:

- Replace a character old_i of sub with new_i.

Each character in sub cannot be replaced more than once.

Return true if it is possible to make sub a substring of s by replacing zero or more characters according to mappings. Otherwise, return false.

A substring is a contiguous non-empty sequence of characters within a string.

Example 1:

Input: s = "fool3e7bar", sub = "leet", mappings = [["e","3"],["t","7"],["t","8"]]
Output: true
Explanation: Replace the first 'e' in sub with '3' and 't' in sub with '7'.
Now sub = "l3e7" is a substring of s, so we return true.

Example 2:

Input: s = "fooleetbar", sub = "f00l", mappings = [["o","0"]]
Output: false
Explanation: The string "f00l" is not a substring of s and no replacements can be made.
Note that we cannot replace '0' with 'o'.

Example 3:

Input: s = "Fool33tbaR", sub = "leetd", mappings = [["e","3"],["t","7"],["t","8"],["d","b"],["p","b"]]
Output: true
Explanation: Replace the first and second 'e' in sub with '3' and 'd' in sub with 'b'.
Now sub = "l33tb" is a substring of s, so we return true.

Constraints:

- 1 <= sub.length <= s.length <= 5000

- 0 <= mappings.length <= 1000

- mappings[i].length == 2

- old_i != new_i

- s and sub consist of uppercase and lowercase English letters and digits.

- old_i and new_i are either uppercase or lowercase English letters or digits.

**Examples / sample tests:**

```
"fool3e7bar"
"leet"
[["e","3"],["t","7"],["t","8"]]
"fooleetbar"
"f00l"
[["o","0"]]
"Fool33tbaR"
"leetd"
[["e","3"],["t","7"],["t","8"],["d","b"],["p","b"]]
```

---

## Problem Summary
We want to determine if a string `sub` can become a contiguous substring of another string `s` by replacing some of its characters using a given list of allowed `mappings` (where each mapping lets us replace `old_i` with `new_i` at most once per character).

## Intuition
The constraints are friendly: `sub.length <= s.length <= 5000`. This means we can afford to check every possible starting position in `s` where a substring of length `sub.length` could match. 

Instead of searching `s` from `sub`, think about it in reverse: for every window of length `sub.length` inside `s`, can we map each character of `sub` to match the corresponding character in that window? To make this fast, we can pre-store all valid replacement pairs in a fast lookup structure (like a 2D boolean array or a hash set of pairs) so we can check if `sub[k]` can transform into `s[i + k]` in $O(1)$ time.

## Approach
1. **Build a Lookup Structure**: Initialize a 2D boolean grid `can_replace` of size $128 \times 128$ (to cover all ASCII characters). Every character can always replace itself, so set `can_replace[ord(c)][ord(c)] = True` for all possible characters.
2. **Populate Mappings**: For each `[old_char, new_char]` in `mappings`, set `can_replace[ord(old_char)][ord(new_char)] = True`.
3. **Slide a Window**: Let `n = len(s)` and `m = len(sub)`. Iterate through all valid start indices `i` in `s` from `0` to `n - m`.
4. **Check Match**: For a fixed start index `i`, check if every character `sub[k]` can be replaced by `s[i + k]` using our `can_replace` table. If all `m` characters match, return `True`.
5. **Fall Through**: If no window matches after checking all starting positions, return `False`.

## Visualization
```mermaid
graph TD
    sub["sub = l e e t (len 4)"] -->|Slide window| s1["s = f o o l3e7bar"]
    sub -->|Check i=3| s2["s[3..6] = l 3 e 7"]
    s2 -->|'l' == 'l'| ok1[Valid]
    s2 -->|'e' -> '3' via mapping| ok2[Valid]
    s2 -->|'e' == 'e'| ok3[Valid]
    s2 -->|'t' -> '7' via mapping| ok4[Valid]
    ok1 & ok2 & ok3 & ok4 --> Result[Return True]
```

## Dry Run
**Example 1:** `s = "fool3e7bar"`, `sub = "leet"`, `mappings = [["e","3"],["t","7"]]`
- `sub` length $m = 4$, `s` length $n = 10$. We check start indices `i` from $0$ to $6$.
- `i = 3`: window in `s` is `"l3e7"`.
  - $k=0$: `sub[0] = 'l'`, `s[3] = 'l'` (Self-match $\rightarrow$ `True`)
  - $k=1$: `sub[1] = 'e'`, `s[4] = '3'` (Mapped $\rightarrow$ `True`)
  - $k=2$: `sub[2] = 'e'`, `s[5] = 'e'` (Self-match $\rightarrow$ `True`)
  - $k=3$: `sub[3] = 't'`, `s[6] = '7'` (Mapped $\rightarrow$ `True`)
- All characters match for `i = 3`. Return `True`.

## Complexity
- **Time Complexity:** $O(n \cdot m + K)$, where $n$ is `len(s)`, $m$ is `len(sub)`, and $K$ is `len(mappings)`. We check at most $n - m + 1$ windows of size $m$, doing $O(m)$ work per window, plus $O(K)$ to set up the mapping table. With $5000 \times 5000 = 2.5 \times 10^7$ worst-case operations, this runs comfortably within the time limit.
- **Space Complexity:** $O(1)$ auxiliary space, because the lookup table is a fixed $128 \times 128$ boolean matrix regardless of input sizes.

## Edge Cases
- **`sub.length == s.length`**: Handled correctly; the loop runs for exactly `i = 0`.
- **No Mappings Provided (`mappings` is empty)**: Handled correctly; only exact character matches (`sub[k] == s[i + k]`) will succeed because self-mappings are pre-filled.
- **Multiple mappings for the same character**: Handled naturally since we populate our lookup matrix for all given pairs.

## Solution
```python
class Solution:
    def matchReplacement(self, s: str, sub: str, mappings: list[list[str]]) -> bool:
        # Pre-populate a 128x128 boolean matrix for O(1) replacement checks
        # ASCII range covers lowercase, uppercase, and digits.
        can_replace = [[False] * 128 for _ in range(128)]
        
        # Every character can always replace itself
        for i in range(128):
            can_replace[i][i] = True
            
        # Add allowed mappings
        for old_c, new_c in mappings:
            can_replace[ord(old_c)][ord(new_c)] = True
            
        n, m = len(s), len(sub)
        
        # Slide a window of length m across s
        for i in range(n - m + 1):
            matched = True
            for k in range(m):
                if not can_replace[ord(sub[k])][ord(s[i + k])]:
                    matched = False
                    break
            if matched:
                return True
                
        return False
```

## Why This Works
The solution works because it exhaustively checks every possible alignment of `sub` inside `s` using a pre-computed O(1) lookup table that encodes both reflexivity (characters matching themselves) and all allowed custom replacements from the problem statement, guaranteeing correctness for every valid substring position.

---
<sub>Generated 2026-12-09 11:54 UTC by the Daily LeetCode Explainer (Gemini) • language: Python • not submitted automatically.</sub>
