# [1201] Ugly Number III

**Difficulty:** Medium &nbsp;·&nbsp; **Daily Challenge:** 2026-12-01 &nbsp;·&nbsp; [Open on LeetCode](https://leetcode.com/problems/ugly-number-iii/)

**Topics:** Math, Binary Search, Combinatorics, Number Theory, Least Common Multiple, Euclidean Algorithm, Greatest Common Divisor, Inclusion-Exclusion Principle

> 🧠 Auto-generated study note. Read it, understand it, then **paste the solution yourself** on LeetCode. Nothing here is auto-submitted.

---

## Original Problem

An ugly number is a positive integer that is divisible by a, b, or c.

Given four integers n, a, b, and c, return the n^th ugly number.

Example 1:

Input: n = 3, a = 2, b = 3, c = 5
Output: 4
Explanation: The ugly numbers are 2, 3, 4, 5, 6, 8, 9, 10... The 3^rd is 4.

Example 2:

Input: n = 4, a = 2, b = 3, c = 4
Output: 6
Explanation: The ugly numbers are 2, 3, 4, 6, 8, 9, 10, 12... The 4^th is 6.

Example 3:

Input: n = 5, a = 2, b = 11, c = 13
Output: 10
Explanation: The ugly numbers are 2, 4, 6, 8, 10, 11, 12, 13... The 5^th is 10.

Constraints:

- 1 <= n, a, b, c <= 10^9

- 1 <= a * b * c <= 10^18

- It is guaranteed that the result will be in range [1, 2 * 10^9].

**Examples / sample tests:**

```
3
2
3
5
4
2
3
4
5
2
11
13
```

---

## Problem Summary
This problem asks us to find the `n`-th positive integer that is divisible by at least one of three given positive integers: `a`, `b`, or `c`. These numbers are called "ugly numbers" in the context of this problem, distinct from the standard definition.

## Intuition
The problem asks for the **`n`-th smallest number** that satisfies a certain property (being divisible by `a`, `b`, or `c`). This is a classic pattern that suggests **binary search on the answer**.

Here's why:
1.  **Monotonicity**: If a number `X` has `k` ugly numbers less than or equal to it, then any number `Y > X` will have at least `k` ugly numbers less than or equal to it (i.e., `count_ugly(Y) >= count_ugly(X)`). This non-decreasing property is crucial for binary search.
2.  **Counting Function**: If we can efficiently implement a function `count_ugly(num)` that tells us "how many ugly numbers are there less than or equal to `num`?", we can use binary search to find the smallest `num` for which `count_ugly(num)` is at least `n`.

The core challenge then becomes implementing `count_ugly(num)`. Since an ugly number is divisible by `a`, `b`, *or* `c`, this is a job for the **Inclusion-Exclusion Principle**.

## Approach
The solution involves three main parts: helper functions for GCD and LCM, the `count_ugly_numbers_up_to` function using Inclusion-Exclusion, and finally, the binary search.

1.  **Helper Function: `gcd(x, y)`**
    *   We need the Greatest Common Divisor (GCD) to calculate the Least Common Multiple (LCM).
    *   The **Euclidean algorithm** is used for efficient GCD calculation: `gcd(x, y) = gcd(y, x % y)` until `y` becomes 0, at which point `x` is the GCD.

2.  **Helper Function: `lcm(x, y)`**
    *   The Least Common Multiple (LCM) of two numbers `x` and `y` can be calculated using the formula: `lcm(x, y) = (x * y) // gcd(x, y)`.
    *   To prevent potential overflow if `x * y` is very large (though Python handles large integers automatically, it's good practice for other languages), it's safer to compute `(x // gcd(x, y)) * y`.

3.  **Helper Function: `count_ugly_numbers_up_to(num, a, b, c)`**
    *   This function counts how many positive integers up to `num` are divisible by `a`, `b`, or `c`.
    *   Let `S_a` be the set of numbers `k <= num` divisible by `a`, `S_b` for `b`, and `S_c` for `c`. We want to find `|S_a U S_b U S_c|`.
    *   Using the **Inclusion-Exclusion Principle**:
        `|S_a U S_b U S_c| = |S_a| + |S_b| + |S_c| - (|S_a intersect S_b| + |S_a intersect S_c| + |S_b intersect S_c|) + |S_a intersect S_b intersect S_c|`
    *   **Count multiples of single numbers**:
        *   `|S_a| = num // a`
        *   `|S_b| = num // b`
        *   `|S_c| = num // c`
    *   **Count multiples of pairs (intersections)**: A number divisible by both `x` and `y` is a multiple of `lcm(x, y)`.
        *   `|S_a intersect S_b| = num // lcm(a, b)`
        *   `|S_a intersect S_c| = num // lcm(a, c)`
        *   `|S_b intersect S_c| = num // lcm(b, c)`
    *   **Count multiples of triples (intersection)**: A number divisible by `a`, `b`, and `c` is a multiple of `lcm(a, b, c)`.
        *   `|S_a intersect S_b intersect S_c| = num // lcm(lcm(a, b), c)`
    *   Sum these up according to the Inclusion-Exclusion formula.

4.  **Binary Search**
    *   Define the search range: `low = 1` (the smallest possible ugly number) and `high = 2 * 10^9` (the maximum possible result given by constraints).
    *   Initialize `ans = high` to store the smallest `mid` that satisfies the condition.
    *   While `low <= high`:
        *   Calculate `mid = low + (high - low) // 2`.
        *   Call `count = count_ugly_numbers_up_to(mid, a, b, c)`.
        *   If `count >= n`: This `mid` could be our `n`-th ugly number, or it's too large. We store `mid` in `ans` and try to find a smaller one by setting `high = mid - 1`.
        *   If `count < n`: This `mid` is too small. We need to look for a larger number, so set `low = mid + 1`.
    *   Return `ans`.

## Visualization

```mermaid
graph TD
    subgraph Binary Search for N-th Ugly Number
        Start --> A[Initialize: low=1, high=2e9, ans=2e9]
        A --> B{low <= high?}
        B -- Yes --> C[mid = low + (high - low) // 2]
        C --> D{count_ugly_numbers_up_to(mid) >= n?}
        D -- Yes --> E[ans = mid, high = mid - 1]
        D -- No --> F[low = mid + 1]
        E --> B
        F --> B
        B -- No --> G[Return ans]
    end

    subgraph count_ugly_numbers_up_to(num, a, b, c)
        H[Count multiples of a: num/a]
        I[Count multiples of b: num/b]
        J[Count multiples of c: num/c]
        K[Count multiples of lcm(a,b): num/lcm(a,b)]
        L[Count multiples of lcm(a,c): num/lcm(a,c)]
        M[Count multiples of lcm(b,c): num/lcm(b,c)]
        N[Count multiples of lcm(a,b,c): num/lcm(a,b,c)]
        H,I,J,K,L,M,N --> O[Apply Inclusion-Exclusion Principle]
        O --> P[Return total count]
    end
```

## Dry Run
Let's trace Example 1: `n = 3, a = 2, b = 3, c = 5`.
The `count_ugly_numbers_up_to(num, 2, 3, 5)` function calculates:
`num/2 + num/3 + num/5 - (num/lcm(2,3) + num/lcm(2,5) + num/lcm(3,5)) + num/lcm(2,3,5)`
`= num/2 + num/3 + num/5 - (num/6 + num/10 + num/15) + num/30`

Initial state: `low = 1`, `high = 2 * 10^9`, `ans = 2 * 10^9`.

| Iteration | `low` | `high` | `mid` | `count_ugly_numbers_up_to(mid)` | `count >= n`? (n=3) | Action | `ans` |
| :-------- | :---- | :----- | :---- | :------------------------------ | :------------------ | :----- | :---- |
| 1         | 1     | 2e9    | 1e9   | (very large)                    | True                | `high = 1e9 - 1` | 1e9   |
| ...       | ...   | ...    | ...   | ...                             | ...                 | ...    | ...   |
| X         | 1     | 10     | 5     | `5/2+5/3+5/5 - (5/6+5/10+5/15) + 5/30` <br> `= 2+1+1 - (0+0+0) + 0 = 4` | True                | `ans = 5`, `high = 4` | 5     |
| X+1       | 1     | 4      | 2     | `2/2+2/3+2/5 - (2/6+2/10+2/15) + 2/30` <br> `= 1+0+0 - (0+0+0) + 0 = 1` | False               | `low = 3`            | 5     |
| X+2       | 3     | 4      | 3     | `3/2+3/3+3/5 - (3/6+3/10+3/15) + 3/30` <br> `= 1+1+0 - (0+0+0) + 0 = 2` | False               | `low = 4`            | 5     |
| X+3       | 4     | 4      | 4     | `4/2+4/3+4/5 - (4/6+4/10+4/15) + 4/30` <br> `= 2+1+0 - (0+0+0) + 0 = 3` | True                | `ans = 4`, `high = 3` | 4     |
| X+4       | 4     | 3      | -     | -                               | -                   | Loop ends (`low > high`) | 4     |

Final result: `4`. This matches Example 1.

## Complexity
*   **Time Complexity**: `O(log(MAX_RESULT) * log(max(a, b, c)))`
    *   The binary search performs `log(MAX_RESULT)` iterations, where `MAX_RESULT` is `2 * 10^9`. This is approximately `log2(2 * 10^9) ≈ 31` iterations.
    *   Inside each iteration, `count_ugly_numbers_up_to` is called. This function involves a constant number of arithmetic operations and calls to `gcd` and `lcm`.
    *   The `gcd` function (Euclidean algorithm) takes `O(log(min(x, y)))` time. Since `a, b, c` can be up to `10^9`, `log(10^9)` is approximately `30`.
    *   Therefore, the total time complexity is dominated by `log(MAX_RESULT)` binary search iterations multiplied by the `log(max(a,b,c))` complexity of GCD calculations.
*   **Space Complexity**: `O(1)`
    *   The solution uses a constant amount of extra space for variables, regardless of the input size.

## Edge Cases
*   **`n = 1`**: The binary search will correctly find `min(a, b, c)` as the first ugly number.
*   **`a, b, c` are multiples of each other (e.g., `a=2, b=4, c=8`)**: The Inclusion-Exclusion Principle naturally handles this. For instance, `lcm(2,4)=4`, so multiples of 4 are already multiples of 2. The formula correctly adjusts the counts to avoid overcounting.
*   **`a, b, c` are large prime numbers**: The `lcm` values will be very large (up to `10^18` as per constraints), but Python's arbitrary-precision integers handle this without overflow. The `num // lcm_value` operations will correctly yield small counts.
*   **`a, b, c` are small (e.g., `a=1, b=1, c=1`)**: `count_ugly_numbers_up_to(num, 1, 1, 1)` simplifies to `num`. The binary search will correctly return `n`.

## Solution

```python
class Solution:
    def nthUglyNumber(self, n: int, a: int, b: int, c: int) -> int:
        
        # Helper function to calculate Greatest Common Divisor (GCD)
        # using the Euclidean algorithm.
        def gcd(x, y):
            while y:
                x, y = y, x % y
            return x

        # Helper function to calculate Least Common Multiple (LCM)
        # LCM(x, y) = (x * y) // GCD(x, y).
        # We use (x // gcd(x, y)) * y to prevent potential overflow
        # if x * y is very large, though Python handles large integers automatically.
        # Problem constraints guarantee a, b, c >= 1, so no need to handle x=0 or y=0.
        def lcm(x, y):
            return (x // gcd(x, y)) * y

        # Helper function to count how many ugly numbers are less than or equal to 'num'.
        # An ugly number is defined as being divisible by a, b, or c.
        # We use the Inclusion-Exclusion Principle:
        # |A U B U C| = |A| + |B| + |C| - (|A intersect B| + |A intersect C| + |B intersect C|) + |A intersect B intersect C|
        def count_ugly_numbers_up_to(num, a, b, c):
            # Count multiples of individual numbers
            count_a = num // a
            count_b = num // b
            count_c = num // c

            # Calculate LCMs for pairs to find intersections
            lcm_ab = lcm(a, b)
            lcm_ac = lcm(a, c)
            lcm_bc = lcm(b, c)

            # Count multiples of pairs (intersections)
            count_ab = num // lcm_ab
            count_ac = num // lcm_ac
            count_bc = num // lcm_bc

            # Calculate LCM for all three numbers to find the triple intersection
            # lcm(lcm(x, y), z) is equivalent to lcm(x, y, z)
            lcm_abc = lcm(lcm_ab, c) 
            
            # Count multiples of all three (triple intersection)
            count_abc = num // lcm_abc

            # Apply the Inclusion-Exclusion Principle
            total_count = count_a + count_b + count_c - (count_ab + count_ac + count_bc) + count_abc
            return total_count

        # Binary search for the n-th ugly number.
        # The search space for the answer is [1, 2 * 10^9] as per problem constraints.
        low = 1
        high = 2 * 10**9 # Maximum possible result given in constraints
        
        ans = high # Initialize with an upper bound, which will be refined

        while low <= high:
            mid = low + (high - low) // 2 # Calculate mid to prevent potential overflow (though Python handles large ints)
            
            # Check how many ugly numbers are less than or equal to 'mid'
            count = count_ugly_numbers_up_to(mid, a, b, c)

            if count >= n:
                # If 'count' is >= n, 'mid' could be our answer or it's too large.
                # We store 'mid' as a potential answer and try to find a smaller one.
                ans = mid
                high = mid - 1
            else:
                # If 'count' is < n, 'mid' is too small.
                # We need to look in the upper half.
                low = mid + 1
        
        return ans

```

## Why This Works
The solution works because the function `count_ugly_numbers_up_to(num)` is **monotonically non-decreasing**. This means that if `num1 < num2`, then `count_ugly_numbers_up_to(num1) <= count_ugly_numbers_up_to(num2)`. This monotonic property is the fundamental requirement for applying **binary search**.

By using binary search, we efficiently narrow down the search space for the `n`-th ugly number. When `count_ugly_numbers_up_to(mid)` is greater than or equal to `n`, `mid` is a *possible* candidate for the `n`-th ugly number (or it's too large), so we try to find a smaller one by searching in the lower half. When `count_ugly_numbers_up_to(mid)` is less than `n`, `mid` is definitely too small, so we must search in the upper half. This process guarantees that `ans` will converge to the smallest number `X` such that there are at least `n` ugly numbers less than or equal to `X`, which is precisely the `n`-th ugly number. The **Inclusion-Exclusion Principle** correctly calculates the count of ugly numbers up to `num` by accurately accounting for numbers divisible by `a`, `b`, or `c` without overcounting.

---
<sub>Generated 2026-12-01 16:32 UTC by the Daily LeetCode Explainer (Gemini) • language: Python • not submitted automatically.</sub>
