## Approach: DFS + Backtracking

Find whether a word exists in a 2D character grid by traversing horizontally or vertically adjacent cells.

Each cell can only be used once in a single path.

### Key Insight

Use DFS to explore possible paths. Instead of validating the current character inside DFS, validate the **next cell before making the recursive call**.

This avoids unnecessary recursive calls.

### Implementation

```js
var exist = function(board, word) {
    const rows = board.length
    const cols = board[0].length

    const directions = [
        [1, 0],
        [-1, 0],
        [0, 1],
        [0, -1]
    ]

    function dfs(r, c, i) {
        if(i === word.length - 1) return true

        const char = board[r][c]
        board[r][c] = '#'

        for(const [dr, dc] of directions) {
            const nr = r + dr
            const nc = c + dc

            if(
                nr >= 0 && nr < rows &&
                nc >= 0 && nc < cols &&
                board[nr][nc] !== '#' &&
                board[nr][nc] === word[i + 1]
            ) {
                if(dfs(nr, nc, i + 1)) {
                    board[r][c] = char
                    return true
                }
            }
        }

        board[r][c] = char
        return false
    }

    for(let r = 0; r < rows; r++) {
        for(let c = 0; c < cols; c++) {
            if(board[r][c] === word[0] && dfs(r, c, 0)) {
                return true
            }
        }
    }

    return false
};
```

## How DFS Works

DFS state: `(r, c, i)`

- `r, c`: Current board position.
    
- `i`: Index of the character we're currently matching.
    

1. **Starting position:** Only invoke DFS on cells matching `word[0]`.
    
2. **Base case:** If `i === word.length - 1`, the entire word has been matched.
    
3. **Mark visited:** Temporarily replace the current cell with `'#'`.
    
4. **Explore neighbours:** Check bounds, visited status and whether the neighbour matches `word[i + 1]`.
    
5. **Recurse:** Move to the matching neighbour and increment `i`.
    
6. **Backtrack:** Restore the original character.
    

## Important Insights

### 1. Validate before recursion

Instead of calling DFS on every neighbour and checking its validity inside DFS, filter candidates first:

```js
if(
    validBounds &&
    notVisited &&
    board[nr][nc] === word[i + 1]
) {
    dfs(nr, nc, i + 1)
}
```

This keeps DFS focused on exploring valid paths 

### 2. Starting cell optimization

```js
if(board[r][c] === word[0] && dfs(r, c, 0))
```

Only cells matching the first character can be valid starting positions.
e.g if the word is 'CAT', the only valid starting cells are the ones with C, right?

### 3. Backtracking

```js
const char = board[r][c]
board[r][c] = '#'

// Explore neighbours

board[r][c] = char
```

The visited marker prevents revisiting a cell within the current path. Restoring it allows other paths to use that cell.

### 4. Base case

```
if(i === word.length - 1) return true
```

We already matched the current character before entering DFS. Reaching the final character means the word is complete.

## Complexity Analysis

Let:

- $R$ = number of rows
    
- $C$ = number of columns
    
- $L$ = length of the word
    

**Time:** $O(RC \cdot 3^{L-1})$

- $RC$ possible starting cells.
    
- Up to 4 choices for the first move.
    
- At most 3 choices for subsequent moves because we cannot revisit the previous cell.
    

Simplified upper bound: $O(RC \cdot 3^L)$.

**Space:** $O(L)$ for the recursion stack.

The board is modified in place and restored during backtracking.

## Word Search I vs Word Search II

|Word Search I|Word Search II|
|---|---|
|One word|Multiple words|
|DFS + backtracking|Trie + DFS + backtracking|
|Track word index|Track Trie node|
|Match next character|Follow Trie children|
|Return boolean|Collect matching words|

**Takeaway:** A Trie is useful when searching for multiple words because it shares common prefixes. For a single word, ordinary DFS is sufficient.