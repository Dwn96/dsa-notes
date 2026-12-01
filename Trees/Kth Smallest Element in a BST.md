
**Pattern:** Binary Search Tree + Inorder Traversal

## **1. Core insight**

A Binary Search Tree (BST) has an ordering property:

- Left subtree contains smaller values.    
- Right subtree contains larger values.
    

An **inorder traversal** visits nodes in this order:

$Left \rightarrow Root \rightarrow Right$

This means inorder traversal of a BST produces values in **ascending sorted order**.

Therefore, the kth smallest element is simply the kth node visited during inorder traversal.

## **2. Example**

Consider the following BST:

```
        5
       / \
      3   7
     / \ / \
    2  4 6  8
```

Inorder traversal:

```
2 → 3 → 4 → 5 → 6 → 7 → 8
```

If `k = 3`, the answer is `4`.

Remember that the problem uses **1-based indexing**, whereas JavaScript arrays use 0-based indexing.

## **3. Optimized approach: Early termination**

We don't need to traverse the entire tree or store every value in an array.

Instead:

1. Traverse the left subtree.    
2. Increment a counter when visiting the current node.    
3. If the counter equals `k`, we've found our answer.    
4. Otherwise, continue into the right subtree.
    

```js
var kthSmallest = function(root, k) {
    let count = 0
    let result = null

    function inorder(node) {
        if (!node || result !== null) return

        inorder(node.left)

        count++

        if (count === k) {
            result = node.val
            return
        }

        inorder(node.right)
    }

    inorder(root)

    return result
};
```

### **Why does this work?**

The counter tracks the number of nodes visited in sorted order.

Because inorder traversal visits BST nodes in ascending order, the moment `count === k`, we know we've reached the kth smallest element.

The condition:

```js
if (!node || result !== null) return
```

prevents unnecessary traversal once the answer has been found.

## **4. Complexity analysis**

Let:

- \(n\) = total number of nodes    
- \(h\) = height of the tree    
- \(k\) = requested position    

|Complexity|Analysis|
|---|---|
|Time|\(O(h + k)\)|
|Space|\(O(h)\)|

Why \(O(h+k)\)?

We must first traverse down the tree to reach the leftmost nodes. This costs at most \(O(h)\).
Then we visit nodes in ascending order until we reach the kth node.