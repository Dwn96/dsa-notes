## **Pattern: Trie + DFS + Backtracking**

### **Problem**

Given a 2D character board and a list of words, return all words that can be constructed by traversing horizontally or vertically adjacent cells.

Rules:

- Only horizontal and vertical movements are allowed.    
- A cell cannot be visited more than once in the same word.    
- Every word must be found in the board.    
- Return each word only once.
    

## **1. Core intuition**

A straightforward approach would be to run DFS separately for every word.

However, this repeats a lot of work because different words can share prefixes.

For example:

```
words = ["oath", "oak", "oat", "eat"]
```

The words `"oath"`, `"oak"` and `"oat"` all start with `"oa"`.

Instead of searching for each word independently, we:

1. Insert all words into a Trie.    
2. Start DFS from every board cell.    
3. Traverse the board and Trie simultaneously.    
4. Stop exploring whenever the current character sequence doesn't exist in the Trie.    

**The key optimization:** The Trie lets us prune DFS paths that cannot possibly produce a word.

## **2. Building the Trie**

Each Trie node contains:
- `children`: Maps characters to their corresponding Trie nodes.    
- `isEnd`: Indicates whether the current node represents the end of an inserted word.
    

```js
class TrieNode {
    constructor() {
        this.isEnd = false
        this.children = {}
    }
}

class Trie {
    constructor() {
        this.root = new TrieNode()
    }

    insert(word) {
        let curr = this.root

        for (const char of word) {
            if (!curr.children[char]) {
                curr.children[char] = new TrieNode()
            }

            curr = curr.children[char]
        }

        curr.isEnd = true
    }
}
```

For example, inserting:

```
["eat", "ear"]
```

Produces:

```
       root
        |
        e
        |
        a
       / \
      t   r
      *   *
```

`*` represents `isEnd = true`.

Notice that `"eat"` and `"ear"` share the prefix `"ea"`.

This is why a Trie is useful here: shared prefixes are stored once.

## **3. DFS + Trie traversal**

This is the heart of the problem.

We maintain four arguments:

```js
function dfs(r, c, node, path)
```

|Argument|Purpose|
|---|---|
|`r`|Current board row|
|`c`|Current board column|
|`node`|Current Trie node|
|`path`|Characters collected along the current path|

Think of `node` and `path` as two representations of the same progress:

- `node` tells us where we are in the Trie.    
- `path` tells us which word we've constructed.
    

### **Step 1: Check whether the character exists in the Trie**

```js
const char = board[r][c]
if (!node.children[char]) return
```

If the character isn't a child of the current Trie node, there's no point exploring further.

This is called **pruning**.

For example, if our current prefix is `"oa"` and the Trie has no child `"x"`, there's no reason to explore a neighboring `x`.

### **Step 2: Advance through the Trie**

```js
node = node.children[char]
path += char
```

We move to the corresponding Trie node and append the character to our current word.

Example:

|Visited character|`path`|
|---|---|
|`o`|`"o"`|
|`a`|`"oa"`|
|`t`|`"oat"`|
|`h`|`"oath"`|

Because strings are immutable in JavaScript, each recursive call gets its own updated string. We don't need to manually remove characters when backtracking.

### **Step 3: Check whether we've found a word**

```js
if (node.isEnd) {
    res.push(path)
    node.isEnd = false
}
```

If `isEnd` is true, we've reached the end of a word inserted into the Trie.

We add it to the result.

**Why set** `isEnd = false`**?**

The same word might be discovered through multiple valid paths on the board.

We only want each word once.

Setting `isEnd = false` prevents duplicate results.

Importantly, we're not deleting the Trie node.

Consider:

```js
words = ["eat", "eats"]
```

After finding `"eat"`, we still need to explore its children because `"eats"` might also exist on the board.

Finding a word does not mean we're done exploring that path.

## **4. Preventing cell reuse**

The problem says we cannot use the same cell more than once in a word.

We accomplish this by temporarily modifying the board.

```js
board[r][c] = '#'
```

This marks the current cell as visited.

When exploring neighboring cells, we skip any cell containing `#`.

```js
board[nr][nc] !== '#'
```

### **Why is this necessary?**

Imagine a path:

```
A → B → D → C
```

From `C`, we could move back to `A` if we hadn't marked it as visited.

That would violate the problem constraint.

### **Backtracking**

After exploring all four neighbors:

```js
board[r][c] = char
```

We restore the original character.

Why?

Because another DFS path might need to use that cell.

**Mental model:**

- Mark before exploring.    
- Explore all possible directions.    
- Restore after exploring.
    

The modification is temporary, not permanent.

## **5. Exploring neighboring cells**

We use direction offsets to represent the four possible movements.

```js
const directions = [
    [0, 1], //right
    [0, -1], //left
    [1, 0], // up
    [-1, 0] // down
]
```

Each pair represents:

\[ [dr, dc] \]

- `dr`: Change in row.    
- `dc`: Change in column.    

|Direction|`dr`|`dc`|
|---|---|---|
|Right|0|+1|
|Left|0|-1|
|Down|+1|0|
|Up|-1|0|

Remember that increasing the row moves down while increasing the column moves right.

We calculate the neighboring coordinates:

```
for (const [dr, dc] of directions) {
    const nr = r + dr
    const nc = c + dc
```

Then validate that the neighboring cell:

1. Is within the board boundaries.    
2. Hasn't already been visited.
    

```js
if (
    nr >= 0 && nr < rows &&
    nc >= 0 && nc < cols &&
    board[nr][nc] !== '#'
) {
    dfs(nr, nc, node, path)
}
```

Notice that we pass the updated `node` and `path` into the recursive call.

This is how we simultaneously traverse the board and the Trie.

## **6. Starting DFS from every cell**

A word can begin anywhere on the board.

Therefore, we need to try every cell as a starting point.

```js
for (let r = 0; r < rows; r++) {
    for (let c = 0; c < cols; c++) {
        dfs(r, c, this.trie.root, "")
    }
}
```

Every new search starts from:

- The Trie root.    
- An empty path.
    

Each starting cell gets an independent DFS exploration.

## **7. Complete solution**

```js

class TrieNode {
    constructor() {
        this.isEnd = false
        this.children = {}
    }
}

class Trie {
    constructor() {
        this.root = new TrieNode()
    }

    insert(word) {
        let curr = this.root

        for (const char of word) {
            if (!curr.children[char]) {
                curr.children[char] = new TrieNode()
            }

            curr = curr.children[char]
        }

        curr.isEnd = true
    }
}

class Solution {
    /**
     * @param {character[][]} board
     * @param {string[]} words
     * @return {string[]}
     */
    findWords(board, words) {
        const trie = new Trie()

        // Insert all words into Trie
        for (const word of words) {
            trie.insert(word)
        }

        const rows = board.length
        const cols = board[0].length
        const res = []

        function dfs(r, c, node, path) {
            const char = board[r][c]

            // Prune if character doesn't exist in Trie
            if (!node.children[char]) return

            // Advance through Trie and build current word
            node = node.children[char]
            path += char

            // Found a complete word
            if (node.isEnd) {
                res.push(path)
                node.isEnd = false
            }

            // Mark current cell as visited
            board[r][c] = '#'

            const directions = [
                [0, 1],
                [0, -1],
                [1, 0],
                [-1, 0]
            ]

            // Explore four neighboring cells
            for (const [dr, dc] of directions) {
                const nr = r + dr
                const nc = c + dc

                if (
                    nr >= 0 && nr < rows &&
                    nc >= 0 && nc < cols &&
                    board[nr][nc] !== '#'
                ) {
                    dfs(nr, nc, node, path)
                }
            }

            // Restore original character
            board[r][c] = char
        }

        // Start DFS from every board cell
        for (let r = 0; r < rows; r++) {
            for (let c = 0; c < cols; c++) {
                dfs(r, c, trie.root, "")
            }
        }

        return res
    }
}
```

## **Complexity analysis**

Let:

- \(M\) = number of rows
    
- \(N\) = number of columns
    
- \(L\) = maximum word length
    
- \(S\) = total number of characters across all words
    
- \(K\) = number of words found
    

### **Time complexity**

**1. Trie construction**

We insert every character from every word once.
\(O(S)\)

**2. DFS**
We start DFS from every cell, giving us $M \times N$ starting positions.
- First move: at most 4 directions.
- Subsequent moves: at most 3 directions because we cannot revisit the previous cell.
- Maximum path length: $L$.
Therefore:
$$
O(MN \cdot 4 \cdot 3^{L-1})
$$
The Trie prunes paths that don't match any valid prefix, so actual execution is often significantly faster.
Total time complexity:
$$
O(S + MN \cdot 4 \cdot 3^{L-1})
$$

### **Space complexity**

|Structure|Complexity|
|---|---|
|Trie|\(O(S)\)|
|DFS recursion stack|\(O(L)\)|
|Results|\(O(KL)\)|

- Trie stores at most \(S\) characters/nodes.
    
- DFS recursion can go at most \(L\) levels deep.
    
- Results store up to \(K\) words of maximum length \(L\).
    

**Auxiliary space (excluding output):**

\[ O(S + L) \]

**Total space (including output):**

\[ O(S + L + KL) \]

