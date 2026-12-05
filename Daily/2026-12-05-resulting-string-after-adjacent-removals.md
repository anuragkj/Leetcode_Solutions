# [3561] Resulting String After Adjacent Removals

**Difficulty:** Medium &nbsp;·&nbsp; **Daily Challenge:** 2026-12-05 &nbsp;·&nbsp; [Open on LeetCode](https://leetcode.com/problems/resulting-string-after-adjacent-removals/)

**Topics:** String, Stack, Simulation

> 🧠 Auto-generated study note. Read it, understand it, then **paste the solution yourself** on LeetCode. Nothing here is auto-submitted.

---

## Original Problem

You are given a string s consisting of lowercase English letters.

You must repeatedly perform the following operation while the string s has at least two consecutive characters:

- Remove the leftmost pair of adjacent characters in the string that are consecutive in the alphabet, in either order (e.g., 'a' and 'b', or 'b' and 'a').

- Shift the remaining characters to the left to fill the gap.

Return the resulting string after no more operations can be performed.

Note: Consider the alphabet as circular, thus 'a' and 'z' are consecutive.

Example 1:

Input: s = "abc"

Output: "c"

Explanation:

- Remove "ab" from the string, leaving "c" as the remaining string.

- No further operations are possible. Thus, the resulting string after all possible removals is "c".

Example 2:

Input: s = "adcb"

Output: ""

Explanation:

- Remove "dc" from the string, leaving "ab" as the remaining string.

- Remove "ab" from the string, leaving "" as the remaining string.

- No further operations are possible. Thus, the resulting string after all possible removals is "".

Example 3:

Input: s = "zadb"

Output: "db"

Explanation:

- Remove "za" from the string, leaving "db" as the remaining string.

- No further operations are possible. Thus, the resulting string after all possible removals is "db".

Constraints:

- 1 <= s.length <= 10^5

- s consists only of lowercase English letters.

**Examples / sample tests:**

```
"abc"
"adcb"
"zadb"
```

---

## Problem Summary
We repeatedly remove the first pair of adjacent characters in a string that are **alphabetically consecutive** (including circular pairs like `'z'` and `'a'`), shifting the rest left, until no such pairs remain. We must return the final reduced string.

## Intuition
When a removal happens, the characters to the left and right of the removed pair suddenly become adjacent, potentially creating a *new* valid pair that can be removed (like collapsing "ab" in "a**ab**c" leaves "abc", then "ab" leaves "c"). This pattern of checking the **most recently processed elements** shouts **Stack**. As we iterate through the string, we push characters onto a stack and immediately check if the top two characters form a consecutive pair. If they do, we pop both!

## Approach
1. Initialize an empty list `stack` to act as our character stack.
2. Loop through each character `char` in the input string `s`.
3. For each `char`, check if the `stack` is non-empty and if the top of the stack and `char` are consecutive in the alphabet (accounting for the circular `'a' <-> 'z'` wrap-around).
4. If they form a consecutive pair, **pop** the top of the stack (discards the pair). Otherwise, **push** `char` onto the stack.
5. After the loop finishes, join the characters remaining in the `stack` into a string and return it.

## Visualization
```mermaid
graph TD
    subgraph "Processing s = 'abc'"
        A["Read 'a' -> Stack: ['a']"] --> B["Read 'b' -> 'a'&'b' consecutive! Pop 'a'. Stack: []"]
        B --> C["Read 'c' -> Stack: ['c']"]
    end
```

## Dry Run
Let's dry run `s = "abc"`:

| Step | Current Char | Action | Stack State After Step |
| :--- | :--- | :--- | :--- |
| 1 | `'a'` | Stack empty, push `'a'` | `['a']` |
| 2 | `'b'` | `'a'` and `'b'` are consecutive. **Pop `'a'`**. | `[]` |
| 3 | `'c'` | Stack empty, push `'c'` | `['c']` |

*Final Result:* `"c"`

## Complexity
- **Time Complexity:** $O(n)$ where $n$ is the length of `s`. Each character is pushed and popped at most once.
- **Space Complexity:** $O(n)$ to store the characters in the stack.

## Edge Cases
- **No removals possible (e.g., `"ace"`):** Stack accumulates all characters and returns the original string.
- **Complete cancellation (e.g., `"ab"`):** Stack becomes empty, returns `""`.
- **Circular adjacency (e.g., `"za"` or `"az"`):** Handled via modular arithmetic or explicit check for `('a', 'z')` and `('z', 'a')`.

## Solution
```python
class Solution:
    def resultingString(self, s: str) -> str:
        stack = []
        for char in s:
            if stack:
                top = stack[-1]
                # Check if top and current char are consecutive (including circular 'a'-'z')
                if abs(ord(top) - ord(char)) == 1 or {top, char} == {'a', 'z'}:
                    stack.pop()
                    continue
            stack.append(char)
        return "".join(stack)
```

## Why This Works
The stack maintains an invariant where all adjacent characters inside the stack are *non-consecutive*. Whenever a new character triggers a consecutive pair with the stack top, removing them correctly simulates the leftmost-first removal rule because checking the stack top always looks at the most recently exposed adjacent boundary.

---
<sub>Generated 2026-12-05 08:18 UTC by the Daily LeetCode Explainer (Gemini) • language: Python • not submitted automatically.</sub>
