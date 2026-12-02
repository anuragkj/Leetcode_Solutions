# [1202] Smallest String With Swaps

**Difficulty:** Medium &nbsp;·&nbsp; **Daily Challenge:** 2026-12-02 &nbsp;·&nbsp; [Open on LeetCode](https://leetcode.com/problems/smallest-string-with-swaps/)

**Topics:** Array, Hash Table, String, Depth-First Search, Breadth-First Search, Union-Find, Sorting

> 🧠 Auto-generated study note. Read it, understand it, then **paste the solution yourself** on LeetCode. Nothing here is auto-submitted.

---

## Original Problem

You are given a string s, and an array of pairs of indices in the string pairs where pairs[i] = [a, b] indicates 2 indices(0-indexed) of the string.

You can swap the characters at any pair of indices in the given pairs any number of times.

Return the lexicographically smallest string that s can be changed to after using the swaps.

Example 1:

Input: s = "dcab", pairs = [[0,3],[1,2]]
Output: "bacd"
Explaination:
Swap s[0] and s[3], s = "bcad"
Swap s[1] and s[2], s = "bacd"

Example 2:

Input: s = "dcab", pairs = [[0,3],[1,2],[0,2]]
Output: "abcd"
Explaination:
Swap s[0] and s[3], s = "bcad"
Swap s[0] and s[2], s = "acbd"
Swap s[1] and s[2], s = "abcd"

Example 3:

Input: s = "cba", pairs = [[0,1],[1,2]]
Output: "abc"
Explaination:
Swap s[0] and s[1], s = "bca"
Swap s[1] and s[2], s = "bac"
Swap s[0] and s[1], s = "abc"

Constraints:

- 1 <= s.length <= 10^5

- 0 <= pairs.length <= 10^5

- 0 <= pairs[i][0], pairs[i][1] < s.length

- s only contains lower case English letters.

**Examples / sample tests:**

```
"dcab"
[[0,3],[1,2]]
"dcab"
[[0,3],[1,2],[0,2]]
"cba"
[[0,1],[1,2]]
```

---

## Problem Summary
You are given a string and a list of index pairs that can be swapped freely. Your goal is to rearrange characters within allowed swap paths to form the **lexicographically smallest** possible resulting string.

## Intuition
If index $A$ can swap with $B$, and $B$ with $C$, then characters at $A$, $B$, and $C$ can all freely move among these three positions. 

This forms a **graph problem** where each index is a node and each pair is an undirected edge. 
- If multiple indices belong to the same **connected component**, any character in that component can travel to any other position in that same component.
- To make the string lexicographically smallest, we can collect all characters belonging to a connected component, **sort them alphabetically**, and place them back into the sorted indices of that component.

## Approach
1. **Model as a Graph**: Treat string indices $0$ to $N-1$ as nodes. Build an adjacency list or use **Union-Find (Disjoint Set Union)** to find connected components of indices based on the given `pairs`.
2. **Group Indices and Characters**:
   - Using Union-Find, group all indices by their root/component representative.
   - For each component, extract the actual characters from the string $s$ at those indices.
3. **Sort and Place**:
   - Sort each group of indices in ascending order.
   - Sort the corresponding characters in descending/ascending order (so we can pop them from smallest to largest).
   - Place the sorted characters back into their respective sorted index positions in a new character array.
4. **Reconstruct**: Join the character array into the final string and return it.

## Visualization
```mermaid
graph TD
    subgraph Component 1
        0["Index 0 ('d')"] <--> 3["Index 3 ('b')"]
    end
    subgraph Component 2
        1["Index 1 ('c')"] <--> 2["Index 2 ('a')"]
    end
    
    style 0 fill:#f9f,stroke:#333,stroke-width:2px
    style 3 fill:#f9f,stroke:#333,stroke-width:2px
    style 1 fill:#bbf,stroke:#333,stroke-width:2px
    style 2 fill:#bbf,stroke:#333,stroke-width:2px
```
*Indices grouped by connectivity. Component 1 characters `{'d', 'b'}` sort to `['b', 'd']`. Component 2 characters `{'c', 'a'}` sort to `['a', 'c']`.*

## Dry Run
Walk-through for `s = "dcab"`, `pairs = [[0,3],[1,2]]`:
1. **Find Components (Union-Find)**:
   - Edge `[0, 3]` connects index 0 and 3.
   - Edge `[1, 2]` connects index 1 and 2.
   - Components: `{0, 3}` and `{1, 2}`.
2. **Extract & Sort**:
   - Component `{0, 3}`: indices `[0, 3]` have characters `['d', 'b']`. Sorted chars: `['b', 'd']`.
   - Component `{1, 2}`: indices `[1, 2]` have characters `['c', 'a']`. Sorted chars: `['a', 'c']`.
3. **Rebuild Result Array**:
   - Put `'b'` at index 0, `'d'` at index 3.
   - Put `'a'` at index 1, `'c'` at index 2.
   - Resulting array: `['b', 'a', 'c', 'd']`.
4. **Final Output**: `"bacd"`

| Step | Component Root | Component Indices | Characters at Indices | Sorted Characters | Placed into Result |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 0 | `[0, 3]` | `['d', 'b']` | `['b', 'd']` | `res[0]='b', res[3]='d'` |
| 2 | 1 | `[1, 2]` | `['c', 'a']` | `['a', 'c']` | `res[1]='a', res[2]='c'` |

*Final Result*: `"bacd"`

## Complexity
- **Time Complexity**: $\mathcal{O}(V \alpha(V) + E + N \log N)$, where $V = N$ is the string length and $E$ is the number of pairs. Union-Find operations take nearly linear time $\mathcal{O}(V \alpha(V))$. Grouping and sorting indices/characters takes $\mathcal{O}(N \log N)$ total because every index and character is sorted once within its component.
- **Space Complexity**: $\mathcal{O}(N)$ to store the Union-Find parent array, component mappings, and the output character list.

## Edge Cases
- **No pairs (`pairs = []`)**: Union-Find creates $N$ singleton components; the string remains unchanged.
- **All indices connected**: One giant component; the entire string is sorted alphabetically.
- **Duplicate pairs / self-loops (`[i, i]`)**: Handled gracefully by standard Union-Find without breaking components.

## Solution
```python
class Solution:
    def smallestStringWithSwaps(self, s: str, pairs: list[list[int]]) -> str:
        n = len(s)
        parent = list(range(n))

        def find(i):
            if parent[i] == i:
                return i
            parent[i] = find(parent[i])
            return parent[i]

        def union(i, j):
            root_i = find(i)
            root_j = find(j)
            if root_i != root_j:
                parent[root_i] = root_j

        # Step 1: Unite connected indices
        for u, v in pairs:
            union(u, v)

        # Step 2: Group indices by their component root
        from collections import defaultdict
        component = defaultdict(list)
        for i in range(n):
            component[find(i)].append(i)

        # Step 3: Sort characters within each component and place back
        res = list(s)
        for indices in component.values():
            # Extract characters for these indices
            chars = [s[i] for i in indices]
            # Sort both indices and characters
            indices.sort()
            chars.sort()
            # Place sorted characters back into their sorted positions
            for idx, ch in zip(indices, chars):
                res[idx] = ch

        return "".join(res)
```

## Why This Works
Any sequence of valid swaps within a connected component allows us to generate **any permutation** of the characters residing in that component. By independently sorting the characters of each component and placing them into the smallest available index slots, we achieve the globally lexicographically smallest string without violating the constraint that only connected characters can swap.

---
<sub>Generated 2026-12-02 21:56 UTC by the Daily LeetCode Explainer (Gemini) • language: Python • not submitted automatically.</sub>
