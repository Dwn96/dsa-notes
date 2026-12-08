## **Problem**

Given an array of candidates (may contain duplicates) and a target, find all unique combinations that sum to the target.

- Each candidate can be used **at most once**.    
- Duplicate combinations are not allowed.
    

## **Approach: Backtracking**

Sort the candidates then use DFS to explore possible combinations.

Maintain:

- `start`: Index to begin choosing candidates.    
- `curr`: Current combination.    
- `remaining`: Sum still needed.    
- `res`: Valid combinations.
    

## **Solution**

```js
var combinationSum2 = function(candidates, target) {
    candidates.sort((a, b) => a - b)

    const res = []
    const curr = []

    function dfs(start, remaining) {
        if (remaining === 0) {
            res.push([...curr])
            return
        }

        for (let i = start; i < candidates.length; i++) {
            // Skip duplicates at the same recursion level
            if (i > start && candidates[i] === candidates[i - 1]) {
                continue
            }

            // Prune branches that exceed the target
            if (candidates[i] > remaining) {
                break
            }

            curr.push(candidates[i])
            dfs(i + 1, remaining - candidates[i])
            curr.pop()
        }
    }

    dfs(0, target)
    return res
};
```

## **Key Insights**

### **1. Sorting**

```js
candidates.sort((a, b) => a - b)
```

Sorting serves two purposes:

- Places duplicates next to each other so we can skip them.    
- Enables pruning when a candidate exceeds `remaining`.
    

### **2. Each element is used at most once**

```js
dfs(i + 1, remaining - candidates[i])
```

Moving to `i + 1` ensures we never reuse the same array element.

Unlike Combination Sum I, we don't recurse with `dfs(i, ...)`.

### **3. Avoiding duplicate combinations**

```js
if (i > start && candidates[i] === candidates[i - 1]) {
    continue
}
```

**Core insight:** At every recursion level, only explore the first occurrence of each distinct value.

Why?

- Choosing a value explores all possible combinations starting with that value.
    
- Choosing the same value again at the same level would repeat those combinations.
    
- Deeper recursion levels can still select duplicate values.
    

`i > start` ensures we skip duplicates at the current recursion level without preventing repeated values within a combination.

### **4. Pruning**

```
if (candidates[i] > remaining) {
    break
}
```

Since candidates are sorted, if the current candidate exceeds the remaining target, all subsequent candidates will too.

No reason to continue exploring.

### **5. Backtracking**

```js
curr.push(candidates[i])
dfs(i + 1, remaining - candidates[i])
curr.pop()
```

The standard backtracking pattern:

1. Make a choice.
    
2. Explore the resulting branch.
    
3. Undo the choice.
    

Always push a copy of `curr` into `res` because the original array continues changing during backtracking.

## **Complexity**

Let $n$ be the number of candidates.

- **Time:** $O(n \cdot 2^n)$ worst case.
    
- **Auxiliary space:** $O(n)$ for recursion and the current combination.
    
- **Output space:** Depends on the number and size of valid combinations.