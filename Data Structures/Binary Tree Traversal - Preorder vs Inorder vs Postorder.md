Preorder, inorder and postorder are all  [[Depth First Search]]  traversal strategies.

The other major tree traversal approach is **Breadth-First Search (BFS)**, also called level-order traversal.

The traversal name tells you where the root is processed.

```
PREORDER:
Root → Left → Right

INORDER:
Left → Root → Right

POSTORDER:
Left → Right → Root
```

## **1. Visual example**

Consider the following binary tree:

```
          1
         / \
        2   3
       / \   \
      4   5   6
```

Each traversal visits exactly the same nodes but in a different order.

**Preorder: Root → Left → Right**

1 2 4 5 3 6

**Inorder: Left → Root → Right**

4 2 5 1 3 6

**Postorder: Left → Right → Root**

4 5 2 6 3 1


## **1. Preorder Traversal (Root → Left → Right)**
The root is processed before visiting either subtree.

**Order:**

1. Visit the current node.    
2. Traverse the left subtree.    
3. Traverse the right subtree.
    
### **Implementation**

```js
var preorderTraversal = function(root) {
    const result = []

    function dfs(node) {
        if (!node) return

        result.push(node.val)

        dfs(node.left)
        dfs(node.right)
    }

    dfs(root)
    return result
}
```

### **Use cases**

- **Tree serialization:** Useful when storing or reconstructing a tree. Preorder records the parent before its children.    
- **Copying/cloning trees:** Process a parent before creating its children.    
- **Directory traversal:** Process a directory before exploring its subdirectories.    
- **Prefix expressions:** Useful when representing mathematical expressions in prefix notation. 

### **Key insight**
Preorder is useful when you need to process a node before its children.

## **2. Inorder Traversal (Left → Root → Right)**

The current node is processed between its left and right subtrees.

**Order:**
1. Traverse the left subtree.    
2. Visit the current node.    
3. Traverse the right subtree.
### **Implementation**

```js
var inorderTraversal = function(root) {
    const result = []

    function dfs(node) {
        if (!node) return

        dfs(node.left)

        result.push(node.val)

        dfs(node.right)
    }

    dfs(root)
    return result
}
```

### **Use cases**

- **BST validation:** Inorder traversal of a valid Binary Search Tree produces values in strictly increasing order (assuming unique values).    
- **Finding the kth smallest element:** The kth visited node in an inorder traversal is the kth smallest value in a BST.    
- **Sorting:** Inorder traversal of a BST produces sorted values.    
- **Expression trees:** Useful for producing infix expressions.   

### **Key insight**

Inorder is particularly useful with Binary Search Trees because it exposes their sorted ordering.

For example:

```
        5
       / \
      3   7
     / \ / \
    2  4 6  8
```

Inorder result:

```
[2, 3, 4, 5, 6, 7, 8]
```

## **3. Postorder Traversal (Left → Right → Root)**

The current node is processed after both subtrees have been visited.

**Order:**

1. Traverse the left subtree.    
2. Traverse the right subtree.    
3. Visit the current node.
    

### **Implementation**

```js
var postorderTraversal = function(root) {
    const result = []

    function dfs(node) {
        if (!node) return

        dfs(node.left)
        dfs(node.right)

        result.push(node.val)
    }

    dfs(root)
    return result
}
```

### **Use cases**

- **Deleting trees:** Delete children before their parent to avoid leaving references to unprocessed subtrees.    
- **Calculating tree properties:** Calculate subtree heights or sizes before calculating the parent's value.    
- **Expression evaluation:** Evaluate operands before evaluating their parent operator.    
- **Dependency resolution:** Process dependencies before the components that depend on them.
    

### **Key insight**

Postorder is useful when processing a node requires the results of its children.
For example, calculating the height of a binary tree:

```js
var maxDepth = function(root) {
    if (!root) return 0

    const leftHeight = maxDepth(root.left)
    const rightHeight = maxDepth(root.right)

    return 1 + Math.max(leftHeight, rightHeight)
}
```

Notice that we calculate both subtree heights before calculating the current node's height. This is the fundamental idea behind postorder traversal.


### **Complexity**

All three traversals have the same complexity:

|Complexity|Value|Explanation|
|---|---|---|
|Time|\(O(n)\)|Every node is visited once|
|Space|\(O(h)\)|Recursive call stack|

Where:
- \(n\) = number of nodes.    
- \(h\) = height of the tree.    

For a balanced tree, recursion space is \(O(log n)\).
For a completely skewed tree, recursion space is \(O(n)\).
The result array itself requires \(O(n)\) space, but that is output storage rather than auxiliary traversal space.