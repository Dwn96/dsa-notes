
**LeetCode 286: Walls and Gates**
**Medium | Multi-Source BFS | Graphs**

## Problem

Given an `m × n` grid containing:

- `-1`: Water (impassable)
    
- `0`: Treasure chest
    
- `2147483647`: Empty land (INF)
    

Update every land cell with its shortest distance to the nearest treasure chest. Modify the grid in-place. Unreachable land remains `INF`.

## Approach: Multi-Source BFS

Instead of running BFS from every land cell, start BFS from **all treasure chests simultaneously**.

BFS explores level by level, guaranteeing that the first time we reach a land cell, we've found its shortest distance to a treasure.

### Algorithm

1. Iterate through the grid and add every treasure chest to the queue.
    
2. Start BFS with all treasure locations as initial sources.
    
3. For each dequeued cell, explore its four neighbors.
    
4. Skip neighbors that are out of bounds or aren't `INF`.
    
5. Set each valid neighbor's distance to the current cell's distance + 1.
    
6. Add the neighbor to the queue.
    
7. Continue until the queue is empty.
    

## JavaScript Solution

```js
/**
 * @param {number[][]} grid
 * @return {void}
 */
var islandsAndTreasure = function(grid) {
    const ROWS = grid.length
    const COLS = grid[0].length
    const queue = []

    // Add all treasure chests to the queue
    for(let r = 0; r < ROWS; r++) {
        for(let c = 0; c < COLS; c++) {
            if(grid[r][c] === 0) {
                queue.push([r, c])
            }
        }
    }

    const directions = [
        [0, 1],
        [0, -1],
        [1, 0],
        [-1, 0]
    ]

    let head = 0

    while(head < queue.length) {
        const [r, c] = queue[head++]

        for(const [dr, dc] of directions) {
            const nr = r + dr
            const nc = c + dc

            // Check boundaries
            if(nr < 0 || nr >= ROWS || nc < 0 || nc >= COLS) {
                continue
            }

            // Only visit unvisited land
            if(grid[nr][nc] !== 2147483647) {
                continue
            }

            // Assign distance and mark as visited
            grid[nr][nc] = grid[r][c] + 1

            queue.push([nr, nc])
        }
    }
};
```

## Key Insights

### 1. Multi-Source BFS

All treasure chests are starting points in the same BFS traversal.

This allows us to find the nearest treasure for every reachable land cell in a single traversal.

### 2. In-place visited tracking

We don't need a separate `visited` matrix.

```
if(grid[nr][nc] !== 2147483647) {
    continue
}
```

Once a land cell is visited, its value changes from `INF` to its calculated distance. This prevents revisiting it.

### 3. Distance propagation

```
grid[nr][nc] = grid[r][c] + 1
```

Every neighboring cell receives a distance one greater than the current cell.

BFS guarantees that the first assigned distance is the shortest possible distance.

### 4. Why 2147483647?

The problem uses the maximum signed 32-bit integer as `INF`.

$$2^{31}-1 = 2147483647$$

It represents land that hasn't been reached yet. JavaScript can represent this value exactly.

### 5. Unreachable land

Land cells that cannot reach any treasure are never visited and therefore retain their original `INF` value.

## Complexity Analysis

Let `m` be the number of rows and `n` the number of columns.

- **Time:** $O(mn)$ because every cell is visited at most once.
    
- **Space:** $O(mn)$ for the BFS queue in the worst case.
    

## Connection to Number of Islands

|Number of Islands|Islands and Treasure|
|---|---|
|DFS/BFS from unvisited land|BFS from all treasure chests|
|Find connected components|Find shortest distances|
|Mark visited land as water|Replace INF with distance|
|Count islands|Propagate distances|

## Pattern Recognition

**Multi-Source BFS:** Use when finding the shortest distance from every reachable node or cell to the nearest one of multiple starting points.

Other examples:

- Rotting Oranges
    
- 01 Matrix
    
- Nearest Exit
    
- Shortest distance to nearest source
    

**Key takeaway:** The BFS mechanics are unchanged. The main difference is that instead of starting from one node, we initialize the queue with every source node and expand outward simultaneously.