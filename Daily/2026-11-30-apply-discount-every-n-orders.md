# [1357] Apply Discount Every n Orders

**Difficulty:** Medium &nbsp;·&nbsp; **Daily Challenge:** 2026-11-30 &nbsp;·&nbsp; [Open on LeetCode](https://leetcode.com/problems/apply-discount-every-n-orders/)

**Topics:** Array, Hash Table, Design

> 🧠 Auto-generated study note. Read it, understand it, then **paste the solution yourself** on LeetCode. Nothing here is auto-submitted.

---

## Original Problem

There is a supermarket that is frequented by many customers. The products sold at the supermarket are represented as two parallel integer arrays products and prices, where the i^th product has an ID of products[i] and a price of prices[i].

When a customer is paying, their bill is represented as two parallel integer arrays product and amount, where the j^th product they purchased has an ID of product[j], and amount[j] is how much of the product they bought. Their subtotal is calculated as the sum of each amount[j] * (price of the j^th product).

The supermarket decided to have a sale. Every n^th customer paying for their groceries will be given a percentage discount. The discount amount is given by discount, where they will be given discount percent off their subtotal. More formally, if their subtotal is bill, then they would actually pay bill * ((100 - discount) / 100).

Implement the Cashier class:

- Cashier(int n, int discount, int[] products, int[] prices) Initializes the object with n, the discount, and the products and their prices.

- double getBill(int[] product, int[] amount) Returns the final total of the bill with the discount applied (if any). Answers within 10^-5 of the actual value will be accepted.

Example 1:

Input
["Cashier","getBill","getBill","getBill","getBill","getBill","getBill","getBill"]
[[3,50,[1,2,3,4,5,6,7],[100,200,300,400,300,200,100]],[[1,2],[1,2]],[[3,7],[10,10]],[[1,2,3,4,5,6,7],[1,1,1,1,1,1,1]],[[4],[10]],[[7,3],[10,10]],[[7,5,3,1,6,4,2],[10,10,10,9,9,9,7]],[[2,3,5],[5,3,2]]]
Output
[null,500.0,4000.0,800.0,4000.0,4000.0,7350.0,2500.0]
Explanation
Cashier cashier = new Cashier(3,50,[1,2,3,4,5,6,7],[100,200,300,400,300,200,100]);
cashier.getBill([1,2],[1,2]);                        // return 500.0. 1^st customer, no discount.
                                                     // bill = 1 * 100 + 2 * 200 = 500.
cashier.getBill([3,7],[10,10]);                      // return 4000.0. 2^nd customer, no discount.
                                                     // bill = 10 * 300 + 10 * 100 = 4000.
cashier.getBill([1,2,3,4,5,6,7],[1,1,1,1,1,1,1]);    // return 800.0. 3^rd customer, 50% discount.
                                                     // Original bill = 1600
                                                     // Actual bill = 1600 * ((100 - 50) / 100) = 800.
cashier.getBill([4],[10]);                           // return 4000.0. 4^th customer, no discount.
cashier.getBill([7,3],[10,10]);                      // return 4000.0. 5^th customer, no discount.
cashier.getBill([7,5,3,1,6,4,2],[10,10,10,9,9,9,7]); // return 7350.0. 6^th customer, 50% discount.
                                                     // Original bill = 14700, but with
                                                     // Actual bill = 14700 * ((100 - 50) / 100) = 7350.
cashier.getBill([2,3,5],[5,3,2]);                    // return 2500.0.  7^th customer, no discount.

Constraints:

- 1 <= n <= 10^4

- 0 <= discount <= 100

- 1 <= products.length <= 200

- prices.length == products.length

- 1 <= products[i] <= 200

- 1 <= prices[i] <= 1000

- The elements in products are unique.

- 1 <= product.length <= products.length

- amount.length == product.length

- product[j] exists in products.

- 1 <= amount[j] <= 1000

- The elements of product are unique.

- At most 1000 calls will be made to getBill.

- Answers within 10^-5 of the actual value will be accepted.

**Examples / sample tests:**

```
["Cashier","getBill","getBill","getBill","getBill","getBill","getBill","getBill"]
[[3,50,[1,2,3,4,5,6,7],[100,200,300,400,300,200,100]],[[1,2],[1,2]],[[3,7],[10,10]],[[1,2,3,4,5,6,7],[1,1,1,1,1,1,1]],[[4],[10]],[[7,3],[10,10]],[[7,5,3,1,6,4,2],[10,10,10,9,9,9,7]],[[2,3,5],[5,3,2]]]
```

---

## Problem Summary
This problem asks us to implement a `Cashier` system for a supermarket. It needs to store product prices and calculate a customer's bill. A special rule applies: every `n`-th customer receives a `discount` percentage off their total bill.

## Intuition
The core idea is to keep track of two main things:
1.  **Product Prices**: We need a fast way to look up the price of any product given its ID. Since product IDs are unique and we'll be doing many lookups, a **hash map (dictionary in Python)** is ideal for mapping product IDs to their prices.
2.  **Customer Count**: We need to know which customer is currently paying to determine if they qualify for a discount. A simple **counter** that increments with each `getBill` call will serve this purpose.

With these two pieces of information, calculating the bill becomes straightforward: sum up the costs of all items, then check the customer counter to see if a discount needs to be applied.

## Approach
We will implement the `Cashier` class with the following steps:

1.  **`__init__` Method (Initialization):**
    *   Store the given `n` (the discount frequency) and `discount` percentage as instance variables.
    *   Create an empty dictionary, say `self.product_prices`, to store product ID-to-price mappings.
    *   Iterate through the input `products` and `prices` arrays. For each `i`, add an entry `products[i]: prices[i]` to `self.product_prices`. This allows for **O(1) average time complexity** price lookups later.
    *   Initialize a `self.customer_count` instance variable to `0`. This counter will keep track of how many customers have paid so far.

2.  **`getBill` Method (Calculate Bill):**
    *   **Increment `self.customer_count`** by 1. This marks the arrival of a new customer.
    *   Initialize a `subtotal` variable to `0.0` (using a float to handle potential decimal values).
    *   Iterate through the `product` and `amount` arrays provided for the current customer's purchase. These arrays are parallel, meaning `product[j]` is the ID of an item and `amount[j]` is the quantity bought.
        *   For each item, retrieve its `price` from `self.product_prices` using `product[j]` as the key.
        *   Add `amount[j] * price` to the `subtotal`.
    *   After calculating the `subtotal`, check if the current `self.customer_count` is a multiple of `self.n`. This can be done using the modulo operator: `if self.customer_count % self.n == 0:`.
    *   If it is a multiple, apply the discount:
        *   Calculate the discount factor: `(100 - self.discount) / 100.0`.
        *   Multiply the `subtotal` by this `discount_factor`.
    *   Finally, return the calculated `subtotal`.

## Visualization

```mermaid
graph TD
    subgraph Cashier Object State
        A[n: int (e.g., 3)]
        B[discount_percentage: int (e.g., 50)]
        C[customer_count: int (starts at 0)]
        D[product_prices: dict (e.g., {1:100, 2:200, ...})]
    end

    E[getBill(product_list, amount_list)] --> F{1. Increment customer_count}
    F --> G{2. Initialize subtotal = 0.0}
    G --> H{3. For each item (product_id, quantity) in customer's purchase:}
    H --> I[3a. Lookup price = product_prices[product_id]]
    I --> J[3b. Add quantity * price to subtotal]
    J --> H
    H --> K{4. Is customer_count % n == 0?}
    K -- Yes --> L[5a. Calculate discount_factor = (100 - discount_percentage) / 100.0]
    L --> M[5b. subtotal = subtotal * discount_factor]
    K -- No --> M
    M --> N[6. Return subtotal]
```

## Dry Run
Let's trace Example 1:
`Cashier(3, 50, [1,2,3,4,5,6,7], [100,200,300,400,300,200,100])`

Initial state:
`self.n = 3`
`self.discount_percentage = 50`
`self.product_prices = {1:100, 2:200, 3:300, 4:400, 5:300, 6:200, 7:100}`
`self.customer_count = 0`

| Call | `customer_count` (before) | `product` | `amount` | `customer_count` (after increment) | Subtotal Calculation | Discount Check (`count % n == 0`) | Final Bill |
| :--- | :------------------------ | :-------- | :-------- | :--------------------------------- | :------------------- | :-------------------------------- | :--------- |
| `getBill` | 0 | `[1,2]` | `[1,2]` | 1 | `1*100 + 2*200 = 500` | `1 % 3 != 0` (No) | `500.0` |
| `getBill` | 1 | `[3,7]` | `[10,10]` | 2 | `10*300 + 10*100 = 4000` | `2 % 3 != 0` (No) | `4000.0` |
| `getBill` | 2 | `[1,2,3,4,5,6,7]` | `[1,1,1,1,1,1,1]` | 3 | `1*100 + ... + 1*100 = 1600` | `3 % 3 == 0` (Yes) | `1600 * ( (100-50)/100 ) = 800.0` |
| `getBill` | 3 | `[4]` | `[10]` | 4 | `10*400 = 4000` | `4 % 3 != 0` (No) | `4000.0` |
| `getBill` | 4 | `[7,3]` | `[10,10]` | 5 | `10*100 + 10*300 = 4000` | `5 % 3 != 0` (No) | `4000.0` |
| `getBill` | 5 | `[7,5,3,1,6,4,2]` | `[10,10,10,9,9,9,7]` | 6 | `10*100 + 10*300 + 10*300 + 9*100 + 9*200 + 9*400 + 7*200 = 14700` | `6 % 3 == 0` (Yes) | `14700 * ( (100-50)/100 ) = 7350.0` |
| `getBill` | 6 | `[2,3,5]` | `[5,3,2]` | 7 | `5*200 + 3*300 + 2*300 = 2500` | `7 % 3 != 0` (No) | `2500.0` |

## Complexity
*   **Time Complexity:**
    *   `__init__`: **O(P)**, where P is the number of unique products (`products.length`), to populate the `product_prices` dictionary.
    *   `getBill`: **O(M)**, where M is the number of items in the current customer's bill (`product.length`). This is because we iterate through the purchased items, and each price lookup in the hash map takes **O(1)** on average.
*   **Space Complexity:**
    *   **O(P)**, where P is the number of unique products, to store the `product_prices` dictionary. The `customer_count`, `n`, and `discount` variables take constant space.

## Edge Cases
*   **`discount = 0`**: The discount factor becomes `(100 - 0) / 100.0 = 1.0`, meaning the bill remains unchanged, which is correct.
*   **`discount = 100`**: The discount factor becomes `(100 - 100) / 100.0 = 0.0`, meaning the bill becomes `0.0`, which is correct (100% off).
*   **`n = 1`**: Every customer gets a discount, as `customer_count % 1` will always be `0`. This is handled correctly.
*   **Minimum purchases**: The constraints state `1 <= product.length`, so a customer always buys at least one item. The logic correctly calculates the subtotal for any number of items.
*   **Large values**: Product prices and amounts can be up to 1000. With up to 200 distinct products, a subtotal can reach `200 * 1000 * 1000 = 2 * 10^8`. Python's `float` type can handle these values and maintain the required precision (`10^-5`).

## Solution

```python
class Cashier:

    def __init__(self, n: int, discount: int, products: list[int], prices: list[int]):
        # Store the discount frequency and percentage
        self.n = n
        self.discount_percentage = discount
        
        # Create a dictionary for O(1) average time complexity lookup of product prices
        self.product_prices = {}
        for i in range(len(products)):
            self.product_prices[products[i]] = prices[i]
            
        # Initialize customer counter
        self.customer_count = 0

    def getBill(self, product: list[int], amount: list[int]) -> float:
        # Increment customer count for the current transaction
        self.customer_count += 1
        
        subtotal = 0.0
        # Calculate the subtotal based on purchased items and their quantities
        for i in range(len(product)):
            product_id = product[i]
            quantity = amount[i]
            
            # Look up the price of the product
            price = self.product_prices[product_id]
            
            subtotal += quantity * price
            
        # Check if the current customer is eligible for a discount
        if self.customer_count % self.n == 0:
            # Apply the discount. The formula is bill * ((100 - discount) / 100)
            discount_factor = (100 - self.discount_percentage) / 100.0
            subtotal *= discount_factor
            
        return subtotal


# Your Cashier object will be instantiated and called as such:
# obj = Cashier(n, discount, products, prices)
# param_1 = obj.getBill(product,amount)
```

## Why This Works
This solution correctly implements the `Cashier` system by maintaining a **customer counter** and an **efficient price lookup table**. The `__init__` method sets up the initial state, including pre-processing product prices into a dictionary for quick access. Each call to `getBill` accurately increments the customer counter, calculates the subtotal by iterating through the purchased items and retrieving their prices, and then **conditionally applies the discount** only if the current customer's count is a multiple of `n`. This approach ensures that all rules are followed precisely and calculations are performed efficiently.

---
<sub>Generated 2026-11-30 08:54 UTC by the Daily LeetCode Explainer (Gemini) • language: Python • not submitted automatically.</sub>
