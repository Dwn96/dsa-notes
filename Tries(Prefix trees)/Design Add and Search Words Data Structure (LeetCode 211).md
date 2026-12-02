## **Approach: Trie + DFS + Backtracking**

### **Problem**

Implement a data structure that supports:

- `addWord(word)`: Add a word to the Trie.    
- `search(word)`: Search for a word where `.` represents any single character.
    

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

## **1. Key insight**

A regular Trie search follows one path because each character tells us exactly which child to follow.

However, `.` introduces uncertainty because it can match any available child.

This changes the search from following one path to potentially exploring multiple paths.

|Character|Action|
|---|---|
|Normal character|Follow the matching child|
|`.`|Explore every immediate child|
|End of search word|Check `isEnd`|

We use DFS to explore these possibilities.

## **2. Trie structure**

Each TrieNode contains:

```js
class TrieNode {
    constructor() {
        this.isEnd = false
        this.children = {}
    }
}
```

- `children`: An object mapping characters to their corresponding TrieNodes.
    
- `isEnd`: Indicates whether this node marks the end of a complete word.
    

For example, inserting `"cat"` produces:

```js
root = {
    isEnd: false,
    children: {
        c: {
            isEnd: false,
            children: {
                a: {
                    isEnd: false,
                    children: {
                        t: {
                            isEnd: true,
                            children: {}
                        }
                    }
                }
            }
        }
    }
}
```

**Important:** Every node has its own `children` object containing only its immediate children.

For example:

```js
Object.values(root.children) // [c]
Object.values(c.children)    // [a]
Object.values(a.children)    // [t]
```

`Object.values()` does not recursively traverse the Trie. Recursion moves us to a different node whose children we then inspect.

## **3. Implementation**

```js
class TrieNode {
    constructor() {
        this.isEnd = false
        this.children = {}
    }
}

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

            // Wildcard: explore every immediate child
            if(char === '.') {
                for(const child of Object.values(node.children)) {
                    if(dfs(index + 1, child)) {
                        return true
                    }
                }

                return false
            }

            // Normal character: follow one specific child
            if(!node.children[char]) return false

            return dfs(index + 1, node.children[char])
        }

        return dfs(0, this.root)
    }
}
```

## **4. Understanding wildcard branching**

Consider these inserted words:

```js
addWord("cat")
addWord("car")
addWord("dog")
addWord("dot")
```

The Trie has this structure:

```js
          root
         /    \
        c      d
        |      |
        a      o
       / \    / \
      t   r  g   t
```

Now search for:

```
search("...")
```

At the root:

```js
Object.values(root.children)
```

Returns:

```js
[c, d]
```

There are two possible paths.

The loop explores both:

```js
for(const child of Object.values(node.children)) {
    if(dfs(index + 1, child)) {
        return true
    }
}

return false
```

When DFS moves to `c`, it examines `c.children`.

When DFS moves to `d`, it examines `d.children`.

**The important distinction:**

- `Object.values()` retrieves the immediate children of the current node.
    
- Recursion moves to each child and explores its own children.
    
- The loop handles however many immediate children exist.
    

A node can have zero, one or many children. We don't know how many children a node has beforehand, which is why we need the loop.

## **5. How recursive calls work**

Consider searching for:

```js
search(".at")
```

Assume we've inserted `"cat"` and `"bat"`.

|Call|Current node|Character|Action|
|---|---|---|---|
|`dfs(0, root)`|root|`.`|Explore `c` and `b`|
|`dfs(1, c)`|c|`a`|Follow `a`|
|`dfs(2, a)`|a|`t`|Follow `t`|
|`dfs(3, t)`|t|End|Check `isEnd`|

The `c` branch succeeds, so we return `true` without needing to explore the `b` branch.

### **Why does** `return true` **propagate?**

```js
if(dfs(index + 1, child)) {
    return true
}
```

When a recursive call finds a valid word, it returns `true` to its caller.

That caller also returns `true` to its caller.

This continues until the original `search()` call receives `true`.

If a branch returns `false`, the loop continues and tries the next child.

## **6. Base case: Why check** `isEnd`**?**

```js
if(index === word.length) {
    return node.isEnd
}
```

Reaching a TrieNode doesn't necessarily mean we've found a complete word.

Suppose we've inserted:

```
addWord("badminton")
```

Searching for `"bad"` reaches a valid TrieNode but not the end of a complete word.

Therefore, `node.isEnd` distinguishes a valid prefix from a complete word.

## **7. Complexity analysis**

Let:

- \(N\) = length of the search word.
    
- \(B\) = maximum number of children per node (26 for lowercase English letters).
    

|Operation|Complexity|
|---|---|
|`addWord()`|\(O(N)\)|
|`search()` best case|\(O(N)\)|
|`search()` worst case|\(O(B^N)\)|
|DFS recursion space|\(O(N)\)|

The worst case occurs when the search contains many wildcards and the Trie has many possible branches at each level.

## **8. Key takeaways**

1. A Trie node can have zero, one or many children.    
2. `Object.values(node.children)` returns only the immediate children of the current node.    
3. Recursion moves us to a new node, allowing us to inspect deeper levels.    
4. Normal characters follow exactly one path.    
5. Wildcards explore every available child using a loop.    
6. The first successful branch returns `true` and short-circuits the remaining branches.    
7. `isEnd` distinguishes complete words from prefixes.
    

## **Mental model**

Think of a wildcard as a fork in the road.

- Normal character: Follow one specific road.
    
- Wildcard: Try every available road.
    
- DFS: Explore each road recursively.
    
- Return `true`: Stop as soon as one road leads to a complete word.
    
- Return `false`: All possible roads have failed.