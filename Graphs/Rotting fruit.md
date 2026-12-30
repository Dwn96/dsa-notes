# Rotting Fruit (LeetCode 994)

**Difficulty:** Medium  
**Pattern:** Multi-source BFS  
**Topics:** Graphs, BFS, Matrix Traversal

## Problem

Given an `m × n` grid:

- `0` = Empty cell
    
- `1` = Fresh fruit
    
- `2` = Rotten fruit
    

Every minute, fresh fruit adjacent horizontally or vertically to rotten fruit becomes rotten.

Return the minimum number of minutes until no fresh fruit remains. Return `-1` if some fresh fruit can never become rotten.

## Approach: Multi-source BFS

We use **Multi-source BFS** because infection spreads simultaneously from every initially rotten fruit.

Instead of running BFS independently from each rotten fruit, we add all initially rotten fruits to the queue.

### Algorithm

1. Traverse the entire grid:
    
    - Add every rotten fruit to the queue.
        
    - Count the total number of fresh fruits.
        
2. Start BFS.
    
3. Process the queue level by level:
    
    - Each level represents one minute.
        
    - Capture the current queue size before processing the level.
        
    - Process only those fruits that were rotten at the beginning of that minute.
        
4. For every fresh neighbouring fruit:
    
    - Change its value from `1` to `2`.
        
    - Decrement the fresh fruit count.
        
    - Add it to the queue.
        
5. Increment the minutes after processing each complete level.
    
6. If fresh fruits remain after BFS finishes, return `-1`. Otherwise, return the elapsed minutes.
    

## JavaScript Solution

```js
/**
 * @param {number[][]} grid
 * @return {number}
 */
var orangesRotting = function(grid) {
    const rows = grid.length
    const cols = grid[0].length

    const queue = []
    let fresh = 0
    let minutes = 0

    // Find all initially rotten oranges and count fresh ones
    for(let r = 0; r < rows; r++) {
        for(let c = 0; c < cols; c++) {
            if(grid[r][c] === 2) {
                queue.push([r, c])
            } else if(grid[r][c] === 1) {
                fresh++
            }
        }
    }

    const directions = [
        [0, 1],
        [0, -1],
        [1, 0],
        [-1, 0]
    ]

    // Multi-source BFS
    while(queue.length > 0 && fresh > 0) {
        const size = queue.length

        for(let i = 0; i < size; i++) {
            const [r, c] = queue.shift()

            for(const [dr, dc] of directions) {
                const nr = r + dr
                const nc = c + dc

                if(
                    nr >= 0 && nr < rows &&
                    nc >= 0 && nc < cols &&
                    grid[nr][nc] === 1
                ) {
                    grid[nr][nc] = 2
                    fresh--
                    queue.push([nr, nc])
                }
            }
        }

        minutes++
    }

    return fresh === 0 ? minutes : -1
};
```

## Understanding the Important Parts

### 1. Why multiple starting points?

All initially rotten fruits spread infection simultaneously.

Adding all of them to the queue ensures BFS expands from every starting point together.

### 2. Why capture `queue.length`?

```
const size = queue.length

for(let i = 0; i < size; i++) {
    // Process current level
}
```

This is the most important part of the solution.

Newly infected fruits are added to the queue, but they must not spread infection until the next minute.

Capturing the queue size ensures we only process fruits that were already rotten at the beginning of the current minute.

**Each complete BFS level = one minute.**

### 3. Why mark fruit rotten immediately?

```
grid[nr][nc] = 2
```

This prevents the same fruit from being added to the queue multiple times by different rotten neighbours.

It also means we don't need a separate visited matrix.

### 4. Why decrement `fresh`?

```
fresh--
```

We maintain a running count of fresh fruits rather than traversing the entire grid again after BFS.

When `fresh === 0`, all fruits have become rotten.

### 5. Why `fresh > 0` in the while condition?

```
while(queue.length > 0 && fresh > 0)
```

We stop as soon as all fresh fruits have become rotten. There's no reason to continue processing the queue.

If the queue becomes empty while fresh fruits remain, those fruits cannot be reached.

## Complexity Analysis

Let:

- `m` = number of rows
    
- `n` = number of columns
    

|Complexity|Cost|Explanation|
|---|---|---|
|Time|$O(m \times n)$|Every cell is visited at most once|
|Space|$O(m \times n)$|The queue can contain up to all cells|

## Key Takeaways

- **Multi-source BFS:** Add all starting points to the queue before beginning traversal.
    
- **Level-by-level BFS:** Capture `queue.length` to process one level at a time.
    
- **Time simulation:** Each BFS level represents one minute.
    
- **In-place visitation:** Change fresh fruit to rotten immediately to prevent duplicate visits.
    
- **Early termination:** Stop when no fresh fruit remains.
    
- **Unreachable cells:** If the queue empties while fresh fruit remains, return `-1`.
    

## Related Problems

- [LeetCode 286: Walls and Gates](https://leetcode.com/problems/walls-and-gates/)
    
- [LeetCode 994: Rotting Oranges](https://leetcode.com/problems/rotting-oranges/)
    
- [LeetCode 542: 01 Matrix](https://leetcode.com/problems/01-matrix/)
    

**Pattern recognition:** Whenever something spreads simultaneously from multiple starting points and you need the minimum time or distance, think Multi-source BFS.