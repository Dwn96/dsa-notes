## Problem

Design a class that continuously receives numbers and returns the kth largest element after each insertion.

## Core Insight

Use a **Min Heap of size** `**k**` to keep track of the `k` largest elements seen so far.

Why a Min Heap?

- We only care about the `k` largest elements.
    
- The Min Heap keeps the smallest of those elements at its root.
    
- That smallest element is the kth largest overall.
    

**Key invariant:** The heap never contains more than `k` elements. It always holds the `k` largest elements encountered so far (or fewer if fewer than `k` have been encountered).

## Algorithm

For every incoming number:

1. Insert it into the Min Heap.
    
2. If the heap size exceeds `k`, remove the minimum.
    
3. Return the root using `peek()`.
    

Removing the minimum ensures that smaller elements are discarded while the `k` largest are retained.

## Implementation

### Min Heap

A Min Heap is a complete binary tree where every parent is smaller than or equal to its children.

The root always contains the minimum element.

Array index calculations (zero-based):

- Parent: `Math.floor((i - 1) / 2)`
    
- Left child: `2 * i + 1`
    
- Right child: `2 * i + 2`
    

```js
class MinHeap {
    constructor() {
        this.heap = []
    }

    peek() {
        return this.heap[0]
    }

    insert(num) {
        this.heap.push(num)
        this.siftUp(this.heap.length - 1)
    }

    extractMin() {
        if(!this.heap.length) return null
        if(this.heap.length === 1) return this.heap.pop()

        const min = this.heap[0]
        this.heap[0] = this.heap.pop()
        this.siftDown(0)

        return min
    }

    siftUp(index) {
        while(index) {
            const parent = Math.floor((index - 1) / 2)

            if(this.heap[parent] <= this.heap[index]) break

            [this.heap[parent], this.heap[index]] =
                [this.heap[index], this.heap[parent]]

            index = parent
        }
    }

    siftDown(index) {
        const n = this.size()

        while(true) {
            let smallest = index
            const left = 2 * index + 1
            const right = 2 * index + 2

            if(left < n && this.heap[left] < this.heap[smallest]) {
                smallest = left
            }

            if(right < n && this.heap[right] < this.heap[smallest]) {
                smallest = right
            }

            if(smallest === index) break

            [this.heap[smallest], this.heap[index]] =
                [this.heap[index], this.heap[smallest]]

            index = smallest
        }
    }

    size() {
        return this.heap.length
    }
}
```

### KthLargest

```js
class KthLargest {
    constructor(k, nums) {
        this.heap = new MinHeap()
        this.k = k

        for(const num of nums) {
            this.add(num)
        }
    }

    add(val) {
        this.heap.insert(val)

        if(this.heap.size() > this.k) {
            this.heap.extractMin()
        }

        return this.heap.peek()
    }
}
```

## Example Walkthrough

Given:

```
k = 3
nums = [4, 5, 8, 2]
```

We want to maintain the three largest elements.

|Operation|Heap elements|Root|
|---|---|---|
|Insert 4|[4]|4|
|Insert 5|[4, 5]|4|
|Insert 8|[4, 5, 8]|4|
|Insert 2|[4, 5, 8]|4|

The `2` is inserted then immediately removed because the heap exceeds size `k`.

Now call:

```
add(10)
```

- Insert 10.
    
- Heap temporarily contains four elements.
    
- Extract minimum (4).
    
- The heap retains the three largest elements: 5, 8 and 10.
    
- Return 5.
    

The third largest element is now 5.

Note: The heap array is not necessarily sorted. The table shows its elements, not their guaranteed array order.

## Complexity Analysis

Let:

- `n` = number of initial elements.
    
- `k` = requested position.
    

|Operation|Time complexity|
|---|---|
|`peek()`|$O(1)$|
|`insert()`|$O(\log k)$|
|`extractMin()`|$O(\log k)$|
|`add()`|$O(\log k)$|
|Constructor|$O(n\log k)$|

**Space complexity:** $O(k)$

We only retain at most `k` elements.

## Important Takeaways

- A Min Heap of size `k` gives the kth largest element.
    
- A Max Heap of size `k` can be used to find the kth smallest element.
    
- We don't need to sort the entire input.
    
- The heap root is the minimum among the retained `k` largest elements.
    
- Reuse `add()` inside the constructor to ensure the size constraint is maintained during initialization.
    
- Duplicates count as separate elements.
    

## Pattern Recognition

When a problem asks for:

- kth largest or smallest element
    
- Top K elements
    
- Continuously maintaining the largest or smallest elements
    
- Finding elements by priority
    

Consider using a heap / priority queue.

**The central trick:** Maintain only the elements that matter instead of sorting or storing everything.

```js
// With a lib


const { MinPriorityQueue } = require('@datastructures-js/priority-queue')

class KthLargest {
    constructor(k, nums) {
        this.k = k
        this.pq = new MinPriorityQueue()

        for(const num of nums) {
            this.add(num)
        }
    }

    add(val) {
        this.pq.enqueue(val)

        if(this.pq.size() > this.k) {
            this.pq.dequeue()
        }

        return this.pq.front()
    }
}



```