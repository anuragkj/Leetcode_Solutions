# [3894] Traffic Signal Color

**Difficulty:** Easy &nbsp;·&nbsp; **Daily Challenge:** 2026-12-27 &nbsp;·&nbsp; [Open on LeetCode](https://leetcode.com/problems/traffic-signal-color/)

**Topics:** Math, String, Simulation

> 🧠 Auto-generated study note. Read it, understand it, then **paste the solution yourself** on LeetCode. Nothing here is auto-submitted.

---

## Original Problem

You are given an integer timer representing the remaining time (in seconds) on a traffic signal.

The signal follows these rules:

- If timer == 0, the signal is "Green"

- If timer == 30, the signal is "Orange"

- If 30 < timer <= 90, the signal is "Red"

Return the current state of the signal. If none of the above conditions are met, return "Invalid".

Example 1:

Input: timer = 60

Output: "Red"

Explanation:

Since timer = 60, and 30 < timer <= 90, the answer is "Red".

Example 2:

Input: timer = 5

Output: "Invalid"

Explanation:

Since timer = 5, it does not satisfy any of the given conditions, the answer is "Invalid".

Constraints:

- 0 <= timer <= 1000

**Examples / sample tests:**

```
60
5
```

---

## Problem Summary
We need to map a given integer `timer` representing traffic signal seconds to its corresponding color string based on specific conditional rules. If the timer does not match any rule, we return `"Invalid"`.

## Intuition
This is a straightforward **conditional branching** problem. There is no hidden state or complex simulation needed; we just translate the problem statement's exact inequalities and equality checks directly into Python `if-elif-else` statements.

## Approach
1. Check if `timer == 0`. If true, return `"Green"`.
2. Check if `timer == 30`. If true, return `"Orange"`.
3. Check if `30 < timer <= 90`. If true, return `"Red"`.
4. If none of the conditions match, fall back to returning `"Invalid"`.

## Visualization
```mermaid
flowchart TD
    Start([Input: timer]) --> Check0{timer == 0?}
    Check0 -- Yes --> ResGreen([Return "Green"])
    Check0 -- No --> Check30{timer == 30?}
    Check30 -- Yes --> ResOrange([Return "Orange"])
    Check30 -- No --> CheckRange{30 < timer <= 90?}
    CheckRange -- Yes --> ResRed([Return "Red"])
    CheckRange -- No --> ResInvalid([Return "Invalid"])
```

## Dry Run
Let's trace **Example 1** where `timer = 60`.

| Step | Condition Checked | Expression | Result | Action / Next Step |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `timer == 0` | `60 == 0` | `False` | Move to next check |
| 2 | `timer == 30` | `60 == 30` | `False` | Move to next check |
| 3 | `30 < timer <= 90` | `30 < 60 <= 90` | `True` | Return `"Red"` |

Final Output: `"Red"`

## Complexity
- **Time Complexity:** $\mathcal{O}(1)$. We perform a constant number of direct numerical comparisons.
- **Space Complexity:** $\mathcal{O}(1)$. No extra memory is allocated regardless of the input value.

## Edge Cases
- **Boundary Values (`0`, `30`, `90`)**: Handled correctly by exact equality (`0`, `30`) and inclusive range boundaries (`<= 90`).
- **Values in between gaps (`5`, `15`, `1000`)**: If they fall outside defined conditions, they safely drop through to `"Invalid"`.

## Solution
```python
class Solution:
    def trafficSignal(self, timer: int) -> str:
        if timer == 0:
            return "Green"
        elif timer == 30:
            return "Orange"
        elif 30 < timer <= 90:
            return "Red"
        else:
            return "Invalid"
```

## Why This Works
The code directly implements the mutually exclusive conditional intervals given in the problem statement in sequential order, ensuring that any valid integer input maps uniquely to its correct signal state or defaults to `"Invalid"`.

---
<sub>Generated 2026-12-27 06:21 UTC by the Daily LeetCode Explainer (Gemini) • language: Python • not submitted automatically.</sub>
