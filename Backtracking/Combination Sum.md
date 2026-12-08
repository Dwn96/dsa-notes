## **Problem**

Given an array of distinct integers, find all unique combinations that sum to a target.

- Each number can be used unlimited times.    
- Different orderings of the same numbers count as one combination.    
- Each combination must sum exactly to the target.
    

## **Approach: Backtracking (DFS)**

We explore possible combinations recursively. At each step, we choose a number, explore the resulting branch then undo the choice.

### **Implementation**

```js
var combinationSum = function(nums, target) {
    const result = []
    const curr = []

    function dfs(start, sum) {
        if (sum === target) {
            result.push([...curr])
            return
        }

        if (sum > target) return

        for (let i = start; i < nums.length; i++) {
            curr.push(nums[i])

            dfs(i, sum + nums[i])

            curr.pop()
        }
    }

    dfs(0, 0)

    return result
};
```

## **Key Insights**

### **1. Reusing elements**

```js
dfs(i, sum + nums[i])
```

We pass `i` instead of `i + 1` because the same number can be selected again.

- `i` allows reuse of the current element.
    
- `i + 1` would prevent reuse.
    

### **2. Avoiding duplicate combinations**

```js
for (let i = start; i < nums.length; i++)
```

Each recursive call only considers elements at or after `start`.

This ensures we never move backwards through the array.

For example, we can generate:

- `[2, 3]`    
- `[2, 2, 3]`
    

But never `[3, 2]` because once we choose `3`, we cannot go back to `2`.

This prevents permutations of the same combination.

### **3. Backtracking**

```js
curr.push(nums[i])

dfs(i, sum + nums[i])

curr.pop()
```

Three operations:

1. **Choose:** Add the current number to `curr`.
    
2. **Explore:** Recursively explore combinations containing that number.
    
3. **Undo:** Remove the number before exploring another choice.
    

The recursive call pauses the parent execution. Once it returns, execution resumes immediately after the recursive call.

### **4. Recursive execution context**

Every recursive call has its own:

- `start` value
    
- `sum` value
    
- `i` loop variable
    

The parent call pauses while the child explores its branch. When the child returns, the parent's loop resumes from its previous iteration.

Importantly, `curr` is shared across recursive calls, which is why we must undo modifications using `pop()`.

### **5. Passing sum correctly**

```js
dfs(i, sum + nums[i])
```

Use `sum + nums[i]`, not:

```js
dfs(i, sum += nums[i])
```

`sum + nums[i]` calculates a new value for the child without modifying the parent's `sum`.

`sum += nums[i]` modifies the parent's local variable before making the recursive call.

## **Base Cases**

**Target reached:**

```js
if (sum === target) {
    result.push([...curr])
    return
}
```

We found a valid combination. Store a copy of `curr` and stop exploring that branch.

**Target exceeded:**

```js
if (sum > target) return
```

The current combination is no longer valid. Stop exploring that branch.

_This pruning assumes all candidate numbers are positive._

## **Complexity Analysis**

## Complexity Analysis

Let:
- \(n\) = number of candidates
- \(T\) = target
- \(m\) = smallest candidate

### Time Complexity

At each recursive level, we can explore up to $n$ candidates.

The maximum recursion depth is bounded by $T/m$, since the smallest candidate is $m$.

A loose upper bound on the recursion tree is:

$$
O(n^{T/m})
$$

This excludes the cost of copying valid combinations.

### Auxiliary Space

The maximum recursion depth and size of the current combination are bounded by $T/m$.

$$
O(T/m)
$$

### Output Space

If $k$ valid combinations are found, each containing at most $T/m$ elements:

$$
O(k \cdot T/m)
$$

## **Pattern to remember**

Backtracking follows this general structure:

```js
for (let i = start; i < choices.length; i++) {
    // Choose
    curr.push(choices[i])

    // Explore
    dfs(nextStart, ...)

    // Undo
    curr.pop()
}
```