# [2053] Kth Distinct String in an Array

**Difficulty:** Easy &nbsp;·&nbsp; **Daily Challenge:** 2026-12-30 &nbsp;·&nbsp; [Open on LeetCode](https://leetcode.com/problems/kth-distinct-string-in-an-array/)

**Topics:** Array, Hash Table, String, Counting

> 🧠 Auto-generated study note. Read it, understand it, then **paste the solution yourself** on LeetCode. Nothing here is auto-submitted.

---

## Original Problem

A distinct string is a string that is present only once in an array.

Given an array of strings arr, and an integer k, return the k^th distinct string present in arr. If there are fewer than k distinct strings, return an empty string "".

Note that the strings are considered in the order in which they appear in the array.

Example 1:

Input: arr = ["d","b","c","b","c","a"], k = 2
Output: "a"
Explanation:
The only distinct strings in arr are "d" and "a".
"d" appears 1^st, so it is the 1^st distinct string.
"a" appears 2^nd, so it is the 2^nd distinct string.
Since k == 2, "a" is returned.

Example 2:

Input: arr = ["aaa","aa","a"], k = 1
Output: "aaa"
Explanation:
All strings in arr are distinct, so the 1^st string "aaa" is returned.

Example 3:

Input: arr = ["a","b","a"], k = 3
Output: ""
Explanation:
The only distinct string is "b". Since there are fewer than 3 distinct strings, we return an empty string "".

Constraints:

- 1 <= k <= arr.length <= 1000

- 1 <= arr[i].length <= 5

- arr[i] consists of lowercase English letters.

**Examples / sample tests:**

```
["d","b","c","b","c","a"]
2
["aaa","aa","a"]
1
["a","b","a"]
3
```

---

## Problem Summary
We need to find the $k^{\text{th}}$ string in an array that appears **only once** (is "distinct"). If fewer than $k$ distinct strings exist, we return an empty string `""`.

## Intuition
To find distinct strings, we must first know how many times *every* string appears in the array. Since the problem cares about the original **order of appearance**, we can count frequencies using a hash map (or dictionary in Python). Afterward, we iterate through the array a second time, check each string's count, and count down $k$ whenever we encounter a distinct string (count equal to 1). The first time $k$ hits 0, that's our answer.

## Approach
1. Initialize a hash map (`collections.Counter` in Python) to count the frequencies of all strings in `arr`.
2. Iterate through `arr` in its original order.
3. For each string, check if its frequency in the map is `1` (meaning it's distinct).
4. If it is distinct, decrement $k$ by `1`.
5. When $k$ reaches `0`, immediately return the current string.
6. If the loop finishes and $k > 0$, return `""`.

## Visualization
```mermaid
graph TD
    A["arr = ['d', 'b', 'c', 'b', 'c', 'a'], k = 2"] --> B["Count Frequencies:\n'd':1, 'b':2, 'c':2, 'a':1"]
    B --> C["Scan arr for count == 1"]
    C --> D["'d' (count=1) -> k becomes 1"]
    D --> E["'b', 'c', 'b', 'c' (skipped, count > 1)"]
    E --> F["'a' (count=1) -> k becomes 0!"]
    F --> G["Return 'a'"]
```

## Dry Run
Walk-through for `arr = ["d","b","c","b","c","a"]`, `k = 2`.
Initial counts: `{'d': 1, 'b': 2, 'c': 2, 'a': 1}`. $k = 2$.

| Index | Current String | Frequency in Map | Is Distinct? ($cnt == 1$) | Action on $k$ | New $k$ |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 0 | `"d"` | 1 | Yes | $k = k - 1$ | 1 |
| 1 | `"b"` | 2 | No | None | 1 |
| 2 | `"c"` | 2 | No | None | 1 |
| 3 | `"b"` | 2 | No | None | 1 |
| 4 | `"c"` | 2 | No | None | 1 |
| 5 | `"a"` | 1 | Yes | $k = k - 1$ | **0 (Return `"a"`)** |

Final Result: `"a"`

## Complexity
- **Time Complexity:** $O(N)$, where $N$ is the length of `arr`. We loop through the array twice: once to populate the frequency map and once to find the $k^{\text{th}}$ distinct string. Hash map lookups take $O(1)$ average time.
- **Space Complexity:** $O(N)$ to store the frequencies of the strings in the hash map.

## Edge Cases
- **$k$ is larger than total distinct strings:** The loop finishes without $k$ reaching zero, correctly returning `""`.
- **All strings are duplicates:** Counts will all be $\ge 2$, no distinct strings found, returns `""`.
- **$k = 1$ with only one distinct string:** Returns that exact string immediately on the first match.
- **Minimum constraints ($arr.length = 1$):** Handled seamlessly by checking the single element against $k=1$.

## Solution
```python
from collections import Counter

class Solution:
    def kthDistinct(self, arr: list[str], k: int) -> str:
        # Step 1: Count occurrences of each string
        counts = Counter(arr)
        
        # Step 2: Iterate through the array in original order
        for s in arr:
            if counts[s] == 1:
                k -= 1
                # Step 3: Return when we reach the k-th distinct string
                if k == 0:
                    return s
                    
        # Step 4: Return "" if fewer than k distinct strings exist
        return ""
```

## Why This Works
Using a hash map allows us to pre-calculate frequencies in linear time, guaranteeing that our second pass accurately identifies uniqueness in $O(1)$ time per element while strictly preserving the required chronological order of the input array.

---
<sub>Generated 2026-12-30 07:04 UTC by the Daily LeetCode Explainer (Gemini) • language: Python • not submitted automatically.</sub>
