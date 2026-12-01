## **Concept**

Depth-First Search (DFS) is a tree traversal algorithm that explores a branch as deeply as possible before backtracking to explore other branches.

The general idea:

1. Start at the root.    
2. Move down the left subtree as deeply as possible.    
3. When you reach a node with no children, backtrack.    
4. Explore the next unexplored branch.    
5. Repeat until every node has been visited.
    

## **Example**

```
        1
       / \
      2   3
     / \
    4   5
```

Using preorder DFS (Root → Left → Right):

Traversal order: `1 → 2 → 4 → 5 → 3`

Step by step:

1. Visit `1`.    
2. Go left to `2`.    
3. Go left to `4`.    
4. `4` has no children. Backtrack to `2`.    
5. Explore the right child of `2`, which is `5`.    
6. `5` has no children. Backtrack to `1`.    
7. Explore the right child of `1`, which is `3`.    
8. Done.
    

## **Recursive Implementation**

```js
function dfs(node) {
    if (!node) return

    // Process current node
    console.log(node.val)

    dfs(node.left)
    dfs(node.right)
}
```

### **How recursion works**

- Each recursive call explores a child node.    
- When a node has no children, the base case (`if (!node)`) stops that branch.    
- The function returns to the previous call.    
- Execution continues with the next unexplored branch.    

This returning to previous calls is called **backtracking**.

## **DFS Traversal Variations**

DFS has three common traversal orders. They differ in when the current node is processed.

|Traversal|Processing order|
|---|---|
|Preorder|Root → Left → Right|
|Inorder|Left → Root → Right|
|Postorder|Left → Right → Root|

The recursive structure stays largely the same. Only the position of the processing logic changes.

## **Complexity**

For a binary tree with \(n\) nodes:

- **Time:** \(O(n)\), since every node is visited once.    
- **Space:** \(O(h)\), where \(h\) is the tree height due to the recursion stack.    

For a balanced tree, recursion space is \(O(\log n)\). For a completely skewed tree, it is \(O(n)\).

## **Key Takeaway**

DFS explores one branch fully before moving to another. Recursion naturally handles the backtracking by returning to previous function calls when a branch is exhausted.