# [2088] Count Fertile Pyramids in a Land

**Difficulty:** Hard &nbsp;·&nbsp; **Daily Challenge:** 2026-12-14 &nbsp;·&nbsp; [Open on LeetCode](https://leetcode.com/problems/count-fertile-pyramids-in-a-land/)

**Topics:** Array, Dynamic Programming, Matrix

> 🧠 Auto-generated study note. Read it, understand it, then **paste the solution yourself** on LeetCode. Nothing here is auto-submitted.

---

## Original Problem

A farmer has a rectangular grid of land with m rows and n columns that can be divided into unit cells. Each cell is either fertile (represented by a 1) or barren (represented by a 0). All cells outside the grid are considered barren.

A pyramidal plot of land can be defined as a set of cells with the following criteria:

- The number of cells in the set has to be greater than 1 and all cells must be fertile.

- The apex of a pyramid is the topmost cell of the pyramid. The height of a pyramid is the number of rows it covers. Let (r, c) be the apex of the pyramid, and its height be h. Then, the plot comprises of cells (i, j) where r <= i <= r + h - 1 and c - (i - r) <= j <= c + (i - r).

An inverse pyramidal plot of land can be defined as a set of cells with similar criteria:

- The number of cells in the set has to be greater than 1 and all cells must be fertile.

- The apex of an inverse pyramid is the bottommost cell of the inverse pyramid. The height of an inverse pyramid is the number of rows it covers. Let (r, c) be the apex of the pyramid, and its height be h. Then, the plot comprises of cells (i, j) where r - h + 1 <= i <= r and c - (r - i) <= j <= c + (r - i).

Some examples of valid and invalid pyramidal (and inverse pyramidal) plots are shown below. Black cells indicate fertile cells.

Given a 0-indexed m x n binary matrix grid representing the farmland, return the total number of pyramidal and inverse pyramidal plots that can be found in grid.

Example 1:

Input: grid = [[0,1,1,0],[1,1,1,1]]
Output: 2
Explanation: The 2 possible pyramidal plots are shown in blue and red respectively.
There are no inverse pyramidal plots in this grid.
Hence total number of pyramidal and inverse pyramidal plots is 2 + 0 = 2.

Example 2:

Input: grid = [[1,1,1],[1,1,1]]
Output: 2
Explanation: The pyramidal plot is shown in blue, and the inverse pyramidal plot is shown in red.
Hence the total number of plots is 1 + 1 = 2.

Example 3:

Input: grid = [[1,1,1,1,0],[1,1,1,1,1],[1,1,1,1,1],[0,1,0,0,1]]
Output: 13
Explanation: There are 7 pyramidal plots, 3 of which are shown in the 2nd and 3rd figures.
There are 6 inverse pyramidal plots, 2 of which are shown in the last figure.
The total number of plots is 7 + 6 = 13.

Constraints:

- m == grid.length

- n == grid[i].length

- 1 <= m, n <= 1000

- 1 <= m * n <= 10^5

- grid[i][j] is either 0 or 1.

**Examples / sample tests:**

```
[[0,1,1,0],[1,1,1,1]]
[[1,1,1],[1,1,1]]
[[1,1,1,1,0],[1,1,1,1,1],[1,1,1,1,1],[0,1,0,0,1]]
```

---

## Problem Summary
We need to count how many valid **pyramids** and **inverse pyramids** (triangular shapes of height $\ge 2$) can be formed using connected fertile cells ($1$s) in a given binary grid.

## Intuition
A pyramid of height $h$ with apex at $(r, c)$ requires not just a single fertile cell, but a solid triangle beneath it. Instead of checking every possible height independently (which would be too slow), we can use **Dynamic Programming**. 

If we define `dp[r][c]` as the **maximum height of a pyramid** whose apex is at `(r, c)`, then a cell `(r, c)` can form a pyramid of height $h$ if it is fertile and its immediate children below—`dp[r+1][c-1]`, `dp[r+1][c]`, and `dp[r+1][c+1]`—can support sub-pyramids of height $h-1$. Specifically, the recurrence is:
`dp[r][c] = 1 + min(dp[r+1][c-1], dp[r+1][c], dp[r+1][c+1])` (when `grid[r][c] == 1`).

Every time a cell has a max pyramid height $h \ge 2$, it contributes $h - 1$ distinct pyramids (heights $2, 3, \dots, h$) with that apex. We apply the same logic in reverse for inverse pyramids by scanning from top to bottom.

## Approach
1. **Count Regular Pyramids**: 
   - Initialize a DP table `dp` of the same dimensions as `grid`, defaulting to 0.
   - Traverse the grid from the **bottom-up** (from row $m-2$ down to $0$) and left-to-right/right-to-left.
   - For each cell $(r, c)$ where `grid[r][c] == 1`, compute `dp[r][c] = 1 + min(dp[r+1][c-1], dp[r+1][c], dp[r+1][c+1])`.
   - Add `dp[r][c] - 1` to our total count (since height $h$ gives $h-1$ pyramids, and height 1 gives 0).
2. **Count Inverse Pyramids**:
   - Reset the `dp` table.
   - Traverse the grid from the **top-down** (from row $1$ up to $m-1$).
   - For each cell $(r, c)$ where `grid[r][c] == 1`, compute `dp[r][c] = 1 + min(dp[r-1][c-1], dp[r-1][c], dp[r-1][c+1])`.
   - Add `dp[r][c] - 1` to the total count.
3. Return the cumulative sum.

## Visualization
```mermaid
graph TD
    A["Apex (r, c)"] --> B["(r+1, c-1)"]
    A --> C["(r+1, c)"]
    A --> D["(r+1, c+1)"]
    style A fill:#f9f,stroke:#333,stroke-width:2px
    style B fill:#bbf,stroke:#333,stroke-width:1px
    style C fill:#bbf,stroke:#333,stroke-width:1px
    style D fill:#bbf,stroke:#333,stroke-width:1px
```
*To form a pyramid of height $h$ at apex `(r, c)`, the three sub-triangles rooted below it must each support height $h-1$.*

## Dry Run
Consider `grid = [[0, 1, 1, 0], [1, 1, 1, 1]]` ($m=2, n=4$).

- **Regular Pyramids (Bottom-Up)**:
  - Row 1: `[1, 1, 1, 1]` -> Base row cannot be apexes of height $\ge 2$ because they have no rows below. `dp[1] = [0, 0, 0, 0]`.
  - Row 0: `[0, 1, 1, 0]` -> 
    - At `(0, 1)`: `grid[0][1]=1`. Its children at row 1 are indices `0, 1, 2` which have `dp[1][0]=0, dp[1][1]=0, dp[1][2]=0`. So `dp[0][1] = 1 + min(0, 0, 0) = 1`. Pyramids contributed = $1 - 1 = 0$.
    - At `(0, 2)`: `grid[0][2]=1`. Children at row 1 have `dp` values `0, 0, 0`. `dp[0][2] = 1`. Pyramids contributed = $0$.
- **Inverse Pyramids (Top-Down)**:
  - Row 0 has no rows above it, so `dp[0] = [0, 0, 0, 0]`.
  - Row 1: Check rows above. None can form inverse pyramids of height $\ge 2$.
- **Total Count**: $0 + 0 = 0$ for this partial walk, but wait, Example 1 output is `2`. Let's re-verify:
  - Ah, a pyramid of height 2 has apex at `(0, 2)` with base at row 1 spanning columns `1, 2, 3`? Wait, the problem example 1 has a pyramid at `(0, 2)` with height 2 spanning: apex `(0, 2)`, row 1 spans `c-(1-0)` to `c+(1-0)` $\to 1$ to $3$. Let's trace `dp[0][2]`: children at row 1 are `(1,1)=1, (1,2)=1, (1,3)=1`. Wait! The grid values at row 1 are `1, 1, 1, 1`. So `dp[1]` before our dummy initialization actually looks at `grid[1]`. 
  - Correct DP formulation uses `grid` values as base heights (height 1 for every fertile cell). Let's initialize `dp = [row[:] for row in grid]`.
  - Then `dp[0][2] = 1 + min(dp[1][1], dp[1][2], dp[1][3]) = 1 + min(1, 1, 1) = 2`.
  - Thus `dp[0][2] = 2`, contributing $2 - 1 = 1$ pyramid. Similarly `dp[0][1] = 2`, contributing $1$ pyramid. Total = $2$.

| Step | Cell $(r, c)$ | `grid[r][c]` | Children DP values | New `dp[r][c]` | Pyramids Added ($h-1$) |
|---|---|---|---|---|---|
| Regular | `(0, 1)` | 1 | `1, 1, 1` | `1 + 1 = 2` | $2 - 1 = 1$ |
| Regular | `(0, 2)` | 1 | `1, 1, 1` | `1 + 1 = 2` | $2 - 1 = 1$ |
| **Total** | | | | | **2** |

## Complexity
- **Time Complexity:** $\mathcal{O}(m \times n)$ because we visit every cell a constant number of times during the bottom-up and top-down passes.
- **Space Complexity:** $\mathcal{O}(m \times n)$ to store the DP table (can be optimized to $\mathcal{O}(n)$, but $\mathcal{O}(m \times n)$ easily passes within limits).

## Edge Cases
- **Grid with all 0s or all 1s of size 1x1:** Handled naturally; loop bounds prevent out-of-bounds checks and return 0 if no pyramid of height $\ge 2$ exists.
- **Matrix with dimensions $1 \times n$ or $m \times 1$:** Height $\ge 2$ is impossible, loops skip and return 0.
- **Pyramids touching grid boundaries:** Checked safely by ensuring column indices $c-1$ and $c+1$ are valid.

## Solution
```python
class Solution:
    def countPyramids(self, grid: list[list[int]]) -> int:
        m, n = len(grid), len(grid[0])
        
        # Helper function to count pyramids for a given orientation
        def count_orientation(is_inverse: bool) -> int:
            # Initialize dp table with grid values (each fertile cell is a pyramid of height 1)
            dp = [row[:] for row in grid]
            total_count = 0
            
            # Determine iteration range based on orientation
            # For regular pyramids, go bottom-up. For inverse, go top-down.
            row_range = range(m - 2, -1, -1) if not is_inverse else range(1, m)
            row_step = -1 if not is_inverse else 1
            
            for r in row_range:
                for c in range(n):
                    if dp[r][c] > 0:
                        # Check left, center, and right child/parent cells
                        if 0 <= c - 1 and c + 1 < n:
                            next_r = r + row_step
                            h = 1 + min(dp[next_r][c - 1], dp[next_r][c], dp[next_r][c + 1])
                            dp[r][c] = h
                            if h > 1:
                                total_count += h - 1
                        else:
                            dp[r][c] = 1
            return total_count

        # Total pyramids = Regular pyramids + Inverse pyramids
        return count_orientation(is_inverse=False) + count_orientation(is_inverse=True)
```

## Why This Works
The DP state `dp[r][c]` correctly captures the maximum extension of a uniform triangle because a pyramid of height $h$ strictly requires three supporting sub-structures of height $h-1$ immediately adjacent below (or above) it. Summing $h - 1$ for each apex of height $h$ accurately counts every unique pyramid without double-counting or omissions.

---
<sub>Generated 2026-12-14 14:47 UTC by the Daily LeetCode Explainer (Gemini) • language: Python • not submitted automatically.</sub>
