## **1. What is a Trie?**

A **Trie**, also called a **Prefix Tree**, is a tree-like data structure used to store and search strings efficiently.

Instead of storing complete words independently, a Trie stores characters along paths. Words that share a common prefix also share the same path.

## **2. How a Trie works**

Each node contains:

1. **Children:** References to its child nodes, usually stored in a HashMap or an array.    
2. **isEnd:** A boolean indicating whether a complete word ends at that node.
    

Example implementation in JavaScript:

```js
class TrieNode {
    constructor() {
        this.children = {}
        this.isEnd = false
    }
}

class Trie {
    constructor() {
        this.root = new TrieNode()
    }
}
```

The root represents the beginning of all words. It does not contain a character itself.

## **3. Core operations**

### **Insert**

To insert a word:
1. Start at the root.    
2. Iterate through each character.    
3. If the character does not exist, create a new node.    
4. Move to the corresponding child.    
5. After processing the final character, mark the node as `isEnd = true`.
    

```js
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
```

**Key insight:** We only create nodes for characters that don't already exist. This allows words with shared prefixes to reuse existing nodes.

### **Search**

To search for a complete word:

1. Start at the root.    
2. Follow the child corresponding to each character.    
3. If a character doesn't exist, return `false`.    
4. After processing all characters, return `true` only if the final node has `isEnd = true`.
    

```js
search(word) {
    let curr = this.root

    for (const char of word) {
        if (!curr.children[char]) {
            return false
        }

        curr = curr.children[char]
    }

    return curr.isEnd
}
```

**Important:** Reaching the end of a path doesn't necessarily mean the word exists.

For example, if `car` is inserted, searching for `ca` should return `false` unless `ca` was also inserted.

### **StartsWith**

Checks whether any stored word starts with a given prefix.

```js
startsWith(prefix) {
    let curr = this.root

    for (const char of prefix) {
        if (!curr.children[char]) {
            return false
        }

        curr = curr.children[char]
    }

    return true
}
```

Unlike `search()`, we don't check `isEnd` because we're only interested in whether the prefix exists.

## **4. Time and Space Complexity**

Let \(L\) represent the length of the word or prefix.

| Operation  | Time Complexity |     |
| ---------- | --------------- | --- |
| Insert     | \(O(L)\)        |     |
| Search     | \(O(L)\)        |     |
| StartsWith | \(O(L)\)        |     |

**Space complexity:** 
$$
O(N \cdot L)
$$
in the worst case, where \(N\) is the number of inserted words and \(L\) is their average length.

Shared prefixes reduce the number of nodes required.

## **5. When should you use a Trie?**

Tries are particularly useful when working with strings and prefix-based searches.

Common applications:

- **Autocomplete:** Suggest words as a user types.    
- **Spell checking:** Check whether a word exists in a dictionary.    
- **Prefix searching:** Find all words starting with a given prefix.    
- **Word dictionaries:** Efficiently store and retrieve large collections of words.    
- **Word search problems:** Check whether a sequence of characters exists in a dictionary.
    

## **6. Trie vs HashSet**

|Feature|Trie|HashSet|
|---|---|---|
|Exact word lookup|\(O(L)\)|\(O(L)\) average for hashing|
|Prefix lookup|Efficient|Not efficient|
|Shared prefixes|Reuses nodes|Stores words independently|
|Memory|Can be higher due to node overhead|Usually simpler storage|

The main advantage of a Trie is **prefix-based searching**.

A HashSet can tell you whether `apple` exists. A Trie can efficiently help you find every word that starts with `app`.

## **7. Important things to remember**

- A Trie is a tree where edges represent characters.    
- Words sharing prefixes share nodes.    
- `isEnd` distinguishes complete words from intermediate prefixes.    
- The root represents an empty prefix.    
- Insert, search and prefix checking take \(O(L)\) time.    
- Tries are especially useful for autocomplete and dictionary problems.