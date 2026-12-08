## **Approach: Backtracking**

Generate every possible ordering of the input numbers.

Unlike subsets, **order matters**. Every permutation must contain all elements exactly once.

## **Solution**

```js
var permute = function(nums) {
    const res = []
    const curr = []
    const used = new Array(nums.length).fill(false)

    function dfs() {
        if(curr.length === nums.length) {
            res.push([...curr])
            return
        }

        for(let i = 0; i < nums.length; i++) {
            if(used[i]) continue

            curr.push(nums[i])
            used[i] = true

            dfs()

            curr.pop()
            used[i] = false
        }
    }

    dfs()
    return res
};
```

## **Key concepts**

### **1. Tracking used elements**

Use a boolean array to track which elements are already in the current permutation.

For `[1, 2, 3]`:

```js
used = [false, false, false]
```

After choosing `1` and `2`:

```js
used = [true, true, false]
```

Only `3` remains available.

### **2. Why start every recursive call at index 0?**

Unlike Subsets and Combination Sum, we don't move forward through the array.

Every position in a permutation can contain any unused element.

The `used` array prevents selecting an element twice along the same path.

For example, `[2, 1, 3]` must be possible even though `1` comes before `2` in the input.

### **3. Backtracking**

After exploring a choice, undo it:

```
curr.pop()
used[i] = false
```

- `curr.pop()` removes the element from the current permutation.
    
- `used[i] = false` makes the element available to other branches.
    

**Important:** `used` tracks the current recursion path, not globally explored elements.

### **4. Why copy** `curr`**?**

```
res.push([...curr])
```

`curr` is mutable and gets modified throughout backtracking.

We create a copy so previously completed permutations aren't affected by subsequent changes.

### **5. Why don't we call DFS after undoing?**

The `for` loop already handles alternative choices.

- Recursive call: explores deeper.
    
- Backtracking: restores the previous state.
    
- Loop: moves to the next available choice.
    

We don't need another recursive call after popping because the loop continues naturally.

## **Backtracking structures**

There are two common ways to explore alternatives.

**Include / Exclude (Subsets)**

```js
// Include
curr.push(nums[index])
dfs(index + 1)

// Undo
curr.pop()

// Exclude
dfs(index + 1)
```

Each decision is represented by a separate recursive call.

**Choice Loop (Permutations)**

```js
for(let i = 0; i < nums.length; i++) {
    if(used[i]) continue

    curr.push(nums[i])
    used[i] = true

    dfs()

    curr.pop()
    used[i] = false
}
```

The loop explores alternative choices while recursion explores deeper possibilities.

Both are valid backtracking structures.

## **Permutations vs Subsets vs Combination Sum**

||Subsets|Combination Sum|Permutations|
|---|---|---|---|
|Order matters?|No|No|Yes|
|Reuse elements?|No|Yes|No|
|Recursive index|`i + 1`|`i`|Starts at `0`|
|Track used?|No|No|Yes|
|Explore alternatives|Include/exclude|Choice loop|Choice loop|

## **Complexity**

Let $n$ be the number of input elements.

- **Time:** $O(n \cdot n!)$ because there are $n!$ permutations and copying each takes $O(n)$.
    
- **Auxiliary space:** $O(n)$ for the recursion stack, `curr` and `used`.
    
- **Output space:** $O(n \cdot n!)$.
    

## **General backtracking pattern**

1. Check whether the current state is a complete solution.
    
2. Iterate through available choices.
    
3. Make a choice.
    
4. Recurse.
    
5. Undo the choice.
    
6. Try the next choice.
    

**Key takeaway:** Backtracking explores a choice then restores the previous state. Pruning eliminates branches that cannot produce valid solutions. The loop or separate recursive calls determine how alternative branches are explored.