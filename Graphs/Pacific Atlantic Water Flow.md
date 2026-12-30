 

**LeetCode 417 | Medium | Graphs | DFS | Reverse Graph Traversal**

## **Problem**

Given an `m × n` grid of heights, find all cells from which water can flow to both the Pacific and Atlantic oceans.

- Pacific borders: top and left edges.
    
- Atlantic borders: bottom and right edges.
    
- Water flows from a cell to an adjacent cell of equal or lower height.
    
- Movement is restricted to four directions.
    

## **Key insight: Reverse the traversal**

Instead of starting DFS from every cell and checking whether it can reach both oceans, start from the oceans and work backwards.

Normal water flow:

- Higher → Lower or Equal

Reverse DFS traversal:

- Lower → Higher or Equal

This allows us to discover every cell that can reach each ocean without repeating DFS from every cell.

We perform two independent DFS traversals:

1. **Pacific DFS:** Start from every cell on the top and left borders.
    
2. **Atlantic DFS:** Start from every cell on the bottom and right borders.
    

A cell that is visited by both traversals can reach both oceans.

## **Solution**

```js
/**
 * @param {number[][]} heights
 * @return {number[][]}
 */
var pacificAtlantic = function(heights) {
    const ROWS = heights.length
    const COLS = heights[0].length

    const pacific = Array.from(
        { length: ROWS },
        () => Array(COLS).fill(false)
    )

    const atlantic = Array.from(
        { length: ROWS },
        () => Array(COLS).fill(false)
    )

    const directions = [
        [0, 1],
        [0, -1],
        [1, 0],
        [-1, 0]
    ]

    function dfs(r, c, visited) {
        visited[r][c] = true

        for (const [dr, dc] of directions) {
            const nr = r + dr
            const nc = c + dc

            if (
                nr < 0 || nr >= ROWS ||
                nc < 0 || nc >= COLS ||
                visited[nr][nc] ||
                heights[nr][nc] < heights[r][c]
            ) {
                continue
            }

            dfs(nr, nc, visited)
        }
    }

    // Pacific: top and left borders
    for (let c = 0; c < COLS; c++) {
        dfs(0, c, pacific)
    }

    for (let r = 0; r < ROWS; r++) {
        dfs(r, 0, pacific)
    }

    // Atlantic: bottom and right borders
    for (let c = 0; c < COLS; c++) {
        dfs(ROWS - 1, c, atlantic)
    }

    for (let r = 0; r < ROWS; r++) {
        dfs(r, COLS - 1, atlantic)
    }

    // Find cells reachable by both oceans
    const result = []

    for (let r = 0; r < ROWS; r++) {
        for (let c = 0; c < COLS; c++) {
            if (pacific[r][c] && atlantic[r][c]) {
                result.push([r, c])
            }
        }
    }

    return result
}
```

## **How DFS works**

For each ocean:

1. Start DFS from every cell along its bordering edges.
    
2. Mark the current cell as visited.
    
3. Explore its four neighbors.
    
4. Skip neighbors that are out of bounds, already visited or lower than the current cell.
    
5. Recursively explore valid neighbors.
    

### **Important condition**

```
heights[nr][nc] < heights[r][c]
```

We skip lower neighboring cells because we're traversing backwards.

If our current cell has height `3`:

|Neighbor height|Can visit?|Reason|
|---|---|---|
|2|No|Would require water to flow uphill|
|3|Yes|Equal heights allow flow|
|5|Yes|Water can flow from 5 down to 3|

## **Complexity analysis**

Let `R` = number of rows and `C` = number of columns.

|Operation|Complexity|
|---|---|
|Pacific DFS|O(R × C)|
|Atlantic DFS|O(R × C)|
|Find intersection|O(R × C)|
|**Total time**|**O(R × C)**|
|**Space**|**O(R × C)**|

Each cell is visited at most once per ocean traversal. The two visited matrices each require O(R × C) space. Recursive DFS also uses up to O(R × C) call stack space.