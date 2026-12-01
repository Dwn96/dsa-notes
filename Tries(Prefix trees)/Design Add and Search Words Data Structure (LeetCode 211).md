## **Approach: Trie + DFS (Backtracking)**

### **Problem**

Implement a data structure that supports:

- `addWord(word)`: Add a word to the data structure.    
- `search(word)`: Search for a word where `.` can represent any single character.
    

Example:

```js
addWord("bad")
addWord("dad")
addWord("mad")

search("pad") // false
search("bad") // true
search(".ad") // true
search("b..") // true
```

## **Key insight**

A regular Trie search follows one path because every character specifies exactly which child to follow.

However, `.` introduces multiple possible paths.

- Normal character: Follow the matching child.
    
- Wildcard (`.`): Explore all immediate children.
    
- DFS: Recursively explore each possible path until a match is found or all paths fail.
    

## **Implementation**

### **TrieNode**

```js
class TrieNode {
    constructor() {
        this.isEnd = false
        this.children = {}
    }
}
```

Each node contains:

- `isEnd`: Whether this node marks the end of a complete word.    
- `children`: An object mapping characters to their corresponding TrieNodes.
    

### **WordDictionary**

```js
class WordDictionary {
    constructor() {
        this.root = new TrieNode()
    }

    addWord(word) {
        let curr = this.root

        for(const char of word) {
            if(!curr.children[char]) {
                curr.children[char] = new TrieNode()
            }

            curr = curr.children[char]
        }

        curr.isEnd = true
    }

    search(word) {
        function dfs(index, node) {
            // All characters have been processed
            if(index === word.length) {
                return node.isEnd
            }

            const char = word[index]

            // Wildcard: explore all possible children
            if(char === '.') {
                for(const child of Object.values(node.children)) {
                    if(dfs(index + 1, child)) {
                        return true
                    }
                }

                return false
            }

            // Normal character: follow the matching child
            if(!node.children[char]) return false

            return dfs(index + 1, node.children[char])
        }

        return dfs(0, this.root)
    }
}
```

## **Understanding the wildcard and DFS**

Consider searching for `.ad` after adding:

```
bad
dad
mad
```

At the root, `Object.values(node.children)` returns only the immediate children: `b`, `d` and `m`.

It does not return their descendants.

For each child, we recursively explore its own children.

For example:

1. `.`: Explore `b`, `d` and `m`.    
2. `a`: Follow the `a` child of each candidate.    
3. `d`: Follow the `d` child.    
4. End of word: Check `isEnd`.    

The first successful path returns `true`.

### **Important distinction**

`Object.values()` only retrieves immediate children.

Recursion is what allows us to traverse deeper levels of the Trie.

## **Complexity analysis**

Let:

- \(N\) = length of the search word.
    
- \(B\) = maximum number of children per node (26 for lowercase English letters).    

|Operation|Time complexity|
|---|---|
|`addWord()`|\(O(N)\)|
|`search()` best case|\(O(N)\)|
|`search()` worst case|\(O(B^N)\)|

**Space complexity:**

- Trie storage: \(O(S)\), where \(S\) is the total number of characters across inserted words (worst case).    
- DFS recursion stack: \(O(N)\).