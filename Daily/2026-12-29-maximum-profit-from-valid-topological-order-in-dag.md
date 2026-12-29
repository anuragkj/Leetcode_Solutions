# [3530] Maximum Profit from Valid Topological Order in DAG

**Difficulty:** Hard &nbsp;·&nbsp; **Daily Challenge:** 2026-12-29 &nbsp;·&nbsp; [Open on LeetCode](https://leetcode.com/problems/maximum-profit-from-valid-topological-order-in-dag/)

**Topics:** Array, Dynamic Programming, Bit Manipulation, Graph Theory, Topological Sort, Bitmask

> 🧠 Auto-generated study note. Read it, understand it, then **paste the solution yourself** on LeetCode. Nothing here is auto-submitted.

---

## Original Problem

You are given a Directed Acyclic Graph (DAG) with n nodes labeled from 0 to n - 1, represented by a 2D array edges, where edges[i] = [u_i, v_i] indicates a directed edge from node u_i to v_i. Each node has an associated score given in an array score, where score[i] represents the score of node i.

You must process the nodes in a valid topological order. Each node is assigned a 1-based position in the processing order.

The profit is calculated by summing up the product of each node's score and its position in the ordering.

Return the maximum possible profit achievable with an optimal topological order.

A topological order of a DAG is a linear ordering of its nodes such that for every directed edge u → v, node u comes before v in the ordering.

Example 1:

Input: n = 2, edges = [[0,1]], score = [2,3]

Output: 8

Explanation:

Node 1 depends on node 0, so a valid order is [0, 1].

			Node
			Processing Order
			Score
			Multiplier
			Profit Calculation

			0
			1st
			2
			1
			2 × 1 = 2

			1
			2nd
			3
			2
			3 × 2 = 6

The maximum total profit achievable over all valid topological orders is 2 + 6 = 8.

Example 2:

Input: n = 3, edges = [[0,1],[0,2]], score = [1,6,3]

Output: 25

Explanation:

Nodes 1 and 2 depend on node 0, so the most optimal valid order is [0, 2, 1].

			Node
			Processing Order
			Score
			Multiplier
			Profit Calculation

			0
			1st
			1
			1
			1 × 1 = 1

			2
			2nd
			3
			2
			3 × 2 = 6

			1
			3rd
			6
			3
			6 × 3 = 18

The maximum total profit achievable over all valid topological orders is 1 + 6 + 18 = 25.

Constraints:

- 1 <= n == score.length <= 22

- 1 <= score[i] <= 10^5

- 0 <= edges.length <= n * (n - 1) / 2

- edges[i] == [u_i, v_i] denotes a directed edge from u_i to v_i.

- 0 <= u_i, v_i < n

- u_i != v_i

- The input graph is guaranteed to be a DAG.

- There are no duplicate edges.

**Examples / sample tests:**

```
2
[[0,1]]
[2,3]
3
[[0,1],[0,2]]
[1,6,3]
```

---

## Problem Summary
Given a DAG with $n$ nodes ($n \le 22$) and an array of node scores, we must find a valid topological ordering that maximizes the total profit. The profit is the sum of `score[node] * position`, where `position` is its 1-based index in the order.

## Intuition
Since $n \le 22$, this screams **Bitmask Dynamic Programming**. A topological sort processes nodes one by one. At any point, a set of already-processed nodes can be represented compactly as a **bitmask** of size $2^n$. 
To process the next node in our topological order, it must be a **ready node**—meaning all of its prerequisites (incoming edges) must already be included in our bitmask. If we build the topological order *backwards* (from position $n$ down to $1$, or equivalently from $1$ up to $n$ by choosing which available node to place next), we can compute the maximum profit. Choosing a node to place at position `popcount(mask) + 1` adds `score[node] * (popcount(mask) + 1)` to our profit, provided all its incoming neighbors are already set in `mask`.

## Approach
1. **Precompute Graph & In-degrees**: Represent the graph using adjacency lists. Precompute bitmasks of prerequisites for each node.
2. **Bitmask DP State**: Define `dp(mask)` as the maximum profit achievable given that the set of nodes represented by `mask` have already been placed in the topological order.
3. **Transition**: From the current `mask`, the number of nodes already placed is $k = \text{popcount(mask)}$. The next node to place will be at position $k + 1$. We can iterate through all nodes $v$ *not* in `mask` that have all their prerequisites satisfied by `mask`.
4. **Memoization**: Cache results of `dp(mask)` to avoid overlapping subproblems. The total number of states is $2^n$, and from each state we transition to at most $n$ next states.

## Visualization
```mermaid
graph TD
    subgraph "Bitmask DP State Progression"
        M0["mask = 00 (Empty) <br/> Position 1 available"] -->|Choose Node 0| M1["mask = 01 (Node 0 placed) <br/> Position 2 available"]
        M1 -->|Choose Node 2| M2["mask = 05 (Nodes 0,2 placed) <br/> Position 3 available"]
        M2 -->|Choose Node 1| M3["mask = 07 (All Nodes placed) <br/> Done"]
    end
```

## Dry Run
Let's trace Example 1: `n = 2, edges = [[0,1]], score = [2,3]`.
- **Initial State**: `mask = 0` (no nodes placed). `popcount(mask) = 0`.
- **Available Nodes**: Node 0 has no prerequisites, so it can be placed. Node 1 depends on 0, so it cannot be placed yet.
- **Transition 1**: Choose Node 0 for position $0 + 1 = 1$. Profit added = `score[0] * 1 = 2 * 1 = 2`. New `mask = 1` (`01` in binary).
- **Next State**: `mask = 1`. `popcount(mask) = 1`. Node 1's prerequisite (Node 0) is satisfied.
- **Transition 2**: Choose Node 1 for position $1 + 1 = 2$. Profit added = `score[1] * 2 = 3 * 2 = 6`. New `mask = 3` (`11` in binary).
- **Final Result**: Total profit = $2 + 6 = 8$.

| Step | Current Mask | Available Nodes | Chosen Node | Position | Added Profit | Accumulated Profit |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `00` | {0} | 0 | 1 | $2 \times 1 = 2$ | 2 |
| 2 | `01` | {1} | 1 | 2 | $3 \times 2 = 6$ | 8 |

## Complexity
- **Time Complexity:** $\mathcal{O}(n \cdot 2^n)$. There are $2^n$ possible bitmask states, and for each state we iterate through up to $n$ candidate nodes. With $n = 22$, $22 \cdot 2^{22} \approx 9.2 \times 10^7$ operations, which easily runs within the time limit.
- **Space Complexity:** $\mathcal{O}(2^n)$ to store the memoization table for the DP states.

## Edge Cases
- **Disconnected Graph**: Nodes with no edges can be placed in any relative order; the bitmask DP naturally explores all valid permutations.
- **Linear Chain ($0 \to 1 \to \dots \to n-1$)**: Only one valid topological order exists; the DP efficiently evaluates it without branching.
- **Star Graph (Many children depend on one root)**: The root must always be picked first; the bitmask prerequisite check correctly restricts choices.

## Solution
```python
from functools import lru_cache
from typing import List

class Solution:
    def maxProfit(self, n: int, edges: List[List[int]], score: List[int]) -> int:
        # Precompute incoming requirements as bitmasks
        # prereq[v] will store a bitmask of all nodes that must appear before v
        prereq = [0] * n
        for u, v in edges:
            prereq[v] |= (1 << u)
            
        @lru_cache(None)
        def dp(mask: int) -> int:
            if mask == (1 << n) - 1:
                return 0
            
            k = mask.bit_count()  # Number of nodes already placed
            pos = k + 1           # 1-based position for the next node
            
            max_p = 0
            for v in range(n):
                # Check if node v is not yet used and its prerequisites are met
                if not (mask & (1 << v)) and (mask & prereq[v]) == prereq[v]:
                    current_profit = score[v] * pos + dp(mask | (1 << v))
                    if current_profit > max_p:
                        max_p = current_profit
                        
            return max_p

        return dp(0)
```

## Why This Works
The bitmask precisely encodes the exact subset of nodes scheduled so far, and the popcount of the mask determines the exact 1-based position of the next node to be placed. By greedily exploring all valid next nodes whose prerequisites are fully satisfied by the current subset, the memoized DFS guarantees we find the maximum possible weighted sum over all valid topological orderings.

---
<sub>Generated 2026-12-29 07:35 UTC by the Daily LeetCode Explainer (Gemini) • language: Python • not submitted automatically.</sub>
