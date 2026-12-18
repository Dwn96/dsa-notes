
## Core idea

Place exactly one queen in each row of an `n × n` chessboard such that no two queens attack each other.

Use **backtracking** to build the board row by row. Before placing a queen, check whether its column or either diagonal is already occupied.

## Approach

1. Start at row `0`.    
2. Try every column in the current row.    
3. Check whether the position is safe.    
4. If safe, place the queen and record its column and diagonals.    
5. Recurse to the next row.    
6. Backtrack by removing the queen and clearing its constraints.    
7. When `row === n`, all queens have been placed. Save the board.
    

## Constraint tracking

Use three Sets for constant-time conflict checks:

|Set|Tracks|Formula|
|---|---|---|
|`cols`|Occupied columns|`col`|
|`diag1`|Top-left to bottom-right diagonals|`row - col`|
|`diag2`|Top-right to bottom-left diagonals|`row + col`|

**Why the diagonal formulas?**

- Cells on the same `row - col` diagonal share the same difference.
    
- Cells on the same `row + col` diagonal share the same sum.
    

A position `(row, col)` is safe if none of these three Sets contains its corresponding value.

## Important observations

- **No row Set needed:** We place exactly one queen per row by advancing with `backtrack(row + 1)`. Horizontal conflicts are therefore impossible by construction.
    
- **Pruning:** Skip unsafe positions immediately instead of exploring invalid boards.
    
- **Independent rows:** Initialize the board using `Array.from({ length: n }, () => Array(n).fill('.'))` to ensure every row has its own array.
    
- **Save a snapshot:** Use `board.map(r => r.join(''))` when recording a solution. This prevents subsequent backtracking from modifying saved solutions.
    

## Backtracking template

```js
function backtrack(row) {
    if(row === n) {
        res.push(board.map(r => r.join('')))
        return
    }

    for(let col = 0; col < n; col++) {
        const d1 = row - col
        const d2 = row + col

        if(cols.has(col) || diag1.has(d1) || diag2.has(d2)) {
            continue
        }

        // Choose
        board[row][col] = 'Q'
        cols.add(col)
        diag1.add(d1)
        diag2.add(d2)

        // Explore
        backtrack(row + 1)

        // Undo
        board[row][col] = '.'
        cols.delete(col)
        diag1.delete(d1)
        diag2.delete(d2)
    }
}
```

## Complexity

- **Time:** $O(n!)$ search in the worst case, with additional work to construct and save solutions.
    
- **Auxiliary space:** $O(n^2)$ for the board, plus $O(n)$ for Sets and recursion.
    
- **Output space:** Depends on the number of valid solutions and the size of each board.
    

## Key takeaway

N-Queens demonstrates **constraint-based backtracking**.

Instead of generating every possible board and checking it afterward, maintain Sets of occupied positions and prune invalid choices before recursing.

The general pattern remains:

**Choose → Explore → Undo**

Related problems: Valid Sudoku, Word Search, Permutations and Combination Sum.