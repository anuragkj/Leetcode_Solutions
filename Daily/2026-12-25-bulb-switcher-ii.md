# [672] Bulb Switcher II

**Difficulty:** Medium &nbsp;·&nbsp; **Daily Challenge:** 2026-12-25 &nbsp;·&nbsp; [Open on LeetCode](https://leetcode.com/problems/bulb-switcher-ii/)

**Topics:** Math, Bit Manipulation, Depth-First Search, Breadth-First Search

> 🧠 Auto-generated study note. Read it, understand it, then **paste the solution yourself** on LeetCode. Nothing here is auto-submitted.

---

## Original Problem

There is a room with n bulbs labeled from 1 to n that all are turned on initially, and four buttons on the wall. Each of the four buttons has a different functionality where:

- Button 1: Flips the status of all the bulbs.

- Button 2: Flips the status of all the bulbs with even labels (i.e., 2, 4, ...).

- Button 3: Flips the status of all the bulbs with odd labels (i.e., 1, 3, ...).

- Button 4: Flips the status of all the bulbs with a label j = 3k + 1 where k = 0, 1, 2, ... (i.e., 1, 4, 7, 10, ...).

You must make exactly presses button presses in total. For each press, you may pick any of the four buttons to press.

Given the two integers n and presses, return the number of different possible statuses after performing all presses button presses.

Example 1:

Input: n = 1, presses = 1
Output: 2
Explanation: Status can be:
- [off] by pressing button 1
- [on] by pressing button 2

Example 2:

Input: n = 2, presses = 1
Output: 3
Explanation: Status can be:
- [off, off] by pressing button 1
- [on, off] by pressing button 2
- [off, on] by pressing button 3

Example 3:

Input: n = 3, presses = 1
Output: 4
Explanation: Status can be:
- [off, off, off] by pressing button 1
- [on, off, on] by pressing button 2
- [off, on, off] by pressing button 3
- [off, on, on] by pressing button 4

Constraints:

- 1 <= n <= 1000

- 0 <= presses <= 1000

**Examples / sample tests:**

```
1
1
2
1
3
1
```

---

## Problem Summary
We start with $n$ bulbs all turned **on**. We have 4 buttons that flip specific patterns of bulbs (all, evens, odds, $3k+1$). Given $n$ and the exact number of button **presses**, we want to find the total number of **unique bulb configurations** we can form.

## Intuition
At first glance, this looks like a massive state-space search ($4^{\text{presses}}$ paths). However, notice a few critical constraints:
1. **Buttons commute:** The order we press the buttons does *not* matter, only the count of presses for each button.
2. **Parity matters, not magnitude:** Pressing any button twice is the same as pressing it zero times (since toggling twice returns bulbs to their original state). Thus, we only care whether each button is pressed an **even** or **odd** number of times.
3. **Small $n$ saturation:** The button patterns repeat every 6 bulbs (LCM of 1, 2, 3). Once $n \ge 3$, adding more bulbs doesn't introduce any new distinct states because the 4 operations fully cover the modulo-6 symmetry.
4. **Press limit saturation:** After `presses >= 3`, the number of reachable states stops growing because any higher number of presses can collapse into 0, 1, 2, or 3 presses based on parity.

## Approach
1. **Handle base cases for $n$:**
   - If $n == 0$, only 1 state exists (all on).
   - If $n == 1$, only 2 states exist (all on, all off).
   - If $n == 2$:
     - `presses == 0` $\rightarrow$ 1 state
     - `presses == 1` $\rightarrow$ 3 states
     - `presses >= 2` $\rightarrow$ 4 states
2. **Handle general cases for $n \ge 3$:**
   - `presses == 0` $\rightarrow$ 1 state
   - `presses == 1` $\rightarrow$ 4 states (all 4 buttons produce unique states)
   - `presses == 2` $\rightarrow$ 7 states
   - `presses >= 3` $\rightarrow$ 8 states (maximum possible configurations)

## Visualization
```mermaid
graph TD
    A[Start: All On] -->|Button 1: All| B[All Off]
    A -->|Button 2: Evens| C[Even Off]
    A -->|Button 3: Odds| D[Odd Off]
    A -->|Button 4: 3k+1| E[3k+1 Off]
    
    style A fill:#f9f,stroke:#333,stroke-width:2px
    style B fill:#bbf,stroke:#333,stroke-width:1px
    style C fill:#bbf,stroke:#333,stroke-width:1px
    style D fill:#bbf,stroke:#333,stroke-width:1px
    style E fill:#bbf,stroke:#333,stroke-width:1px
```

## Dry Run
Let's trace `n = 1`, `presses = 1`:
- Since $n = 1$, we look at the $n = 1$ rules.
- `presses = 1`: We can press Button 1 (turns off bulb 1) or Button 2 (bulb 1 is odd, so it stays on). Wait, button 2 affects *even* indices, so for $n=1$ it does nothing. Button 3 affects *odds*, turning bulb 1 off. Button 4 affects $3k+1$, turning bulb 1 off.
- Ultimately, unique configurations for $n=1, \text{presses}=1$ are exactly **2** ([on] and [off]).

## Complexity
- **Time Complexity:** $O(1)$ because the logic reduces to a small constant number of conditional checks based on $n$ and `presses`.
- **Space Complexity:** $O(1)$ as no extra data structures are scaled with inputs.

## Edge Cases
- **`presses = 0`**: Always returns `1` (the initial all-on state), regardless of $n$.
- **Large $n$ and `presses` ($n = 1000, presses = 1000$)**: Handled instantly in $O(1)$ time because states cap out at 8 once $n \ge 3$ and `presses \ge 3`.

## Solution
```python
class Solution:
    def flipLights(self, n: int, presses: int) -> int:
        if presses == 0:
            return 1
        if n == 1:
            return 2
        if n == 2:
            return 3 if presses == 1 else 4
        
        # For n >= 3
        if presses == 1:
            return 4
        elif presses == 2:
            return 7
        else: # presses >= 3
            return 8
```

## Why This Works
The solution works because the state space of bulb configurations under these four symmetrical toggle operations collapses into a tiny fixed set of possibilities. By analyzing the mathematical invariants of button commutativity, modulo-6 periodicity, and press parity, we bypass the need for any simulation or graph search entirely.

---
<sub>Generated 2026-12-25 06:50 UTC by the Daily LeetCode Explainer (Gemini) • language: Python • not submitted automatically.</sub>
