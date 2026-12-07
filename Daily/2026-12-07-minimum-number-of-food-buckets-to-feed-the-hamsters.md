# [2086] Minimum Number of Food Buckets to Feed the Hamsters

**Difficulty:** Medium &nbsp;·&nbsp; **Daily Challenge:** 2026-12-07 &nbsp;·&nbsp; [Open on LeetCode](https://leetcode.com/problems/minimum-number-of-food-buckets-to-feed-the-hamsters/)

**Topics:** String, Dynamic Programming, Greedy

> 🧠 Auto-generated study note. Read it, understand it, then **paste the solution yourself** on LeetCode. Nothing here is auto-submitted.

---

## Original Problem

You are given a 0-indexed string hamsters where hamsters[i] is either:

- 'H' indicating that there is a hamster at index i, or

- '.' indicating that index i is empty.

You will add some number of food buckets at the empty indices in order to feed the hamsters. A hamster can be fed if there is at least one food bucket to its left or to its right. More formally, a hamster at index i can be fed if you place a food bucket at index i - 1 and/or at index i + 1.

Return the minimum number of food buckets you should place at empty indices to feed all the hamsters or -1 if it is impossible to feed all of them.

Example 1:

Input: hamsters = "H..H"
Output: 2
Explanation: We place two food buckets at indices 1 and 2.
It can be shown that if we place only one food bucket, one of the hamsters will not be fed.

Example 2:

Input: hamsters = ".H.H."
Output: 1
Explanation: We place one food bucket at index 2.

Example 3:

Input: hamsters = ".HHH."
Output: -1
Explanation: If we place a food bucket at every empty index as shown, the hamster at index 2 will not be able to eat.

Constraints:

- 1 <= hamsters.length <= 10^5

- hamsters[i] is either'H' or '.'.

**Examples / sample tests:**

```
"H..H"
".H.H."
".HHH."
```

---

## Problem Summary
We need to find the minimum number of food buckets we can place in empty spaces (`.`) to ensure every hamster (`H`) has at least one bucket adjacent to it (left or right). If it's impossible to feed all hamsters, return `-1`.

## Intuition
To minimize the number of buckets, we should make each bucket **feed as many hamsters as possible**. 

When scanning through the string from left to right, if we encounter an unfed hamster at index `i`, we must place a bucket nearby. We have two choices for the empty spaces: `i - 1` or `i + 1`. 
- Placing a bucket at `i - 1` only helps the current hamster (and maybe one to its left, which we've already passed).
- Placing a bucket at `i + 1` helps the current hamster **and** can potentially help the *next* hamster at `i + 2`. 

Therefore, a **Greedy strategy** always wins: whenever we see an `H` that needs food, try to place the bucket at `i + 1` first. If `i + 1` is not available, try `i - 1`. If neither is available, it's impossible.

## Approach
1. Convert the string into a list of characters so we can modify it (mark where buckets are placed).
2. Initialize a counter `buckets = 0`.
3. Loop through each character in the string:
   - If we find an `'H'`:
     - Check if it is already fed by checking its left (`i - 1`) or right (`i + 1`) for an existing bucket (`'B'`).
     - If not fed, greedily try to place a bucket at `i + 1` (the right empty space). If valid, mark it as `'B'` and increment `buckets`.
     - If `i + 1` is out of bounds or not empty, try placing a bucket at `i - 1` (the left empty space). If valid, mark it as `'B'` and increment `buckets`.
     - If neither side is available, return `-1` (impossible to feed).
4. Return `buckets` after the loop completes.

## Visualization
```mermaid
graph TD
    subgraph "Scanning 'H..H'"
        H1["H (i=0)"] -->|"Try i+1"| B1["Bucket at i=1"]
        B1 -->|"Feeds"| H1
        H2["H (i=3)"] -->|"Try i-1"| B2["Bucket at i=2"]
        B2 -->|"Feeds"| H2
    end
```

## Dry Run
Let's trace `hamsters = "H..H"`, converted to a mutable list `['H', '.', '.', 'H']`.

| Step | Index `i` | Current Char | Action / Decision | Array State | Buckets Count |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 0 | `'H'` | Not fed. Try `i+1` (index 1): empty. Place bucket there. | `['H', 'B', '.', 'H']` | 1 |
| 2 | 1 | `'B'` | Skip (it's a bucket). | `['H', 'B', '.', 'H']` | 1 |
| 3 | 2 | `'.'` | Skip (empty space). | `['H', 'B', '.', 'H']` | 1 |
| 4 | 3 | `'H'` | Not fed (left is `.` not `B`, right is out of bounds). Try `i-1` (index 2): empty. Place bucket there. | `['H', 'B', 'B', 'H']` | 2 |

**Final Result**: `2` buckets.

## Complexity
- **Time Complexity:** $\mathcal{O}(N)$, where $N$ is the length of the `hamsters` string. We iterate through the string a constant number of times.
- **Space Complexity:** $\mathcal{O}(N)$ to store the mutable character list in Python (strings are immutable).

## Edge Cases
- **No hamsters (`"."`):** Loop finds no `'H'`, returns `0` buckets.
- **Hamster trapped with no empty spaces (`"HHH"`):** Neither side is `.` for the middle hamster, returns `-1`.
- **Single hamster (`"H"`):** No adjacent empty space, returns `-1`.
- **Single valid hamster (`".H."`):** Places bucket at `i+1` or `i-1`, returns `1`.

## Solution
```python
class Solution:
    def minimumBuckets(self, hamsters: str) -> int:
        h = list(hamsters)
        n = len(h)
        buckets = 0
        
        for i in range(n):
            if h[i] == 'H':
                # Check if already fed by a bucket on the left
                if i > 0 and h[i - 1] == 'B':
                    continue
                # Check if already fed by a bucket on the right
                if i < n - 1 and h[i + 1] == 'B':
                    continue
                
                # Greedily try to place bucket on the right first
                if i < n - 1 and h[i + 1] == '.':
                    h[i + 1] = 'B'
                    buckets += 1
                # Otherwise, try placing bucket on the left
                elif i > 0 and h[i - 1] == '.':
                    h[i - 1] = 'B'
                    buckets += 1
                else:
                    # If neither side is available, it's impossible
                    return -1
                    
        return buckets
```

## Why This Works
Placing a bucket to the right (`i + 1`) of a hamster maximizes its utility because it simultaneously satisfies the current hamster and acts as a left-neighbor bucket for the subsequent hamster at `i + 2`, strictly minimizing the total number of buckets required.

---
<sub>Generated 2026-12-07 08:49 UTC by the Daily LeetCode Explainer (Gemini) • language: Python • not submitted automatically.</sub>
