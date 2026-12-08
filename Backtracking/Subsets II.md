## **Problem**

Given an array that may contain duplicates, return all possible subsets without producing duplicate subsets.

Example:

```
Input: [1, 2, 2]

Output:
[
  [],
  [1],
  [2],
  [1, 2],
  [2, 2],
  [1, 2, 2]
]
```

## **Approach: Backtracking + Duplicate Skipping**

### **1. Sort the array**

```
nums.sort((a, b) => a - b)
```

Sorting places duplicate values next to each other, making them easy to identify.

### **2. Add the current subset**

```
res.push([...curr])
```

Every point in the recursion tree represents a valid subset. Unlike Combination Sum, there is no target or stopping condition needed.

### **3. Skip duplicates at the same recursion level**

```
if(i > start && nums[i] === nums[i-1]) continue
```

This is the key insight.

- Skip duplicate values when they are alternative choices at the same recursion level.
    
- Allow duplicate values when they are selected at different recursion levels.
    

For example, with `[1, 2, 2]`:

- Picking the first `2` as the starting choice is valid.
    
- Picking the second `2` as an alternative starting choice would generate duplicate subsets, so skip it.
    
- After picking the first `2`, we can still pick the second `2` to produce `[2, 2]`.
    

**Why** `i > start`**?**

It ensures we only skip a duplicate if we've already considered the same value at the current recursion level.

If `i === start`, it's the first candidate at that level, so we allow it.

## **Code**

```js
var subsetsWithDup = function(nums) {
    nums.sort((a,b) => a-b)

    const res = []
    const curr = []

    function dfs(start) {
        res.push([...curr])

        for(let i = start; i < nums.length; i++) {
            if(i > start && nums[i] === nums[i-1]) continue

            curr.push(nums[i])
            dfs(i+1)
            curr.pop()
        }
    }

    dfs(0)

    return res
};
```

## **Complexity**

Let $n$ be the length of `nums`.

- **Time:** $O(n \cdot 2^n)$ because there can be up to $2^n$ subsets and copying each subset takes up to $O(n)$.
    
- **Space:** $O(n)$ auxiliary space for the recursion stack and current subset, excluding the output.