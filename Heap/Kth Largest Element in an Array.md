
## **Approach: Min Heap of Size K**

**Key insight:** Maintain a min heap containing the K largest elements. The root is the smallest among those K elements, which means it is the Kth largest element overall.

### **Algorithm**

1. Create a min heap.    
2. Iterate through every element and insert it into the heap.    
3. If heap size exceeds `k`, remove the root (smallest element).    
4. Return the root.
    

### **Implementation**

```js
var findKthLargest = function(nums, k) {
    const pq = new MinPriorityQueue()

    for(const num of nums) {
        pq.enqueue(num)

        if(pq.size() > k) {
            pq.dequeue()
        }
    }

    return pq.front()
};
```

### **Walkthrough**

```
nums = [3, 2, 1, 5, 6, 4]
k = 2
```

|Element|Heap after processing|
|---|---|
|3|[3]|
|2|[2, 3]|
|1|[3, 5]|
|5|[3, 5]|
|6|[5, 6]|
|4|[5, 6]|

The final heap contains `[5, 6]`.

The root is `5`, which is the second largest element.

### **Complexity**

- **Time:** $O(n \log k)$    
- **Space:** $O(k)$