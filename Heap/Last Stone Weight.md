## **Approach: Max Heap**

Use a **Max Heap** because we repeatedly need to retrieve the two heaviest stones.

### **Algorithm**

1. Insert all stones into a Max Heap.
    
2. While the heap contains more than one stone:
    
    - Extract the two largest stones (`y` and `x`).
        
    - If `x === y`, both are destroyed.
        
    - Otherwise, insert `y - x` back into the heap.
        
    
3. Return the remaining stone or `0` if the heap is empty.
    

### **Implementation**

```
var lastStoneWeight = function(stones) {
    const heap = new MaxPriorityQueue()

    for (const stone of stones) {
        heap.enqueue(stone)
    }

    while (heap.size() > 1) {
        const y = heap.dequeue()
        const x = heap.dequeue()

        if (x !== y) {
            heap.enqueue(y - x)
        }
    }

    return heap.size() === 0 ? 0 : heap.dequeue()
};
```

### **Key insight**

We don't need to sort the stones after every smash.

A Max Heap maintains the largest element at the root, allowing us to efficiently retrieve the two heaviest stones.

### **Complexity**

Let $n$ be the number of stones.

- **Time:** $O(n \log n)$
    
    - Insert all stones: $O(n \log n)$
        
    - At most $n-1$ smash operations, each involving up to 2 removals and 1 insertion: $O(\log n)$.
        
    
- **Space:** $O(n)$ for the heap.
    

### **Heap API (LeetCode)**

|Method|Purpose|
|---|---|
|`enqueue(val)`|Insert element|
|`dequeue()`|Remove and return highest-priority element|
|`front()`|Peek at highest-priority element|
|`size()`|Number of elements|
|`isEmpty()`|Check if empty|

**Pattern to remember:** When a problem repeatedly asks for the largest (or smallest) element, consider a Max Heap (or Min Heap) instead of repeatedly sorting an array.