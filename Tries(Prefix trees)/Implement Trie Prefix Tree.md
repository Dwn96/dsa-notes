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
}

```

For example inserting the word cat will yield:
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