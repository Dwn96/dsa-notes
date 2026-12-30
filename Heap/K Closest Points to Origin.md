## **Approach: Max Heap of Size K**

**Key insight:** Maintain a max heap containing the K closest points. The root is always the farthest point among those K candidates.

### **Algorithm**

1. Create a max heap using squared Euclidean distance as priority.
    
2. Iterate through every point and insert it into the heap.
    
3. If heap size exceeds `k`, remove the root (farthest point).
    
4. Return the remaining K points.
    

### **Distance calculation**

Euclidean distance:

$$d = \sqrt$$

We can omit the square root because squaring preserves the ordering of non-negative distances.

Use:

```
x ** 2 + y ** 2
```

### **Implementation**

```js
var kClosest = function(points, k) {
    const pq = new MaxPriorityQueue(
        point => point[0] ** 2 + point[1] ** 2
    )

    for(const point of points) {
        pq.enqueue(point)

        if(pq.size() > k) {
            pq.dequeue()
        }
    }

    return pq.toArray()
};
```

### **Complexity**

- **Time:** $O(n \log k)$
    
- **Space:** $O(k)$
    

### **Important takeaways**

- K smallest → Max heap of size K.
    
- K largest → Min heap of size K.
    
- K closest → Max heap of size K using distance as priority.
    
- The root should represent the worst candidate among the K elements we're keeping.
    
- Removing the root whenever size exceeds K ensures we retain only the best K candidates.