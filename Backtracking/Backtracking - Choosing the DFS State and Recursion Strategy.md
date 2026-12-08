The distinction comes down to **whether your problem involves choosing from a progressively shrinking set of candidates or choosing from all available elements in any order.**

This is one of the most important patterns to recognize in backtracking.

There are two common approaches:

1. `dfs(start)` with a loop.
    
2. `dfs()` with a loop or individual recursive choices.
    

Let's break down when to use each.

## **1. Use** `dfs(start)` **when order doesn't matter**

This is common in **subsets and combinations**.

Think about it: if you've already picked an element, you don't want to go backwards and pick an earlier element again.

For example, with:

```
nums = [1, 2, 3]
```

If you've picked `1`, your next choices should be `2` or `3`.

If you've picked `2`, your next choices should only be `3`.

That's why we use:

```
function dfs(start) {
    for(let i = start; i < nums.length; i++) {
        curr.push(nums[i])
        dfs(i + 1)
        curr.pop()
    }
}
```

The `start` index controls which candidates are still available.

**Typical problems:**

|Problem|Recursive call|
|---|---|
|Subsets|`dfs(i + 1)`|
|Subsets II|`dfs(i + 1)`|
|Combination Sum|`dfs(i)`|
|Combination Sum II|`dfs(i + 1)`|

Notice that Combination Sum uses `dfs(i)` because you can reuse the same candidate. The others move forward because each element can only be used once.

## **2. Don't use** `start` **when order matters**

This is common in **permutations**.

Consider:

```
nums = [1, 2, 3]
```

Unlike subsets, `[1, 2]` and `[2, 1]` are different permutations.

If we used `dfs(i + 1)`, we'd prevent ourselves from going backwards and choosing previously skipped elements.

Instead, we need to consider every element at every recursion level, provided it hasn't already been used.

```
function dfs() {
    if(curr.length === nums.length) {
        res.push([...curr])
        return
    }

    for(let i = 0; i < nums.length; i++) {
        if(used[i]) continue

        used[i] = true
        curr.push(nums[i])

        dfs()

        curr.pop()
        used[i] = false
    }
}
```

Notice:

- We don't pass a `start` index.
    
- Every recursion level loops through the entire array.
    
- `used` prevents selecting an element twice in the same permutation.
    
- We restore `used[i]` during backtracking.
    

**Typical problems:**

|Problem|Approach|
|---|---|
|Permutations|`dfs()` + `used`|
|Permutations II|`dfs()` + `used` + duplicate skipping|

## **3. What about problems like Word Search?**

Some backtracking problems don't fit neatly into either category.

For example, Word Search:

```
dfs(row, col, index)
```

Here, we're exploring neighboring cells rather than choosing from a linear array.

We track visited cells to prevent revisiting a cell within the current path.

Other examples include:

- N-Queens: track occupied columns and diagonals.
    
- Word Search II: explore neighboring cells while traversing a Trie.
    

The arguments to `dfs` depend on what information is necessary to describe the current state.

## **4. A mental framework**

When approaching a backtracking problem, ask yourself:

**Question 1: Does order matter?**

- No: Usually use `dfs(start)` to avoid generating different orderings of the same combination.
    
- Yes: Usually consider all candidates at each level and track what's already used.
    

**Question 2: Can I reuse an element?**

- Yes: Recurse with `dfs(i)`.
    
- No: Recurse with `dfs(i + 1)` when using the start-index approach.
    

**Question 3: Are there duplicate values?**

- Yes: Sort and skip duplicate choices at the same recursion level.
    
- No: No duplicate-skipping logic needed.