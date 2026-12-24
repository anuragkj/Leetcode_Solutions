# [319] Bulb Switcher

**Difficulty:** Medium &nbsp;·&nbsp; **Daily Challenge:** 2026-12-24 &nbsp;·&nbsp; [Open on LeetCode](https://leetcode.com/problems/bulb-switcher/)

**Topics:** Math, Brainteaser

> 🧠 Auto-generated study note. Read it, understand it, then **paste the solution yourself** on LeetCode. Nothing here is auto-submitted.

---

## Original Problem

There are n bulbs that are initially off. You first turn on all the bulbs, then you turn off every second bulb.

On the third round, you toggle every third bulb (turning on if it's off or turning off if it's on). For the i^th round, you toggle every i bulb. For the n^th round, you only toggle the last bulb.

Return the number of bulbs that are on after n rounds.

Example 1:

Input: n = 3
Output: 1
Explanation: At first, the three bulbs are [off, off, off].
After the first round, the three bulbs are [on, on, on].
After the second round, the three bulbs are [on, off, on].
After the third round, the three bulbs are [on, off, off].
So you should return 1 because there is only one bulb is on.

Example 2:

Input: n = 0
Output: 0

Example 3:

Input: n = 1
Output: 1

Constraints:

- 0 <= n <= 10^9

**Examples / sample tests:**

```
3
0
1
```

---

## Problem Summary
We have $n$ bulbs initially **off**. We perform $n$ rounds of toggling: in round $i$, we toggle every $i$-th bulb. We need to find how many bulbs remain **on** after $n$ rounds.

## Intuition
At first glance, simulating the process takes $O(n^2)$ time, which is too slow for $n = 10^9$. We need a **brainteaser math shortcut**. 

Ask yourself: **When does a specific bulb end up ON?** 
A bulb starts **off**. Every time it is toggled, its state flips. If it is toggled an **odd** number of times, it ends up ON. If it is toggled an **even** number of times, it ends up OFF.

Who toggles bulb $k$? Only the rounds $i$ that are **factors** of $k$. For example, bulb 12 is toggled in rounds 1, 2, 3, 4, 6, and 12 (its factors). 

Factors usually come in pairs. For 12: $(1, 12)$, $(2, 6)$, $(3, 4)$. Because factors come in pairs, numbers generally have an **even** number of factors. However, **perfect squares** (like 16: $1\times16, 2\times8, 4\times4$) have one factor that pairs with itself ($4 \times 4$), meaning they have an **odd** number of factors. 

Therefore, only bulbs whose positions are **perfect squares** will be toggled an odd number of times and stay ON! The problem simply asks: *"How many numbers between 1 and $n$ are perfect squares?"* The answer is $\lfloor\sqrt{n}\rfloor$.

## Approach
1. If $n \le 0$, return `0` because no bulbs can be on.
2. Calculate the integer square root of $n$ using Python's built-in `int(n**0.5)` or `math.isqrt(n)`.
3. Return this value, as it represents the exact count of perfect squares $\le n$.

## Visualization
```mermaid
graph TD
    A[Bulb Position k] --> B{Is k a Perfect Square?}
    B -- Yes: e.g., 1, 4, 9 --> C[Odd number of factors] --> D[Ends up ON]
    B -- No: e.g., 2, 3, 5 --> E[Even number of factors] --> F[Ends up OFF]
```

## Dry Run
Let's trace $n = 3$:
- Possible bulb positions: $1, 2, 3$
- Check which are perfect squares ($\le 3$):
  - $1^2 = 1$ (Valid $\le 3$)
  - $2^2 = 4$ (Invalid, $> 3$)
- Total perfect squares = $1$ (`[1]`)
- Final Output: `1`

## Complexity
- **Time Complexity:** $O(1)$ because computing a square root takes constant time.
- **Space Complexity:** $O(1)$ as we only use a single variable for the calculation.

## Edge Cases
- **$n = 0$**: Returns `0` correctly because `int(0**0.5)` is `0`.
- **$n = 1$**: Returns `1` ($1^2 = 1$).
- **Large $n$ ($10^9$)**: Handled instantly in $O(1)$ time without memory or timeout issues.

## Solution
```python
import math

class Solution:
    def bulbSwitch(self, n: int) -> int:
        # A bulb remains on if and only if it has an odd number of divisors,
        # which happens exclusively for positions that are perfect squares.
        return math.isqrt(n)
```

## Why This Works
A bulb toggles parity each time a round number divides its position. Because divisors naturally pair up (e.g., $A \times B = K$), all numbers have an even number of divisors except perfect squares, where one divisor pairs with itself ($A \times A = K$). Thus, exactly $\lfloor\sqrt{n}\rfloor$ bulbs remain on.

---
<sub>Generated 2026-12-24 06:36 UTC by the Daily LeetCode Explainer (Gemini) • language: Python • not submitted automatically.</sub>
