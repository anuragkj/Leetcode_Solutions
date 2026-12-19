# [1961] Check If String Is a Prefix of Array

**Difficulty:** Easy &nbsp;·&nbsp; **Daily Challenge:** 2026-12-19 &nbsp;·&nbsp; [Open on LeetCode](https://leetcode.com/problems/check-if-string-is-a-prefix-of-array/)

**Topics:** Array, Two Pointers, String

> 🧠 Auto-generated study note. Read it, understand it, then **paste the solution yourself** on LeetCode. Nothing here is auto-submitted.

---

## Original Problem

Given a string s and an array of strings words, determine whether s is a prefix string of words.

A string s is a prefix string of words if s can be made by concatenating the first k strings in words for some positive k no larger than words.length.

Return true if s is a prefix string of words, or false otherwise.

Example 1:

Input: s = "iloveleetcode", words = ["i","love","leetcode","apples"]
Output: true
Explanation:
s can be made by concatenating "i", "love", and "leetcode" together.

Example 2:

Input: s = "iloveleetcode", words = ["apples","i","love","leetcode"]
Output: false
Explanation:
It is impossible to make s using a prefix of arr.

Constraints:

- 1 <= words.length <= 100

- 1 <= words[i].length <= 20

- 1 <= s.length <= 1000

- words[i] and s consist of only lowercase English letters.

**Examples / sample tests:**

```
"iloveleetcode"
["i","love","leetcode","apples"]
"iloveleetcode"
["apples","i","love","leetcode"]
```

---

## Problem Summary
We are given a string `s` and a list of strings `words`. We need to determine if `s` can be formed by concatenating some number of the *leading* (prefix) strings from `words`, starting from the very first element.

## Intuition
Instead of trying to chop up string `s` to match `words`, let's do the opposite: build the prefix strings from `words` one by one, keeping a running total of the concatenated text. As we add each word, we can check if our built-up string matches `s`. If it ever matches `s`, we return `true`. If our built-up string becomes *longer* than `s` without matching it, it's impossible, so we can stop and return `false`.

## Approach
1. Initialize an empty string or list to track our current concatenated string (or keep a running length counter).
2. Loop through each word in `words`:
   - Append the current word to our running concatenation.
   - If the running string equals `s`, return `True`.
   - If the length of the running string exceeds the length of `s`, we can immediately stop and return `False` (optimization).
3. If the loop finishes without a match, return `False`.

## Visualization
```mermaid
graph TD
    A["s = 'iloveleetcode'"] --> B["Start: curr = ''"]
    B --> C["Add 'i' -> curr = 'i'"]
    C --> D["Add 'love' -> curr = 'ilove'"]
    D --> E["Add 'leetcode' -> curr = 'iloveleetcode'"]
    E -->|Matches s!| F["Return True"]
```

## Dry Run
Walkthrough for `s = "iloveleetcode"`, `words = ["i","love","leetcode","apples"]`:

| Step | Current Word | Running String (`curr`) | Condition Check | Result |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `"i"` | `"i"` | `curr == s`? False. Length < len(s)? Yes. | Continue |
| 2 | `"love"` | `"ilove"` | `curr == s`? False. Length < len(s)? Yes. | Continue |
| 3 | `"leetcode"` | `"iloveleetcode"` | `curr == s`? **True!** | Return `True` |

Final Result: `True`

## Complexity
- **Time Complexity:** $O(N)$, where $N$ is the total number of characters across all words up to the length of `s`. In the worst case, we examine each relevant word and concatenate it.
- **Space Complexity:** $O(N)$ to store the running concatenated string, which will not exceed the length of `s`.

## Edge Cases
- **`words` elements are much longer than `s`:** The length check (`len(curr) > len(s)`) safely breaks the loop early.
- **`s` is longer than all words combined:** The loop finishes normally and returns `False`.
- **First word doesn't match the start of `s`:** The running string immediately diverges in length or value, returning `False`.

## Solution
```python
class Solution:
    def isPrefixString(self, s: str, words: list[str]) -> bool:
        curr = ""
        for word in words:
            curr += word
            if curr == s:
                return True
            if len(curr) > len(s):
                break
        return False
```

## Why This Works
By sequentially building valid prefix combinations from the array and comparing them against `s`, we guarantee that we only test valid prefix strings in the correct order, leveraging early stopping to keep operations well within performance limits.

---
<sub>Generated 2026-12-19 05:38 UTC by the Daily LeetCode Explainer (Gemini) • language: Python • not submitted automatically.</sub>
