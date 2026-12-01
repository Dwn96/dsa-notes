
## **1. Problem overview**

Given two arrays representing the preorder and inorder traversals of the same binary tree, reconstruct the original tree and return its root.

```
preorder = [3, 9, 20, 15, 7]
inorder  = [9, 3, 15, 20, 7]
```

The key insight is combining the information provided by both traversals.

- **Preorder:** Identifies the root of the next subtree to construct.    
- **Inorder:** Identifies where the left and right subtrees are split.    

Assumption: All node values are unique.

## **2. Understanding the approach**

### **Preorder: Root → Left → Right**

The first element is always the root of the current subtree.

```
[3, 9, 20, 15, 7]
 ^
 Root
```

Importantly, every subtree has its own root.

For example:

- `3` is the root of the entire tree.    
- `9` is the root of the left subtree.    
- `20` is the root of the right subtree.    
- `15` is the root of the left subtree of `20`.
    

This allows us to consume preorder sequentially using a single index.

### **Inorder: Left → Root → Right**

Inorder tells us how to divide the current subtree.

Given:
```
inorder = [9, 3, 15, 20, 7]
```

The root is `3`, so everything before it belongs to the left subtree and everything after it belongs to the right subtree.

```
[9]  3  [15, 20, 7]
```

We recursively apply the same logic to each partition.

## **3. Algorithm**

1. Build a hashmap containing each inorder value and its index.    
2. Initialize a `preorderIndex` at `0`.    
3. Create a recursive function that accepts `inorderStart` and `inorderEnd`.    
4. If `inorderStart > inorderEnd`, return `null`.    
5. Get the next preorder value. This becomes the root of the current subtree.    
6. Find its position in inorder using the hashmap.    
7. Recursively construct the left subtree.    
8. Recursively construct the right subtree.    
9. Return the root.
    

## **4. JavaScript implementation**

```js
var buildTree = function(preorder, inorder) {
    // Map each inorder value to its index
    const inorderMap = new Map()

    for (let i = 0; i < inorder.length; i++) {
        inorderMap.set(inorder[i], i)
    }

    let preorderIndex = 0

    function build(inorderStart, inorderEnd) {
        // No nodes in this subtree
        if (inorderStart > inorderEnd) {
            return null
        }

        // Next preorder value is the root of this subtree
        const rootVal = preorder[preorderIndex++]
        const root = new TreeNode(rootVal)

        // Find the root's position in inorder
        const mid = inorderMap.get(rootVal)

        // Everything before mid belongs to the left subtree
        root.left = build(inorderStart, mid - 1)

        // Everything after mid belongs to the right subtree
        root.right = build(mid + 1, inorderEnd)

        return root
    }

    return build(0, inorder.length - 1)
};
```

## **5. Understanding the recursive boundaries**

The initial call:
```
build(0, inorder.length - 1)
```

Defines the boundaries of the entire inorder array.

Each recursive call receives its own smaller boundaries.

For example:

```
inorder = [9, 3, 15, 20, 7]
```

When constructing the root `3`:

```
mid = 1
```

We split the array into:

```
Left:  [9]          → build(0, 0)
Right: [15, 20, 7]  → build(2, 4)
```

When constructing `20`:

```
mid = 3
```

We split again:

```
Left:  [15] → build(2, 2)
Right: [7]  → build(4, 4)
```

**Important:** The boundaries are function parameters because each recursive call needs to remember which portion of inorder it is responsible for constructing.

## **6. Why does preorderIndex work?**

This is arguably the most important insight in the problem.

Preorder visits nodes in this order:
```
Root → Left → Right
```

Therefore, we can consume preorder sequentially:
```
const rootVal = preorder[preorderIndex++]
```

Every recursive call consumes exactly one value to create the root of its subtree.

We don't need separate preorder boundaries for the left and right subtrees.

The recursive execution naturally consumes values in the correct order:

```
3 → 9 → 20 → 15 → 7
```

Think of `preorderIndex` as pointing to the root of the next subtree that needs to be constructed.

## **7. Complexity analysis**

Let `n` be the number of nodes.

|Operation|Complexity|
|---|---|
|Build hashmap|O(n)|
|Create tree nodes|O(n)|
|Hashmap lookup|O(1) average|
|Total time|**O(n)**|
|Auxiliary space|**O(n)**|

Space complexity comes from:

- Hashmap: O(n)
    
- Recursion stack: O(h), where `h` is tree height.
    

Worst case, a completely skewed tree has a recursion depth of O(n).