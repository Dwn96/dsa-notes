

**LeetCode 130 | Medium | Graphs | Multi-Source BFS**

## Problem

Given an `m × n` board containing `'X'` and `'O'`, capture all regions of `'O'` that are completely surrounded by `'X'`.

A region is a group of horizontally or vertically connected `'O'` cells.

Captured regions must be replaced with `'X'` in-place.

## Key Insight

Instead of searching for surrounded regions directly, **find all regions that are NOT surrounded.**

An `'O'` cell is safe if:

- It touches the board's border.
    
- It is connected horizontally or vertically to another safe `'O'` cell.
    

Any `'O'` that cannot be reached from a border-connected `'O'` must be surrounded.

This reverses the original problem.

Rather than asking:

> Which regions should I capture?

We ask:

> Which regions must I preserve?

## Algorithm: Multi-Source BFS

### Step 1: Find all border-connected `'O'` cells

Traverse the board's borders:

- Top row
    
- Bottom row
    
- Left column
    
- Right column
    

Whenever we encounter an `'O'`:

1. Add its coordinates to the BFS queue.
    
2. Temporarily mark it as `'S'` (safe).
    

We mark it immediately to prevent duplicate visits.

### Step 2: Run BFS

Starting from all the border-connected cells:

1. Remove a cell from the queue.
    
2. Explore its four adjacent neighbours.
    
3. Check that each neighbour:
    
    - Is within the board boundaries.
        
    - Contains `'O'`.
        
4. Mark valid neighbours as `'S'`.
    
5. Add them to the queue.
    

When BFS finishes, every border-connected `'O'` has been marked as safe.

### Step 3: Restore and capture

Traverse the entire board:

|Current value|New value|Reason|
|---|---|---|
|`'O'`|`'X'`|Not reachable from the border, therefore surrounded|
|`'S'`|`'O'`|Safe region, preserve it|
|`'X'`|`'X'`|Already water/blocked|

## JavaScript Solution

```js
class Solution {
    /**
     * @param {character[][]} board
     * @return {void} Do not return anything, modify board in-place instead.
     */
    solve(board) {
        const rows = board.length
        const cols = board[0].length
        const queue = []

        const directions = [
            [1, 0],
            [-1, 0],
            [0, 1],
            [0, -1]
        ]

        // Find all border-connected O cells
        for(let r = 0; r < rows; r++) {
            for(let c = 0; c < cols; c++) {
                if(
                    r === 0 ||
                    r === rows - 1 ||
                    c === 0 ||
                    c === cols - 1
                ) {
                    if(board[r][c] === 'O') {
                        queue.push([r, c])
                        board[r][c] = 'S'
                    }
                }
            }
        }

        // BFS from all safe border cells
        let head = 0

        while(head < queue.length) {
            const [r, c] = queue[head++]

            for(const [dr, dc] of directions) {
                const nr = r + dr
                const nc = c + dc

                if(
                    nr >= 0 &&
                    nr < rows &&
                    nc >= 0 &&
                    nc < cols &&
                    board[nr][nc] === 'O'
                ) {
                    board[nr][nc] = 'S'
                    queue.push([nr, nc])
                }
            }
        }

        // Capture surrounded regions and restore safe regions
        for(let r = 0; r < rows; r++) {
            for(let c = 0; c < cols; c++) {
                if(board[r][c] === 'O') {
                    board[r][c] = 'X'
                } else if(board[r][c] === 'S') {
                    board[r][c] = 'O'
                }
            }
        }
    }
}
```

## Visual Walkthrough

Consider:

```
X X X X X
X O O X X
X X O X X
O X X X X
X X X X X
```

### 1. Identify border-connected cells

The bottom-left `'O'` touches the border.

Start BFS from that cell.

### 2. Explore connected neighbours

There are no other adjacent `'O'` cells, so BFS finishes immediately.

### 3. Capture remaining regions

The two interior regions are not connected to the border.

Result:

```
X X X X X
X X X X X
X X X X X
O X X X X
X X X X X
```

The bottom-left `'O'` survives because it touches the border.

## Complexity Analysis

Let:

- `m` = number of rows
    
- `n` = number of columns
    

**Time Complexity: $O(m × n)$**

We traverse the board to:

1. Find border cells.
    
2. Perform BFS.
    
3. Convert the final board.
    

Each cell is processed a constant number of times.

**Space Complexity: $O(m × n)$**

The BFS queue can hold up to every cell in the board in the worst case.

The board itself is modified in-place.

## Important Takeaways

1. **Reverse the problem:** Sometimes finding what must be preserved is easier than finding what must be eliminated.
    
2. **Multi-source BFS:** Start from multiple initial cells instead of a single source.
    
3. **Mark when enqueuing:** This prevents the same cell from entering the queue multiple times.
    
4. **Temporary marking:** We can use a placeholder character to preserve information while modifying the board in-place.
    
5. **Boundary conditions matter:** A region is only surrounded if none of its cells can reach the border.
    

## Pattern Recognition

When you encounter a problem involving enclosed regions or components with special boundary conditions, consider:

- Can I start from the boundary instead?
    
- Can I identify all cells that are reachable from the boundary?
    
- Can I classify everything remaining as enclosed?
    

This is the central trick behind Surrounded Regions.