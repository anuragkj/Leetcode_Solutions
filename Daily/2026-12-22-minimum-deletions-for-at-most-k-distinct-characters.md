# [3545] Minimum Deletions for At Most K Distinct Characters

**Difficulty:** Easy &nbsp;·&nbsp; **Daily Challenge:** 2026-12-22 &nbsp;·&nbsp; [Open on LeetCode](https://leetcode.com/problems/minimum-deletions-for-at-most-k-distinct-characters/)

**Topics:** Hash Table, String, Greedy, Sorting, Counting

> 🧠 Auto-generated study note. Read it, understand it, then **paste the solution yourself** on LeetCode. Nothing here is auto-submitted.

---

## Original Problem

You are given a string s consisting of lowercase English letters, and an integer k.

Your task is to delete some (possibly none) of the characters in the string so that the number of distinct characters in the resulting string is at most k.

Return the minimum number of deletions required to achieve this.

Example 1:

Input: s = "abc", k = 2

Output: 1

Explanation:

- s has three distinct characters: 'a', 'b' and 'c', each with a frequency of 1.

- Since we can have at most k = 2 distinct characters, remove all occurrences of any one character from the string.

- For example, removing all occurrences of 'c' results in at most k distinct characters. Thus, the answer is 1.

Example 2:

Input: s = "aabb", k = 2

Output: 0

Explanation:

- s has two distinct characters ('a' and 'b') with frequencies of 2 and 2, respectively.

- Since we can have at most k = 2 distinct characters, no deletions are required. Thus, the answer is 0.

Example 3:

Input: s = "yyyzz", k = 1

Output: 2

Explanation:

- s has two distinct characters ('y' and 'z') with frequencies of 3 and 2, respectively.

- Since we can have at most k = 1 distinct character, remove all occurrences of any one character from the string.

- Removing all 'z' results in at most k distinct characters. Thus, the answer is 2.

Constraints:

- 1 <= s.length <= 16

- 1 <= k <= 16

- s consists only of lowercase English letters.

**Examples / sample tests:**

```
"abc"
2
"aabb"
2
"yyyzz"
1
```

---

## Problem Summary
You are given a string `s` and an integer `k`. You want to find the minimum number of character deletions required so that the remaining string contains **at most** `k` distinct characters.

## Intuition
To minimize deletions while reducing the number of distinct characters down to `k`, we should be **greedy**. If a string has more than `k` distinct characters, we must completely eliminate some characters. To remove the fewest total characters possible, we should target the characters that appear **least frequently** in `s`. By wiping out the rarest characters first, we save ourselves from deleting a larger number of characters.

## Approach
1. **Count frequencies**: Use a frequency map (like `Counter`) to count how many times each character appears in `s`.
2. **Collect and sort**: Extract all frequency counts into a list and sort them in **ascending order** (smallest frequencies first).
3. **Check limit**: Count how many distinct characters we have. If this count is less than or equal to `k`, we need 0 deletions, so return `0`.
4. **Sum deletions**: If we have more than `k` distinct characters, we need to eliminate excess distinct characters. The number of characters to eliminate is `d = total_distinct - k`. Sum up the first `d` smallest frequencies, which represents the total characters we must delete.

## Visualization
```mermaid
graph TD
    A["s = 'yyyzz', k = 1"] --> B["Frequencies: {'y': 3, 'z': 2}"]
    B --> C["Sorted Counts: [2, 3]"]
    C --> D["Total Distinct: 2, Allowed: 1"]
    D --> E["Excess (d): 2 - 1 = 1"]
    E --> F["Delete 1st (smallest) count -> Delete 'z' (2 deletions)"]
    F --> G["Result: 2 deletions"]
```

## Dry Run
**Example 1**: `s = "abc"`, `k = 2`

| Step | State / Action | Values |
| :--- | :--- | :--- |
| 1 | Compute frequencies | `{'a': 1, 'b': 1, 'c': 1}` |
| 2 | Extract & sort counts | `counts = [1, 1, 1]` |
| 3 | Distinct count vs `k` | Distinct = 3, `k` = 2 (`3 > 2`) |
| 4 | Calculate excess $d$ | $d = 3 - 2 = 1$ |
| 5 | Sum first $d$ counts | Sum of first 1 element = `1` (`'c'`) |
| 6 | **Return** | `1` |

## Complexity
- **Time Complexity:** $O(N + U \log U)$ where $N$ is the length of the string and $U$ is the number of distinct characters ($U \le 26$). Counting takes $O(N)$ and sorting takes at most $26 \log 26$, which is $O(1)$ constant time overall.
- **Space Complexity:** $O(U)$ to store the frequencies, which uses at most $26$ entries ($O(1)$ space).

## Edge Cases
- **`d <= 0` (Distinct characters $\le k$)**: The code immediately returns `0` with no deletions.
- **String length of 1 or `k` equals length of alphabet**: Handled smoothly as sorting and slicing safely process small lists.
- **All characters unique**: Handled correctly by removing the $d$ rarest characters.

## Solution
```python
from collections import Counter

class Solution:
    def minDeletion(self, s: str, k: int) -> int:
        # Count the frequency of each character
        counts = sorted(Counter(s).values())
        
        # Determine how many distinct characters we need to completely remove
        excess = len(counts) - k
        
        # If we already have k or fewer distinct characters, 0 deletions needed
        if excess <= 0:
            return 0
            
        # Otherwise, sum up the smallest frequencies to eliminate the excess distinct characters
        return sum(counts[:excess])
```

## Why This Works
By sorting the frequencies in ascending order, taking the prefix of length `d` (where `d` is the surplus of distinct characters) guarantees we remove the absolute minimum number of characters required to satisfy the `k` distinct character constraint.

---
<sub>Generated 2026-12-22 06:57 UTC by the Daily LeetCode Explainer (Gemini) • language: Python • not submitted automatically.</sub>
