# [3842] Toggle Light Bulbs

**Difficulty:** Easy &nbsp;·&nbsp; **Daily Challenge:** 2026-12-26 &nbsp;·&nbsp; [Open on LeetCode](https://leetcode.com/problems/toggle-light-bulbs/)

**Topics:** Array, Hash Table, Sorting, Simulation

> 🧠 Auto-generated study note. Read it, understand it, then **paste the solution yourself** on LeetCode. Nothing here is auto-submitted.

---

## Original Problem

You are given an array bulbs of integers between 1 and 100.

There are 100 light bulbs numbered from 1 to 100. All of them are switched off initially.

For each element bulbs[i] in the array bulbs:

- If the bulbs[i]^th light bulb is currently off, switch it on.

- Otherwise, switch it off.

Return the list of integers denoting the light bulbs that are on in the end, sorted in ascending order. If no bulb is on, return an empty list.

Example 1:

Input: bulbs = [10,30,20,10]

Output: [20,30]

Explanation:

- The bulbs[0] = 10^th light bulb is currently off. We switch it on.

- The bulbs[1] = 30^th light bulb is currently off. We switch it on.

- The bulbs[2] = 20^th light bulb is currently off. We switch it on.

- The bulbs[3] = 10^th light bulb is currently on. We switch it off.

- In the end, the 20^th and the 30^th light bulbs are on.

Example 2:

Input: bulbs = [100,100]

Output: []

Explanation:

- The bulbs[0] = 100^th light bulb is currently off. We switch it on.

- The bulbs[1] = 100^th light bulb is currently on. We switch it off.

- In the end, no light bulb is on.

Constraints:

- 1 <= bulbs.length <= 100

- 1 <= bulbs[i] <= 100

**Examples / sample tests:**

```
[10,30,20,10]
[100,100]
```

---

## Problem Summary
We simulate toggling light bulbs based on a sequence of given indices. Each time an index appears, its corresponding light bulb flips its state (from off to on, or on to off). We return a sorted list of all bulbs that remain on at the end.

## Intuition
Think of each bulb's state as keeping track of how many times it has been toggled. 
- If a bulb is toggled an **odd** number of times, it ends up **on**.
- If it is toggled an **even** number of times (including zero), it ends up **off**.

Instead of simulating physical bulbs one by one, we can use a **Hash Set** or a **Hash Map** (or a frequency counter) to track which bulbs are currently on. As we iterate through the array:
- If the bulb is already in our "on" set, turning it off means we **remove** it.
- If the bulb is not in our "on" set, turning it on means we **add** it.

Finally, we convert our set of active bulbs into a list and **sort** it in ascending order.

## Approach
1. Initialize an empty set `on_bulbs` to keep track of the bulbs that are currently switched on.
2. Iterate through each `b` in the `bulbs` array:
   - If `b` is already in `on_bulbs`, remove it (toggling off).
   - Otherwise, add `b` to `on_bulbs` (toggling on).
3. After the loop finishes, convert `on_bulbs` to a list.
4. Sort the list in ascending order and return it.

## Visualization
```mermaid
graph TD
    subgraph Iteration: bulbs = [10, 30, 20, 10]
        A["Start: {}"] -->|b = 10| B["{10}"]
        B -->|b = 30| C["{10, 30}"]
        C -->|b = 20| D["{10, 20, 30}"]
        D -->|b = 10| E["{20, 30}"]
    end
    E --> F["Sort & Return: [20, 30]"]
```

## Dry Run
Let's walk through Example 1: `bulbs = [10, 30, 20, 10]`

| Step | Current Bulb (`b`) | Action | `on_bulbs` Set After Operation |
| :--- | :--- | :--- | :--- |
| 0 | — | Initial state | `set()` |
| 1 | `10` | 10 is not in set $\rightarrow$ Add | `{10}` |
| 2 | `30` | 30 is not in set $\rightarrow$ Add | `{10, 30}` |
| 3 | `20` | 20 is not in set $\rightarrow$ Add | `{10, 20, 30}` |
| 4 | `10` | 10 is in set $\rightarrow$ Remove | `{20, 30}` |

Final Result: Convert `{20, 30}` to a list and sort it $\rightarrow$ `[20, 30]`.

## Complexity
- **Time Complexity:** $O(N \log N)$ where $N$ is the number of elements in `bulbs`. Processing each element takes $O(1)$ average time in a hash set, and sorting the resulting unique bulbs takes at most $O(K \log K)$ where $K \le 100$ is the number of unique active bulbs.
- **Space Complexity:** $O(U)$ where $U$ is the number of unique bulbs (at most 100), used by the hash set and output list.

## Edge Cases
- **All bulbs toggled twice (e.g., `[100, 100]`):** Each addition is immediately followed by a removal, leaving the set empty and returning `[]`.
- **Single element array (e.g., `[5]`):** Adds the bulb once and correctly returns `[5]`.
- **No duplicates (e.g., `[1, 2, 3]`):** All listed bulbs remain on and are returned in sorted order.

## Solution
```python
class Solution:
    def toggleLightBulbs(self, bulbs: list[int]) -> list[int]:
        on_bulbs = set()
        
        for b in bulbs:
            if b in on_bulbs:
                on_bulbs.remove(b)
            else:
                on_bulbs.add(b)
                
        # Return sorted list of bulbs that remain on
        return sorted(list(on_bulbs))
```

## Why This Works
Using a hash set simulates state toggling in $O(1)$ time per operation because checking and modifying membership takes constant time on average. Since each bulb's final state depends strictly on the parity of its occurrence count, adding upon absence and removing upon presence correctly captures whether a bulb ends up in the "on" state.

---
<sub>Generated 2026-12-26 06:31 UTC by the Daily LeetCode Explainer (Gemini) • language: Python • not submitted automatically.</sub>
