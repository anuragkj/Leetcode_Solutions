# [1791] Find Center of Star Graph

**Difficulty:** Easy &nbsp;·&nbsp; **Daily Challenge:** 2026-12-31 &nbsp;·&nbsp; [Open on LeetCode](https://leetcode.com/problems/find-center-of-star-graph/)

**Topics:** Graph Theory

> 🧠 Auto-generated study note. Read it, understand it, then **paste the solution yourself** on LeetCode. Nothing here is auto-submitted.

---

## Original Problem

There is an undirected star graph consisting of n nodes labeled from 1 to n. A star graph is a graph where there is one center node and exactly n - 1 edges that connect the center node with every other node.

You are given a 2D integer array edges where each edges[i] = [u_i, v_i] indicates that there is an edge between the nodes u_i and v_i. Return the center of the given star graph.

Example 1:

Input: edges = [[1,2],[2,3],[4,2]]
Output: 2
Explanation: As shown in the figure above, node 2 is connected to every other node, so 2 is the center.

Example 2:

Input: edges = [[1,2],[5,1],[1,3],[1,4]]
Output: 1

Constraints:

- 3 <= n <= 10^5

- edges.length == n - 1

- edges[i].length == 2

- 1 <= u_i, v_i <= n

- u_i != v_i

- The given edges represent a valid star graph.

**Examples / sample tests:**

```
[[1,2],[2,3],[4,2]]
[[1,2],[5,1],[1,3],[1,4]]
```

---

## Problem Summary
We are given the edges of a **star graph**—a network where one central node connects to all other $n-1$ nodes. Our goal is to quickly identify and return this center node.

## Intuition
By definition, a star graph has a **universal center** that touches *every single edge*. This means if you look at *any* two edges in the graph, the center node **must** appear in both of them. 

Instead of counting degrees across all nodes or checking the entire graph, we only need to look at the first two edges provided in the input. Whichever node appears in both edges is guaranteed to be the center.

## Approach
1. Take the first edge (`edges[0]`) and the second edge (`edges[1]`).
2. Compare the two nodes in the first edge against the two nodes in the second edge.
3. The node that is common to both edges is the center. Return it.

## Visualization
```mermaid
graph TD
    U1["edges[0]: u1"] --- C["⭐ CENTER (Common) ⭐"]
    U2["edges[0]: v1"] --- C
    V1["edges[1]: u2"] --- C
    V2["edges[1]: v2"] --- C
    
    style C fill:#f9f,stroke:#333,stroke-width:4px
```

## Dry Run
**Input:** `edges = [[1,2], [2,3], [4,2]]`

| Step | State / Action | Result |
| :--- | :--- | :--- |
| 1 | Look at `edges[0]`: nodes are `1` and `2`. | First edge set: `{1, 2}` |
| 2 | Look at `edges[1]`: nodes are `2` and `3`. | Second edge set: `{2, 3}` |
| 3 | Find the intersection (common element) of `{1, 2}` and `{2, 3}`. | Common node is `2`. |
| 4 | Return the result. | Output: `2` |

## Complexity
- **Time Complexity:** $\mathcal{O}(1)$. We only inspect the first two edges, taking constant time regardless of graph size $n$.
- **Space Complexity:** $\mathcal{O}(1)$. No extra memory or data structures are used.

## Edge Cases
- **Minimum Nodes ($n=3$):** Handled seamlessly since there are at least 2 edges (`edges.length == n - 1`).
- **Arbitrary Edge Ordering:** Because any two edges share the center, the order of nodes inside the pairs (`[u, v]` vs `[v, u]`) does not affect intersection logic.

## Solution
```python
class Solution:
    def findCenter(self, edges: list[list[int]]) -> int:
        # The center must be present in every edge. 
        # Checking just the first two edges is enough to find the common node.
        u1, v1 = edges[0]
        u2, v2 = edges[1]
        
        if u1 == u2 or u1 == v2:
            return u1
        return v1
```

## Why This Works
The graph is guaranteed to be a valid star graph, meaning a single center node is an endpoint for every single edge. Therefore, the center is an inevitable intersection point across any two randomly chosen edges, allowing us to find it in $\mathcal{O}(1)$ time by comparing just 4 numbers.

---
<sub>Generated 2026-12-31 07:08 UTC by the Daily LeetCode Explainer (Gemini) • language: Python • not submitted automatically.</sub>
