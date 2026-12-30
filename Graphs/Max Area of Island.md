
**LeetCode 695 | Medium | Graphs | DFS**

## Problem

Given an `m x n` grid containing `0` (water) and `1` (land), return the maximum area of an island.

An island consists of horizontally or vertically connected land cells.

Return `0` if no island exists.

## Approach: DFS (Depth-First Search)

Similar to **Number of Islands**, we traverse the grid and use DFS to explore all connected land cells.

The difference is that instead of counting islands, we count the number of cells belonging to each island.

### Algorithm

1. Iterate through every cell in the grid.
    
2. When we encounter land (`1`), start DFS.
    
3. Mark the current cell as visited by changing it to `0`.
    
4. Recursively explore all four directions.
    
5. Return `1 +` the areas returned by the four recursive calls.
    
6. Compare the calculated area against the maximum area found so far.
    

### DFS Insight

The key is:

`return 1 + dfs(...) + dfs(...) + dfs(...) + dfs(...)`

- `1` counts the current land cell.
    
- Each recursive call contributes the area of connected land in that direction.
    
- Water and out-of-bounds cells return `0`.
    

Because visited cells are changed to `0`, we never count the same cell twice.

## JavaScript Solution

```js
/**
 * @param {number[][]} grid
 * @return {number}
 */
var maxAreaOfIsland = function(grid) {
    const rows = grid.length;
    const cols = grid[0].length;
    let maxArea = 0;

    function dfs(i, j) {
        // Out of bounds or water
        if (
            i < 0 || j < 0 ||
            i >= rows || j >= cols ||
            grid[i][j] === 0
        ) {
            return 0;
        }

        // Mark as visited
        grid[i][j] = 0;

        // Count current cell and connected land
        return 1 +
            dfs(i + 1, j) +
            dfs(i - 1, j) +
            dfs(i, j + 1) +
            dfs(i, j - 1);
    }

    for (let i = 0; i < rows; i++) {
        for (let j = 0; j < cols; j++) {
            if (grid[i][j] === 1) {
                const area = dfs(i, j);
                maxArea = Math.max(maxArea, area);
            }
        }
    }

    return maxArea;
};
```

## Complexity Analysis

Let:

- `m` = number of rows
    
- `n` = number of columns
    

**Time Complexity: $O(m \times n)$**

Every cell is visited at most once. Each DFS call explores four directions.

**Space Complexity: $O(m \times n)$**

In the worst case, the entire grid is one connected island. The recursive call stack can grow to $O(m \times n)$.

We modify the input grid directly, so no additional visited matrix is needed.

## Key Takeaways

- DFS can do more than just traverse connected components. It can aggregate information about them.
    
- Returning `1 +` the recursive calls allows us to calculate the size of a connected component.
    
- Mutating visited cells from `1` to `0` prevents revisiting them.
    
- `Math.max()` keeps track of the largest component encountered.
    
- The underlying traversal is identical to Number of Islands. Only what we do with the DFS result changes.
    

## Connection to Number of Islands

|Number of Islands|Max Area of Island|
|---|---|
|Counts connected components|Measures component sizes|
|DFS returns nothing|DFS returns area|
|Increment island counter|Update maximum area|
|Return total islands|Return maximum area|

**Core lesson:** Once you understand connected-component traversal, you can reuse DFS to solve problems that count, measure or aggregate information about connected components.