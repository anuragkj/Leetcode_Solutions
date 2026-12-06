# [2097] Valid Arrangement of Pairs

**Difficulty:** Hard &nbsp;·&nbsp; **Daily Challenge:** 2026-12-06 &nbsp;·&nbsp; [Open on LeetCode](https://leetcode.com/problems/valid-arrangement-of-pairs/)

**Topics:** Array, Depth-First Search, Graph Theory, Eulerian Circuit, Eulerian Path, Semi-Eulerian Graph

> 🧠 Auto-generated study note. Read it, understand it, then **paste the solution yourself** on LeetCode. Nothing here is auto-submitted.

---

## Original Problem

You are given a 0-indexed 2D integer array pairs where pairs[i] = [start_i, end_i]. An arrangement of pairs is valid if for every index i where 1 <= i < pairs.length, we have end_i-1 == start_i.

Return any valid arrangement of pairs.

Note: The inputs will be generated such that there exists a valid arrangement of pairs.

Example 1:

Input: pairs = [[5,1],[4,5],[11,9],[9,4]]
Output: [[11,9],[9,4],[4,5],[5,1]]
Explanation:
This is a valid arrangement since end_i-1 always equals start_i.
end_0 = 9 == 9 = start_1
end_1 = 4 == 4 = start_2
end_2 = 5 == 5 = start_3

Example 2:

Input: pairs = [[1,3],[3,2],[2,1]]
Output: [[1,3],[3,2],[2,1]]
Explanation:
This is a valid arrangement since end_i-1 always equals start_i.
end_0 = 3 == 3 = start_1
end_1 = 2 == 2 = start_2
The arrangements [[2,1],[1,3],[3,2]] and [[3,2],[2,1],[1,3]] are also valid.

Example 3:

Input: pairs = [[1,2],[1,3],[2,1]]
Output: [[1,2],[2,1],[1,3]]
Explanation:
This is a valid arrangement since end_i-1 always equals start_i.
end_0 = 2 == 2 = start_1
end_1 = 1 == 1 = start_2

Constraints:

- 1 <= pairs.length <= 10^5

- pairs[i].length == 2

- 0 <= start_i, end_i <= 10^9

- start_i != end_i

- No two pairs are exactly the same.

- There exists a valid arrangement of pairs.

**Examples / sample tests:**

```
[[5,1],[4,5],[11,9],[9,4]]
[[1,3],[3,2],[2,1]]
[[1,2],[1,3],[2,1]]
```

---

## Problem Summary
We are given a list of directed edges (`pairs`), and we need to chain them together such that the ending node of each pair matches the starting node of the next pair. This is a classic graph traversal problem guaranteed to have a solution.

## Intuition
When we see a problem asking to visit every **edge** (pair) exactly once, we should immediately think of **Eulerian Paths**. Here, each unique number is a **node**, and each pair `[u, v]` is a **directed edge** from `u` to `v`. 

Since we are guaranteed a valid arrangement exists, we just need to find the start node of the Eulerian path:
1. In a directed Eulerian path, every intermediate node has equal in-degree and out-degree.
2. The **start node** has `out_degree - in_degree == 1`.
3. All other nodes have balanced degrees (or it's an Eulerian circuit where any node can start).

**Hierholzer's Algorithm** is the optimal way to find an Eulerian path in $O(E)$ time. By using post-order DFS (adding edges to our path *after* exploring all outgoing paths), we naturally handle dead ends and construct the path in reverse.

## Approach
1. **Build the Graph & Degrees:** 
   - Use a `defaultdict(list)` to store adjacency lists (edges going out from each node).
   - Track `in_degree` and `out_degree` for every node using `Counter` objects to easily find the starting node.
2. **Find the Start Node:** 
   - Scan all nodes. If a node has `out_degree - in_degree == 1`, choose it as the start.
   - If no such node exists (it's a cycle), pick any node with outgoing edges as the start.
3. **Run Hierholzer's Algorithm (Iterative DFS):**
   - Maintain a stack for current path exploration and a list for the final route.
   - While the current node has unvisited outgoing edges, pop an edge, push the next node onto the stack, and repeat.
   - When a node has no outgoing edges left, pop it from the stack and prepend (or append and reverse at the end) to our route.
4. **Format Output:** Reconstruct the pairs from the sequence of visited nodes.

## Visualization
```mermaid
graph LR
    11 -->|11,9| 9
    9 -->|9,4| 4
    4 -->|4,5| 5
    5 -->|5,1| 1
```
*Hierholzer's DFS dives deep until it gets stuck at a dead end (`1`), adds it to the result list, then backtracks to collect preceding edges.*

## Dry Run
**Input:** `pairs = [[5,1],[4,5],[11,9],[9,4]]`
- **Adjacency:** `11: [9]`, `9: [4]`, `4: [5]`, `5: [1]`
- **Out-degrees:** `11:1, 9:1, 4:1, 5:1`
- **In-degrees:** `9:1, 4:1, 5:1, 1:1`
- **Start Node:** `11` (`out=1, in=0`)

| Step | Current Stack | Current Node | Action | Route (reversed build) |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `[11]` | `11` | Take edge `11->9`, push `9` | `[]` |
| 2 | `[11, 9]` | `9` | Take edge `9->4`, push `4` | `[]` |
| 3 | `[11, 9, 4]` | `4` | Take edge `4->5`, push `5` | `[]` |
| 4 | `[11, 9, 4, 5]` | `5` | Take edge `5->1`, push `1` | `[]` |
| 5 | `[11, 9, 4, 5, 1]` | `1` | No outgoing edges. Pop `1`. | `[1]` |
| 6 | `[11, 9, 4, 5]` | `5` | No outgoing edges. Pop `5`. | `[5, 1]` |
| 7 | `[11, 9, 4]` | `4` | No outgoing edges. Pop `4`. | `[4, 5, 1]` |
| 8 | `[11, 9]` | `9` | No outgoing edges. Pop `9`. | `[9, 4, 5, 1]` |
| 9 | `[11]` | `11` | No outgoing edges. Pop `11`. | `[11, 9, 4, 5, 1]` |

**Final Node Sequence:** `[11, 9, 4, 5, 1]` $\rightarrow$ **Pairs:** `[[11,9],[9,4],[4,5],[5,1]]`.

## Complexity
- **Time Complexity:** $O(V + E)$ where $V$ is the number of unique nodes and $E$ is the number of pairs. Every edge is visited exactly once during DFS traversal.
- **Space Complexity:** $O(V + E)$ to store the adjacency list, degree counts, stack, and resulting path.

## Edge Cases
- **Eulerian Circuit (Cycles):** No node has `out > in`. The algorithm defaults to starting at the first node with outgoing edges, successfully completing the loop.
- **Max Constraints ($10^5$ pairs):** Python recursion limit could be hit with standard recursive DFS, so an **iterative stack-based** Hierholzer's algorithm is used to prevent `RecursionError`.

## Solution
```python
from collections import defaultdict, Counter

class Solution:
    def validArrangement(self, pairs: list[list[int]]) -> list[list[int]]:
        # Step 1: Build adjacency list and degree counts
        graph = defaultdict(list)
        in_degree = Counter()
        out_degree = Counter()
        
        for u, v in pairs:
            graph[u].append(v)
            out_degree[u] += 1
            in_degree[v] += 1
            
        # Step 2: Find the start node for Eulerian path
        start_node = pairs[0][0]
        for node in out_degree:
            if out_degree[node] - in_degree[node] == 1:
                start_node = node
                break
                
        # Step 3: Hierholzer's Algorithm (Iterative DFS)
        stack = [start_node]
        route = []
        
        while stack:
            curr = stack[-1]
            if graph[curr]:
                # Traverse the next available edge
                next_node = graph[curr].pop()
                stack.append(next_node)
            else:
                # No more outgoing edges, add to route
                route.append(stack.pop())
                
        # Route is built in reverse order (end to start)
        route.reverse()
        
        # Step 4: Convert node sequence back to pairs
        return [[route[i], route[i+1]] for i in range(len(route) - 1)]
```

## Why This Works
Hierholzer's algorithm guarantees that every edge in a connected graph with valid Eulerian degrees is traversed exactly once. By deferring node addition to the `route` until all outgoing paths from a vertex are exhausted, we naturally handle dead ends and correctly sequence the traversal order in reverse.

---
<sub>Generated 2026-12-06 08:01 UTC by the Daily LeetCode Explainer (Gemini) • language: Python • not submitted automatically.</sub>
