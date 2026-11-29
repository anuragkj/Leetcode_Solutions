# [2076] Process Restricted Friend Requests

**Difficulty:** Hard &nbsp;·&nbsp; **Daily Challenge:** 2026-11-29 &nbsp;·&nbsp; [Open on LeetCode](https://leetcode.com/problems/process-restricted-friend-requests/)

**Topics:** Union-Find, Graph Theory

> 🧠 Auto-generated study note. Read it, understand it, then **paste the solution yourself** on LeetCode. Nothing here is auto-submitted.

---

## Original Problem

You are given an integer n indicating the number of people in a network. Each person is labeled from 0 to n - 1.

You are also given a 0-indexed 2D integer array restrictions, where restrictions[i] = [x_i, y_i] means that person x_i and person y_i cannot become friends, either directly or indirectly through other people.

Initially, no one is friends with each other. You are given a list of friend requests as a 0-indexed 2D integer array requests, where requests[j] = [u_j, v_j] is a friend request between person u_j and person v_j.

A friend request is successful if u_j and v_j can be friends. Each friend request is processed in the given order (i.e., requests[j] occurs before requests[j + 1]), and upon a successful request, u_j and v_j become direct friends for all future friend requests.

Return a boolean array result, where each result[j] is true if the j^th friend request is successful or false if it is not.

Note: If u_j and v_j are already direct friends, the request is still successful.

Example 1:

Input: n = 3, restrictions = [[0,1]], requests = [[0,2],[2,1]]
Output: [true,false]
Explanation:
Request 0: Person 0 and person 2 can be friends, so they become direct friends.
Request 1: Person 2 and person 1 cannot be friends since person 0 and person 1 would be indirect friends (1--2--0).

Example 2:

Input: n = 3, restrictions = [[0,1]], requests = [[1,2],[0,2]]
Output: [true,false]
Explanation:
Request 0: Person 1 and person 2 can be friends, so they become direct friends.
Request 1: Person 0 and person 2 cannot be friends since person 0 and person 1 would be indirect friends (0--2--1).

Example 3:

Input: n = 5, restrictions = [[0,1],[1,2],[2,3]], requests = [[0,4],[1,2],[3,1],[3,4]]
Output: [true,false,true,false]
Explanation:
Request 0: Person 0 and person 4 can be friends, so they become direct friends.
Request 1: Person 1 and person 2 cannot be friends since they are directly restricted.
Request 2: Person 3 and person 1 can be friends, so they become direct friends.
Request 3: Person 3 and person 4 cannot be friends since person 0 and person 1 would be indirect friends (0--4--3--1).

Constraints:

- 2 <= n <= 1000

- 0 <= restrictions.length <= 1000

- restrictions[i].length == 2

- 0 <= x_i, y_i <= n - 1

- x_i != y_i

- 1 <= requests.length <= 1000

- requests[j].length == 2

- 0 <= u_j, v_j <= n - 1

- u_j != v_j

**Examples / sample tests:**

```
3
[[0,1]]
[[0,2],[2,1]]
3
[[0,1]]
[[1,2],[0,2]]
5
[[0,1],[1,2],[2,3]]
[[0,4],[1,2],[3,1],[3,4]]
```

---

## Problem Summary
You are given `n` people and a list of `restrictions` where `[x, y]` means `x` and `y` can never be friends (directly or indirectly). You then process a list of `requests` `[u, v]` in order. For each request, determine if `u` and `v` can become friends without violating any restriction. If successful, they become friends for future requests. Return a boolean array indicating the success of each request.

## Intuition
The problem involves managing groups of friends (connected components) and checking for conflicts when merging these groups. This is a classic scenario for the **Union-Find** data structure. Each person initially belongs to their own group. When two people become friends, their groups merge. The core idea is to use Union-Find to efficiently:
1. Determine if two people are already friends (in the same group).
2. Merge two groups when a friend request is successful.
3. Crucially, *before* merging two groups, check if this merge would cause any restricted pair `[x, y]` to end up in the same group.

## Approach
We will use the **Union-Find** data structure to manage the connected components (friend groups) of people.

1.  **Initialize Union-Find:**
    *   Create a `parent` array of size `n`, where `parent[i] = i` initially. This means each person is their own parent and thus in their own distinct group.
    *   (Optional but good practice for efficiency) Create a `size` array of size `n`, where `size[i] = 1` initially. This helps optimize the `union` operation.

2.  **Define Union-Find Operations:**
    *   `find(i)`: This function returns the **root** (representative) of the set that `i` belongs to. It also performs **path compression** by making all nodes on the path from `i` to the root point directly to the root, flattening the tree for faster future lookups.
    *   `union(i, j)`: This function merges the sets containing `i` and `j`. It finds the roots of `i` and `j`, say `root_i` and `root_j`. If they are different, it merges the smaller tree under the root of the larger tree (using the `size` array) to keep the trees balanced.

3.  **Process Friend Requests:**
    *   Initialize an empty `results` list to store boolean outcomes.
    *   For each request `[u, v]` in the `requests` list:
        a.  Find the roots of `u` and `v`: `root_u = find(u)` and `root_v = find(v)`.
        b.  **Check if already friends:** If `root_u == root_v`, `u` and `v` are already in the same group. The request is successful. Append `true` to `results` and continue to the next request.
        c.  **Check for restrictions:** If `root_u != root_v`, we need to determine if merging their groups would violate any restriction.
            *   Assume `can_be_friends = true`.
            *   Iterate through every restriction `[x, y]` in the `restrictions` list:
                *   Find the roots of `x` and `y`: `root_x = find(x)` and `root_y = find(y)`.
                *   Check if `x` is in `u`'s current group (`root_x == root_u`) AND `y` is in `v`'s current group (`root_y == root_v`).
                *   OR check if `x` is in `v`'s current group (`root_x == root_v`) AND `y` is in `u`'s current group (`root_y == root_u`).
                *   If either of these conditions is true, it means merging `u`'s and `v`'s groups would cause `x` and `y` to become friends (indirectly), which is forbidden. Set `can_be_friends = false` and `break` from the restrictions loop.
        d.  **Apply merge or not:**
            *   If `can_be_friends` is `true` (no restrictions violated), perform `union(u, v)`. Append `true` to `results`.
            *   If `can_be_friends` is `false` (a restriction would be violated), do *not* perform `union(u, v)`. Append `false` to `results`.

4.  **Return `results`**.

## Visualization
Let's visualize a scenario where a request is denied due to a restriction.
Suppose we have people 0, 1, 2, 3.
Restriction: `[0, 1]` (0 and 1 cannot be friends).
Current Friend Groups:
*   Group A: {0, 2} (0 and 2 are friends)
*   Group B: {1, 3} (1 and 3 are friends)

This means: `find(0) = find(2)` (let's say `0`), and `find(1) = find(3)` (let's say `1`).

```mermaid
graph TD
    subgraph Current Groups
        A[Group A]
        B[Group B]
    end

    0 --- 2
    1 --- 3

    A --> 0
    A --> 2
    B --> 1
    B --> 3

    style 0 fill:#f9f,stroke:#333,stroke-width:2px
    style 1 fill:#f9f,stroke:#333,stroke-width:2px
    style 2 fill:#ccf,stroke:#333,stroke-width:2px
    style 3 fill:#ccf,stroke:#333,stroke-width:2px

    linkStyle 0 stroke:red,stroke-width:2px,stroke-dasharray: 5 5;
    0 -- "Cannot be friends" -- 1
```

Now, a request comes: `[2, 3]` want to be friends.

1.  `root_u = find(2)` which is `0`.
2.  `root_v = find(3)` which is `1`.
3.  Since `root_u (0) != root_v (1)`, they are not currently friends.
4.  Check restrictions: `[x, y] = [0, 1]`.
    *   `root_x = find(0)` which is `0`.
    *   `root_y = find(1)` which is `1`.
    *   Is `(root_x == root_u` AND `root_y == root_v)`? Yes, `(0 == 0` AND `1 == 1)`.
    *   This means if `0`'s group and `1`'s group merge, `0` and `1` would become friends. This violates the restriction.
5.  Therefore, the request `[2, 3]` is unsuccessful. The groups remain separate.

## Dry Run
Let's walk through **Example 1:**
`n = 3`, `restrictions = [[0,1]]`, `requests = [[0,2],[2,1]]`

Initial state:
`parent = [0, 1, 2]` (each person is their own root)
`size = [1, 1, 1]`
`results = []`

| Request `[u, v]` | `root_u` | `root_v` | `can_be_friends` | Restrictions Check (`[x,y]`) | `root_x` | `root_y` | Condition `(root_x==root_u && root_y==root_v) || (root_x==root_v && root_y==root_u)` | Action | `parent` (after) | `results` |
| :--------------- | :------- | :------- | :--------------- | :----------------------------- | :------- | :------- | :--------------------------------------------------------------------------------- | :----- | :--------------- | :-------- |
| `[0,2]`          | `find(0)=0` | `find(2)=2` | `true`           | `[0,1]`                        | `find(0)=0` | `find(1)=1` | `(0==0 && 1==2)` is `false`. `(0==2 && 1==0)` is `false`.                        | No violation. | `union(0,2)`: `parent=[0,1,0]`, `size=[2,1,1]` | `[true]` |
| `[2,1]`          | `find(2)=0` | `find(1)=1` | `true`           | `[0,1]`                        | `find(0)=0` | `find(1)=1` | `(0==0 && 1==1)` is `true`. **Violation!**                                       | `can_be_friends = false` | No `union`. `parent` remains `[0,1,0]` | `[true, false]` |

Final `results`: `[true, false]`

## Complexity
*   **Time Complexity:** O(N + M \* R \* α(N))
    *   `N`: number of people.
    *   `M`: number of requests.
    *   `R`: number of restrictions.
    *   `α(N)`: Inverse Ackermann function, which is practically a constant (very small, typically < 5) for any realistic `N`.
    *   Initialization takes O(N). Each request involves a few `find` operations (O(α(N))) and iterating through all `R` restrictions, each with two `find` operations (O(R \* α(N))). A successful request also involves one `union` operation (O(α(N))).
    *   Given `N, M, R <= 1000`, this is roughly `1000 + 1000 * 1000 * 4`, which is about `4 * 10^6` operations, well within typical time limits.
*   **Space Complexity:** O(N + M)
    *   O(N) for the `parent` and `size` arrays in Union-Find.
    *   O(M) for storing the `results` array.

## Edge Cases
*   **Empty `restrictions` list:** If there are no restrictions, `can_be_friends` will always remain `true` after the restrictions loop. All requests will be successful. The solution handles this correctly.
*   **Empty `requests` list:** The loop over `requests` won't run, and an empty `results` list will be returned. This is correct.
*   **`u` and `v` are already friends:** The `root_u == root_v` check handles this, immediately appending `true` without checking restrictions or performing a `union`. This is correct.
*   **`n = 2`, `restrictions = [[0,1]]`, `requests = [[0,1]]`:** The request `[0,1]` would be denied because `root_x=0`, `root_y=1`, `root_u=0`, `root_v=1` would trigger the violation condition. Correctly returns `[false]`.

## Solution

```python
class Solution:
    def friendRequests(self, n: int, restrictions: list[list[int]], requests: list[list[int]]) -> list[bool]:
        
        # Helper class for Union-Find operations
        class UnionFind:
            def __init__(self, n_nodes):
                # parent[i] stores the parent of element i.
                # Initially, each element is its own parent (root of its own set).
                self.parent = list(range(n_nodes))
                # size[i] stores the size of the set rooted at i.
                # Used for union by size optimization to keep trees flat.
                self.size = [1] * n_nodes 

            def find(self, i):
                # If i is the root of its set, return i.
                if self.parent[i] == i:
                    return i
                # Otherwise, recursively find the root and apply path compression.
                # Path compression flattens the tree by making every node on the path
                # point directly to the root.
                self.parent[i] = self.find(self.parent[i])
                return self.parent[i]

            def union(self, i, j):
                # Find the roots of the sets containing i and j.
                root_i = self.find(i)
                root_j = self.find(j)

                # If they are already in the same set, no union needed.
                if root_i != root_j:
                    # Union by size: attach the smaller tree under the root of the larger tree.
                    # This helps maintain a balanced tree structure.
                    if self.size[root_i] < self.size[root_j]:
                        root_i, root_j = root_j, root_i # Swap to ensure root_i is the larger tree
                    
                    self.parent[root_j] = root_i # Make root_i the parent of root_j
                    self.size[root_i] += self.size[root_j] # Update the size of the new combined set
                    return True # A merge actually happened
                return False # i and j were already in the same set

        # Initialize the Union-Find structure for 'n' people.
        uf = UnionFind(n)
        
        # This list will store the boolean results for each friend request.
        results = []

        # Process each friend request in the given order.
        for u, v in requests:
            # Find the current representatives (roots) of the sets containing u and v.
            root_u = uf.find(u)
            root_v = uf.find(v)

            # Case 1: u and v are already in the same connected component (already friends).
            # The request is successful.
            if root_u == root_v:
                results.append(True)
                continue # Move to the next request

            # Case 2: u and v are not currently friends.
            # We need to check if merging their components would violate any restriction.
            can_be_friends = True
            for x, y in restrictions:
                # Find the current representatives of the restricted people x and y.
                root_x = uf.find(x)
                root_y = uf.find(y)

                # A restriction [x, y] is violated if:
                # (x is currently in u's component AND y is currently in v's component)
                # OR
                # (x is currently in v's component AND y is currently in u's component)
                # If this condition is met, then merging u's and v's components would
                # indirectly make x and y friends, which is forbidden.
                if (root_x == root_u and root_y == root_v) or \
                   (root_x == root_v and root_y == root_u):
                    can_be_friends = False # Mark as unable to be friends
                    break # No need to check further restrictions for this request

            # Based on the restriction check, decide whether to merge components.
            if can_be_friends:
                # If no restrictions were violated, perform the union operation.
                # This effectively makes u and v direct friends and merges their components.
                uf.union(u, v)
                results.append(True)
            else:
                # If restrictions were violated, the request is unsuccessful.
                # The components of u and v remain separate.
                results.append(False)
        
        return results

```

## Why This Works
This solution works because the **Union-Find** data structure efficiently models the dynamic grouping of friends. Each connected component in the Union-Find structure represents a group of people who are friends (directly or indirectly). The `find` operation quickly determines the representative of a group, allowing us to check if two people are in the same group. The `union` operation merges two groups into one, reflecting a successful friend request.

The core logic for handling restrictions is sound: before merging `u`'s group (`root_u`) and `v`'s group (`root_v`), we iterate through *all* restrictions `[x, y]`. For each restriction, we check if `x` is currently in `root_u`'s group and `y` is in `root_v`'s group (or vice-versa). If this condition is met, merging `root_u` and `root_v` would inevitably make `x` and `y` part of the same new, larger group, thus violating the restriction. By performing this check *before* the `union` operation, we ensure that the Union-Find structure always reflects a valid set of friendships that adhere to all restrictions. If a request would lead to a violation, we simply skip the `union` and mark the request as unsuccessful, preserving the integrity of the friend network.

---
<sub>Generated 2026-11-29 07:52 UTC by the Daily LeetCode Explainer (Gemini) • language: Python • not submitted automatically.</sub>
