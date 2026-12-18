# Heaps

## 1. What is a Heap?

A **Heap** is a specialized binary tree used to efficiently access the minimum or maximum element.

There are two main types:

- **Min Heap:** The smallest element is at the root.
    
- **Max Heap:** The largest element is at the root.
    

Heaps are useful when we repeatedly need to retrieve the smallest or largest element without sorting an entire collection.

## 2. Binary Tree Fundamentals

A binary tree is a tree where each node can have at most two children:

- Left child    
- Right child
    

### Complete Binary Tree

A heap is typically implemented as a **complete binary tree**.

A complete binary tree has two properties:

1. Every level is completely filled except possibly the last.
    
2. The last level is filled from left to right without gaps.
    

This property allows heaps to be efficiently represented using arrays instead of individual tree nodes.

## 3. Heap Property

The heap property defines the ordering relationship between parents and children.

### Min Heap

Every parent must be smaller than or equal to its children.

```
          1
        /   \
       3     2
      / \   /
     7   5  4
```

- The smallest element is always at the root.
    
- Parent <= children.
    

### Max Heap

Every parent must be greater than or equal to its children.

```
          9
        /   \
       7     8
      / \   /
     3   5  4
```

- The largest element is always at the root.
    
- Parent >= children.
    

**Important:** A heap is NOT a fully sorted binary tree. The heap property only guarantees ordering between parents and their direct children. Siblings do not need to be sorted relative to each other.

## 4. Array Representation

Although heaps are visualized as binary trees, they are commonly implemented using arrays.

Example Min Heap:

```
          1
        /   \
       3     2
      / \   /
     7   5  4
```

Array representation:

```
[1, 3, 2, 7, 5, 4]
```

We store elements level by level, from left to right.

### Index Calculations

For a zero-indexed array, given a node at index `i`:

|Relationship|Formula|
|---|---|
|Parent|`Math.floor((i - 1) / 2)`|
|Left child|`2 * i + 1`|
|Right child|`2 * i + 2`|

These formulas allow us to navigate the tree without explicitly creating tree nodes.

## 5. Fundamental Heap Operations

### Peek

Returns the root without removing it.

- Min Heap: smallest element.
    
- Max Heap: largest element.
    

```
heap[0]
```

Time: $O(1)$

### Insert (Push)

1. Add the new element to the end of the array.
    
2. Compare it with its parent.
    
3. Swap if the heap property is violated.
    
4. Continue moving upwards until the heap property is restored.
    

This is called **Sift Up** (also known as Bubble Up).

Time: $O(\log n)$

### Remove Root (Pop)

1. Save the root value.
    
2. Move the last element to the root.
    
3. Remove the last array element.
    
4. Compare the new root with its children.
    
5. Swap with the appropriate child if necessary.
    
6. Continue moving down until the heap property is restored.
    

This is called **Sift Down** (also known as Bubble Down).

Time: $O(\log n)$

### Heapify

Converts an existing array into a valid heap.

Two approaches:

- Repeated insertion: $O(n \log n)$.
    
- Bottom-up heap construction: $O(n)$.
    

## 6. Min Heap vs Max Heap

|Property|Min Heap|Max Heap|
|---|---|---|
|Root|Smallest|Largest|
|Parent relationship|Parent <= children|Parent >= children|
|Peek|$O(1)$|$O(1)$|
|Insert|$O(\log n)$|$O(\log n)$|
|Remove root|$O(\log n)$|$O(\log n)$|
|Build heap|$O(n)$|$O(n)$|

The operations are identical. The only difference is the comparison direction.

## 7. Priority Queues

A **Priority Queue** is an abstract data type where elements are processed according to priority rather than insertion order.

For example, in an emergency room, critical patients should be attended to before minor cases regardless of arrival order.

A heap is one of the most common ways to implement a priority queue.

- Min Heap: smallest value has the highest priority.
    
- Max Heap: largest value has the highest priority.
    

A priority queue describes the behavior. A heap is a data structure commonly used to implement it.

## 8. When to Use Heaps

Look for problems involving repeated retrieval of the smallest or largest element.

|Problem pattern|Heap approach|
|---|---|
|Kth largest element|Min Heap of size k|
|Kth smallest element|Max Heap of size k|
|Continuously retrieve minimum|Min Heap|
|Continuously retrieve maximum|Max Heap|
|Merge k sorted lists|Min Heap|
|Top k frequent elements|Min Heap of size k|
|Task scheduling by priority|Priority Queue|
|Find median from a stream|Two Heaps|
|Find closest k points|Max Heap of size k|

## 9. Kth Largest Element in a Stream

**Key insight:** Use a Min Heap of size `k` to maintain the `k` largest elements seen so far.

Why a Min Heap?

The smallest element among the `k` largest elements is exactly the kth largest element overall.

Example:

```
k = 3
nums = [4, 5, 8, 2]
```

The three largest elements are:

```
[4, 5, 8]
```

The root of our Min Heap is `4`, which is the 3rd largest element.

When a new value arrives:

1. Insert it into the heap.
    
2. If the heap size exceeds `k`, remove the minimum.
    
3. Return the root.
    

This ensures that the heap always contains at most the `k` largest elements.

### Complexity

Let `k` be the heap size and `n` the number of initial elements.

|Operation|Complexity|
|---|---|
|Constructor|$O(n \log k)$|
|Add|$O(\log k)$|
|Space|$O(k)$|

**Important takeaway:**

Kth largest = root of a Min Heap containing the k largest elements.

---

## 10. Key Takeaways

- A heap is a complete binary tree that follows a specific ordering property.
    
- A Min Heap gives efficient access to the smallest element.
    
- A Max Heap gives efficient access to the largest element.
    
- Heaps are commonly represented using arrays.
    
- Parent and child positions can be calculated using array indexes.
    
- Sift Up restores the heap property after insertion.
    
- Sift Down restores the heap property after removing the root.
    
- Heapify builds a heap from an existing array.
    
- Priority queues are commonly implemented using heaps.
    
- Heaps are particularly useful for Top K problems and streaming data.
    

