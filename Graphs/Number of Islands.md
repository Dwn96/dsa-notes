
## Problem

Given a 2D grid containing:

- `"1"` representing land
    
- `"0"` representing water
    

Count the number of islands.

An island is a group of horizontally or vertically connected land cells. Diagonal connections do not count.

## Approach: DFS (Depth First Search)

Treat every cell as a graph node. Each cell has up to four neighbours:

- Up: `(r - 1, c)`
    
- Down: `(r + 1, c)`
    
- Left: `(r, c - 1)`
    
- Right: `(r, c + 1)`
    

The goal is to count the number of connected components containing land.

### Intuition

We use two levels of traversal:

**1. Outer loop**

- Iterate through every cell in the grid.
    
- Skip water cells (`"0"`).
    
- When we encounter land (`"1"`), we've discovered a new island.
    
- Increment the island count.
    
- Launch DFS from that cell.
    

**2. DFS**

- Visit the current land cell.
    
- Mark it as visited by changing it to `"0"`.
    
- Recursively explore all four neighbours.
    
- Stop exploring a particular branch when we encounter water, an already visited cell or an out-of-bounds position.
    

DFS eventually consumes every land cell connected to the starting cell.

When DFS finishes, the outer loop resumes searching for another unvisited land cell.

### Why this works

Every DFS invocation from the outer loop explores exactly one connected component.

By marking visited land cells as water, we ensure that:

- We never explore the same cell twice.
    
- We never count the same island twice.
    
- Every new land cell encountered by the outer loop belongs to a previously unexplored island.
    

**One new discovery = one island = one increment.**

## JavaScript Solution

```js
class Solution {
    numIslands(grid) {
        let islands = 0

        const rows = grid.length
        const cols = grid[0].length

        const dfs = (r, c) => {
            // Base case: out of bounds or water
            if (
                r < 0 ||
                c < 0 ||
                r >= rows ||
                c >= cols ||
                grid[r][c] === "0"
            ) {
                return
            }

            // Mark current cell as visited
            grid[r][c] = "0"

            // Explore all four directions
            dfs(r + 1, c) // Down
            dfs(r - 1, c) // Up
            dfs(r, c + 1) // Right
            dfs(r, c - 1) // Left
        }

        // Discover islands
        for (let r = 0; r < rows; r++) {
            for (let c = 0; c < cols; c++) {
                if (grid[r][c] === "1") {
                    islands++
                    dfs(r, c)
                }
            }
        }

        return islands
    }
}
```

## Complexity Analysis

Let:

- $m$ = number of rows    
- $n$ = number of columns    

**Time Complexity: $O(m \times n)$**

Every cell is visited at most once. Each DFS invocation examines four directions.

**Space Complexity: $O(m \times n)$**

In the worst case, the entire grid is land. The recursive call stack can grow to $O(m \times n)$.

We modify the input grid directly, so no additional visited matrix is needed.

## Important Concepts

### 1. Connected Components

A connected component is a group of nodes where every node is reachable from every other node in that group.

In this problem, each connected component of land represents one island.

### 2. DFS

Depth First Search explores one path as deeply as possible before returning and exploring other paths.

### 3. Visited Tracking

We mark visited cells by changing `"1"` to `"0"`.

This prevents:

- Infinite recursion caused by cycles.
    
- Repeated exploration of cells.
    
- Counting the same island multiple times.
    

### 4. DFS vs Backtracking

Both use recursive exploration and stopping conditions.

The key difference:

- Backtracking often undoes choices when returning.
    
- Graph DFS usually keeps visited nodes marked to avoid revisiting them.
    

In this problem, we permanently mark visited cells because we don't need to explore them again.

## Key Takeaway

Number of Islands is a connected-components problem solved using DFS.

The outer loop discovers new components while DFS explores and consumes every node belonging to the current component.

**Recognize this pattern: When asked to count separate groups of connected nodes, think DFS or BFS.**