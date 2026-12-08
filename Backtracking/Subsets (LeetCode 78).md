
## **Approach: Backtracking**

Given an array of unique elements, return all possible subsets (the power set).

### **Key insight**

Every element has two possible choices:

1. Include it in the current subset.    
2. Exclude it from the current subset.
    

For \(n\) elements, there are \(2^n\) possible subsets.

## **Solution**

```js
var subsets = function(nums) {
    const res = []
    const subset = []

    function backtrack(i) {
        if (i === nums.length) {
            res.push([...subset])
            return
        }

        // Include current element
        subset.push(nums[i])
        backtrack(i + 1)

        // Exclude current element
        subset.pop()
        backtrack(i + 1)
    }

    backtrack(0)
    return res
};
```

## **How backtracking works**

At each index, we explore both possibilities before moving on.

**1. Include the element**

```
subset.push(nums[i])
backtrack(i + 1)
```

Add the current element and recursively explore all possibilities with that element included.

**2. Undo the decision**

```
subset.pop()
```

Once the recursive call finishes, execution resumes immediately after that call.

We remove the element to restore the subset to its previous state.

**3. Explore the alternative**

```
backtrack(i + 1)
```

Explore all possibilities where the current element is excluded.

### **Important: Why do we use** `pop()`**?**

We reuse the same `subset` array throughout the recursion.

`pop()` undoes the previous choice so that one branch doesn't affect another.

Think of it as:

- Make a choice.    
- Explore that choice completely.    
- Undo the choice.    
- Explore the alternative.
    

## **Decision tree**

For `nums = [1, 2]`:

```
                    []
                  /    \
             Include 1  Exclude 1
                /           \
              [1]            []
             /   \          /  \
       Include 2 Exclude 2  +2   -2
          /          \      /     \
       [1,2]         [1]   [2]     []
```

The leaves represent the completed subsets.

Result:

```
[[1, 2], [1], [2], []]
```

## **Base case**

```js
if (i === nums.length) {
    res.push([...subset])
    return
}
```

We've processed every element. The current subset is complete, so we save a copy.

**Why** `[...subset]`**?**

The subset array is mutable. We use `push()` and `pop()` to modify it.

The spread creates an independent copy so previously collected subsets aren't affected by subsequent changes.

## Complexity

Complexity
For an array of $n$ elements:
- Number of subsets: $2^n$
- Each subset takes up to $O(n)$ to copy.
Therefore:
- Time: $O(n \cdot 2^n)$
- Auxiliary space: $O(n)$ for recursion and the current subset.
- Output space: $O(n \cdot 2^n)$

## **Mental model to remember**

**The call stack handles the exploration. Backtracking handles undoing decisions.**

When a recursive call finishes, its parent resumes exactly where it left off.

That is why `pop()` executes only after the entire recursive branch has finished.