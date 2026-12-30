## **Problem**

Design a data structure that supports:

- `addNum(num)`: Add an integer to the stream.    
- `findMedian()`: Return the median of all numbers received so far.
    

## **Approach: Two Heaps**

Maintain two heaps that divide the numbers into two halves.

1. **Max heap (**`maxHeap`**)**: Stores the smaller half of the numbers.    
2. **Min heap (**`minHeap`**)**: Stores the larger half of the numbers.
    

The roots of these heaps give us the two values needed to calculate the median.

## **Key invariants**

We must maintain two rules:

**1. Size invariant**

The max heap must either have the same number of elements as the min heap or exactly one more.

```js
maxHeap.size() === minHeap.size()

OR

maxHeap.size() === minHeap.size() + 1
```

**2. Ordering invariant**

Every element in the max heap must be less than or equal to every element in the min heap.

```js
maxHeap.front() <= minHeap.front()
```

## **Implementation**

```js
class MedianFinder {
    constructor() {
        this.maxHeap = new MaxPriorityQueue();
        this.minHeap = new MinPriorityQueue();
    }

    addNum(num) {
        // Add to the lower half first.
        this.maxHeap.enqueue(num);

        // Move the largest element of the lower half
        // into the upper half.
        this.minHeap.enqueue(this.maxHeap.dequeue());

        // Ensure the max heap is equal in size or
        // one element larger than the min heap.
        if (this.minHeap.size() > this.maxHeap.size()) {
            this.maxHeap.enqueue(this.minHeap.dequeue());
        }
    }

    findMedian() {
        // Odd number of elements.
        if (this.maxHeap.size() > this.minHeap.size()) {
            return this.maxHeap.front();
        }

        // Even number of elements.
        return (this.maxHeap.front() + this.minHeap.front()) / 2;
    }
}
```

## **How** `addNum()` **works**

We always follow the same three steps:

1. Insert the number into the max heap.    
2. Move the max heap's largest element into the min heap.    
3. If the min heap is now larger, move its smallest element back into the max heap.   

This automatically maintains both invariants.

## **Finding the median**

There are two possibilities:

|Condition|Median|
|---|---|
|Max heap has one extra element|`maxHeap.front()`|
|Both heaps have equal sizes|Average of both roots|

Why?

- For odd-sized streams, the max heap contains the middle element.    
- For even-sized streams, the two roots are the two middle elements.
    

## **Complexity analysis**

Let $n$ represent the number of elements in the stream.

|Operation|Complexity|
|---|---|
|`addNum()`|$O(\log n)$|
|`findMedian()`|$O(1)$|
|Space|$O(n)$|