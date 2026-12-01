
## **1. Problem**

Implement browser history with three operations:
- `visit(url)`: Visit a new URL.    
- `back(steps)`: Move backwards by up to `steps` pages.    
- `forward(steps)`: Move forwards by up to `steps` pages.    

An important constraint: visiting a new URL after going back must discard all forward history.

## **2. Approach: Doubly Linked List**

A doubly linked list is a natural fit because browser history requires bidirectional navigation.

Each node represents a visited page and maintains:

- `url`: The page URL.    
- `prev`: Reference to the previous page.    
- `next`: Reference to the next page.
    

We maintain a single pointer called `current` to track the active page.

### **Implementation**

```js
class Node {
    constructor(url) {
        this.url = url
        this.prev = null
        this.next = null
    }
}

class BrowserHistory {
    constructor(homepage) {
        this.current = new Node(homepage)
    }

    visit(url) {
        const newNode = new Node(url)

        newNode.prev = this.current
        this.current.next = newNode

        this.current = newNode
    }

    back(steps) {
        while (steps > 0 && this.current.prev) {
            this.current = this.current.prev
            steps--
        }

        return this.current.url
    }

    forward(steps) {
        while (steps > 0 && this.current.next) {
            this.current = this.current.next
            steps--
        }

        return this.current.url
    }
}
```

## **3. Understanding the operations**

### **Visit**

```js
visit(url) {
    const newNode = new Node(url)

    newNode.prev = this.current
    this.current.next = newNode

    this.current = newNode
}
```

Three things happen:

1. Create a new node.    
2. Establish the bidirectional relationship between the current node and the new node.    
3. Move `current` to the new node.    

**Important:** Overwriting `this.current.next` automatically disconnects any existing forward history.

### **Back**

```js
back(steps) {
    while (steps > 0 && this.current.prev) {
        this.current = this.current.prev
        steps--
    }

    return this.current.url
}
```

Move backwards until either:

- We've exhausted the requested steps.
    
- We've reached the beginning of history.
    

### **Forward**

```js
forward(steps) {
    while (steps > 0 && this.current.next) {
        this.current = this.current.next
        steps--
    }

    return this.current.url
}
```

Same logic as `back()`, except we follow the `next` reference.


## **4. Complexity Analysis**

Let `k` represent the number of nodes traversed.

|Operation|Time Complexity|
|---|---|
|Constructor|O(1)|
|Visit|O(1)|
|Back|O(k)|
|Forward|O(k)|
|Space|O(n)|

Unlike an array, a linked list cannot jump directly to a position. It must follow references one node at a time