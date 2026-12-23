# [2262] Total Appeal of A String

**Difficulty:** Hard &nbsp;·&nbsp; **Daily Challenge:** 2026-12-23 &nbsp;·&nbsp; [Open on LeetCode](https://leetcode.com/problems/total-appeal-of-a-string/)

**Topics:** Hash Table, String, Dynamic Programming

> 🧠 Auto-generated study note. Read it, understand it, then **paste the solution yourself** on LeetCode. Nothing here is auto-submitted.

---

## Original Problem

The appeal of a string is the number of distinct characters found in the string.

- For example, the appeal of "abbca" is 3 because it has 3 distinct characters: 'a', 'b', and 'c'.

Given a string s, return the total appeal of all of its substrings.

A substring is a contiguous sequence of characters within a string.

Example 1:

Input: s = "abbca"
Output: 28
Explanation: The following are the substrings of "abbca":
- Substrings of length 1: "a", "b", "b", "c", "a" have an appeal of 1, 1, 1, 1, and 1 respectively. The sum is 5.
- Substrings of length 2: "ab", "bb", "bc", "ca" have an appeal of 2, 1, 2, and 2 respectively. The sum is 7.
- Substrings of length 3: "abb", "bbc", "bca" have an appeal of 2, 2, and 3 respectively. The sum is 7.
- Substrings of length 4: "abbc", "bbca" have an appeal of 3 and 3 respectively. The sum is 6.
- Substrings of length 5: "abbca" has an appeal of 3. The sum is 3.
The total sum is 5 + 7 + 7 + 6 + 3 = 28.

Example 2:

Input: s = "code"
Output: 20
Explanation: The following are the substrings of "code":
- Substrings of length 1: "c", "o", "d", "e" have an appeal of 1, 1, 1, and 1 respectively. The sum is 4.
- Substrings of length 2: "co", "od", "de" have an appeal of 2, 2, and 2 respectively. The sum is 6.
- Substrings of length 3: "cod", "ode" have an appeal of 3 and 3 respectively. The sum is 6.
- Substrings of length 4: "code" has an appeal of 4. The sum is 4.
The total sum is 4 + 6 + 6 + 4 = 20.

Constraints:

- 1 <= s.length <= 10^5

- s consists of lowercase English letters.

**Examples / sample tests:**

```
"abbca"
"code"
```

---

## Problem Summary
We need to find the sum of the "appeal" (number of unique characters) across **all possible substrings** of a given string `s`. Because the length of `s` can reach $10^5$, an $O(N^2)$ brute force of checking every substring will time out, so we need an $O(N)$ solution.

## Intuition
Instead of generating all substrings, let's ask: **How much does each character contribute to the total appeal at each ending position?** 
Imagine we are building substrings that end at index `i`. For a specific character (like `'a'`), any substring starting *after* the last occurrence of `'a'` (and ending at or after its last occurrence) will contain that character at least once. 
Thus, the contribution of a character to the total appeal of substrings ending at index `i` is simply `i - last_seen_index` (where `last_seen_index` is -1 if the character has not appeared yet). Summing this contribution for all 26 lowercase letters gives the total appeal of all substrings ending at index `i`.

## Approach
1. Initialize `total_appeal = 0` and `current_appeal = 0`.
2. Maintain a dictionary or array `last_seen` to store the **most recent index** where each character appeared (initialize all to `-1`).
3. Iterate through the string `s` with index `i` and character `char`:
   - The number of substrings ending at `i` that contain `char` is `i - last_seen[char]`.
   - Update the running `current_appeal` for substrings ending at `i` by adding the contributions of all characters. To do this efficiently in $O(1)$ per step, notice that adding a new character at index `i` increases the appeal of *all* substrings ending at `i` by `1`, except those starting at or before the previous occurrence of `char`.
   - Mathematically, `current_appeal += (i - last_seen[char])`.
   - Add `current_appeal` to `total_appeal`.
   - Update `last_seen[char] = i`.
4. Return `total_appeal`.

## Visualization
```mermaid
graph TD
    subgraph "String: a b b c a (index 0 to 4)"
        I0["i=0 ('a'): last[-]= -1 -> adds 1 -> current=1, total=1"]
        I1["i=1 ('b'): last[-]= -1 -> adds 2 -> current=3, total=4"]
        I2["i=2 ('b'): last['b']=1 -> adds 1 -> current=4, total=8"]
        I3["i=3 ('c'): last[-]= -1 -> adds 4 -> current=8, total=16"]
        I4["i=4 ('a'): last['a']=0 -> adds 4 -> current=12, total=28"]
    end
    I0 --> I1 --> I2 --> I3 --> I4
```

## Dry Run
Let's dry run `s = "abbca"`:

| `i` | `char` | `last_seen` before update | Substrings ending at `i` containing `char` | `current_appeal` | `total_appeal` |
|:---:|:---:|:---|:---|:---:|:---:|
| 0 | 'a' | all -1 | 'a' (1) | 1 | 1 |
| 1 | 'b' | all -1 | 'ab', 'b' (2) | 1 + 2 = 3 | 1 + 3 = 4 |
| 2 | 'b' | 'b': 1 | 'abb', 'bb', 'b' (2) | 3 + (2 - 1) = 4 | 4 + 4 = 8 |
| 3 | 'c' | all -1 | 'abbc', 'bbc', 'bc', 'c' (4) | 4 + 4 = 8 | 8 + 8 = 16 |
| 4 | 'a' | 'a': 0 | 'abbca', 'bbca', 'bca', 'ca' (4) | 8 + (4 - 0) = 12 | 16 + 12 = 28 |

Final Result: **28**.

## Complexity
- **Time Complexity:** $O(N)$, where $N$ is the length of the string. We loop through the string once, performing constant-time dictionary/array lookups and updates for the 26 alphabet letters.
- **Space Complexity:** $O(1)$ auxiliary space because the alphabet size is fixed at 26 lowercase English letters.

## Edge Cases
- **Single character string (`s = "a"`):** Works correctly, returns 1.
- **All identical characters (`s = "aaaa"`):** Handled properly by tracking the sliding last-seen index, correctly scaling down contributions of duplicate characters.
- **All unique characters (`s = "code"`):** Each character contributes its full potential without overlap.

## Solution
```python
class Solution:
    def appealSum(self, s: str) -> int:
        total_appeal = 0
        current_appeal = 0
        # Stores the last seen index of each character
        last_seen = {}
        
        for i, char in enumerate(s):
            # If char was seen before at last_seen[char], it contributes (i - last_seen[char])
            # If never seen, it contributes (i - (-1)) = i + 1
            last_idx = last_seen.get(char, -1)
            current_appeal += (i - last_idx)
            total_appeal += current_appeal
            last_seen[char] = i
            
        return total_appeal
```

## Why This Works
At each index `i`, `current_appeal` efficiently calculates the sum of distinct characters for all substrings ending at `i` by leveraging the previous step's results and subtracting the overcounted contributions from characters that already appeared earlier in the string.

---
<sub>Generated 2026-12-23 06:26 UTC by the Daily LeetCode Explainer (Gemini) • language: Python • not submitted automatically.</sub>
