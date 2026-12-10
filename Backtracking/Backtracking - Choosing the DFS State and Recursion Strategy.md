### Backtracking Index Guide: `start`, `i + 1`, `i` and `used`

Backtracking builds candidates step by step, explores a branch and undoes the last choice (`pop()` and reset state) to try the next option. Most classic array backtracking problems differ in how they control **which indices are available next**.

### 1. Core Mental Model

- **`start` boundary (the wall):** A lower-bound index passed into `dfs(nextStart)`. Indices strictly less than `nextStart` are off-limits for that branch. This prevents duplicate combinations that only differ in order (such as `[1, 2]` and `[2, 1]`).
    
- **`used` array (the sticky note):** A boolean array of length `nums.length` tracking elements already placed in the current path (`curr`). Used when **order matters** and you still need access to earlier indices on deeper levels.
    
- **Next index argument (`i + 1` vs `i` vs none):** Controls whether the next step moves past `i`, stays at `i` for reuse, or scans from `0` again.
    

### 2. Decision Matrix

|**Problem Type**|**Order Matters?**|**Reuse Same Element?**|**Loop Start**|**Next Recursion Call**|**State Tracker**|
|---|---|---|---|---|---|
|**Permutations**|Yes|No (each element once per path)|`0`|`dfs()`|`used[i]`|
|**Subsets / Combinations**|No|No (each element once per path)|`start`|`dfs(i + 1)`|`start` wall|
|**Combination Sum (unbounded)**|No|Yes (same element multiple times)|`start`|`dfs(i)`|`start` wall + remaining sum|

### 3. Pattern Breakdown and JavaScript Implementations

#### A. Permutations (No `start`, uses `used`)

Order is distinct (`[1, 2]` is not `[2, 1]`). On every recursive call, scan from index `0` to `nums.length - 1` and skip indices already marked `used[i] = true`.

JavaScript

```
/**
 * @param {number[]} nums
 * @return {number[][]}
 */
function permute(nums) {
    const res = [];
    const curr = [];
    const used = new Array(nums.length).fill(false);

    function dfs() {
        if (curr.length === nums.length) {
            res.push([...curr]);
            return;
        }

        for (let i = 0; i < nums.length; i++) {
            if (used[i]) continue;

            used[i] = true;
            curr.push(nums[i]);

            dfs();

            curr.pop();
            used[i] = false;
        }
    }

    dfs();
    return res;
}
```

- **Time complexity:** $O(n \cdot n!)$ because there are $n!$ permutations and copying `curr` takes up to $O(n)$.
    
- **Space complexity:** $O(n)$ for recursion depth, `curr` and `used` (excluding output).
    

#### B. Subsets and Combinations (Uses `start` and `i + 1`)

Order does not matter and each element at index `i` can appear at most once in a path. Start the loop at `start` and pass `i + 1` so future calls only consider elements after `i`.

JavaScript

```
/**
 * @param {number[]} nums
 * @return {number[][]}
 */
function subsets(nums) {
    const res = [];
    const curr = [];

    function dfs(start) {
        res.push([...curr]);

        for (let i = start; i < nums.length; i++) {
            curr.push(nums[i]);
            dfs(i + 1);
            curr.pop();
        }
    }

    dfs(0);
    return res;
}
```

- **Time complexity:** $O(n \cdot 2^n)$ for $2^n$ subsets and up to $O(n)$ copy work per subset.
    
- **Space complexity:** $O(n)$ recursion stack and `curr` buffer (excluding output).
    

#### C. Combination Sum with Reuse (Uses `start` and `i`)

Order does not matter, so `start` still blocks earlier indices to prevent duplicates. Because the same candidate can be picked repeatedly until the remaining target reaches `0` or drops below `0`, pass `i` into the next call.

JavaScript

```
/**
 * @param {number[]} candidates
 * @param {number} target
 * @return {number[][]}
 */
function combinationSum(candidates, target) {
    const res = [];
    const curr = [];

    function dfs(start, remaining) {
        if (remaining === 0) {
            res.push([...curr]);
            return;
        }
        if (remaining < 0) return;

        for (let i = start; i < candidates.length; i++) {
            curr.push(candidates[i]);
            dfs(i, remaining - candidates[i]);
            curr.pop();
        }
    }

    dfs(0, target);
    return res;
}
```

- **Why `i` instead of `i + 1`:** Passing `i` lets the next call pick `candidates[i]` again while keeping indices less than `i` blocked. Once the outer loop advances to `i + 1`, `candidates[i]` is no longer used in later branches.