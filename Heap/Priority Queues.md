Max Priority Queue
```js


class MaxPriorityQueue {
    constructor() {
        this.heap = []
    }

    enqueue(val) {
        this.heap.push(val)
        this.heapifyUp(this.heap.length - 1)
    }

    dequeue() {
        if (this.isEmpty()) return null
        if (this.size() === 1) return this.heap.pop()

        const max = this.heap[0]

        this.heap[0] = this.heap.pop()
        this.heapifyDown(0)

        return max
    }

    front() {
        return this.isEmpty() ? null : this.heap[0]
    }

    size() {
        return this.heap.length
    }

    isEmpty() {
        return this.heap.length === 0
    }

    heapifyUp(i) {
        while (i > 0) {
            const parent = Math.floor((i - 1) / 2)

            if (this.heap[parent] >= this.heap[i]) break

            ;[this.heap[parent], this.heap[i]] =
                [this.heap[i], this.heap[parent]]

            i = parent
        }
    }

    heapifyDown(i) {
        const n = this.heap.length

        while (true) {
            let largest = i
            const left = 2 * i + 1
            const right = 2 * i + 2

            if (left < n && this.heap[left] > this.heap[largest]) {
                largest = left
            }

            if (right < n && this.heap[right] > this.heap[largest]) {
                largest = right
            }

            if (largest === i) break

            ;[this.heap[i], this.heap[largest]] =
                [this.heap[largest], this.heap[i]]

            i = largest
        }
    }
}




```

Min Priority Queue
```js

class MinPriorityQueue {
    constructor() {
        this.heap = []
    }

    enqueue(val) {
        this.heap.push(val)
        this.heapifyUp(this.heap.length - 1)
    }

    dequeue() {
        if (this.isEmpty()) return null
        if (this.size() === 1) return this.heap.pop()

        const min = this.heap[0]

        this.heap[0] = this.heap.pop()
        this.heapifyDown(0)

        return min
    }

    front() {
        return this.isEmpty() ? null : this.heap[0]
    }

    size() {
        return this.heap.length
    }

    isEmpty() {
        return this.heap.length === 0
    }

    heapifyUp(i) {
        while (i > 0) {
            const parent = Math.floor((i - 1) / 2)

            if (this.heap[parent] <= this.heap[i]) break

            ;[this.heap[parent], this.heap[i]] =
                [this.heap[i], this.heap[parent]]

            i = parent
        }
    }

    heapifyDown(i) {
        const n = this.heap.length

        while (true) {
            let smallest = i
            const left = 2 * i + 1
            const right = 2 * i + 2

            if (left < n && this.heap[left] < this.heap[smallest]) {
                smallest = left
            }

            if (right < n && this.heap[right] < this.heap[smallest]) {
                smallest = right
            }

            if (smallest === i) break

            ;[this.heap[i], this.heap[smallest]] =
                [this.heap[smallest], this.heap[i]]

            i = smallest
        }
    }
}


```