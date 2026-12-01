Builds up on [[Binary Search Tree]]
The **Lowest Common Ancestor** of two nodes `p` and `q` is the deepest node in the tree that has both `p` and `q` as descendants. A node can be a descendant of itself.
For example, given:

```
        3
       / \
      5   1
     / \ / \
    6  2 0  8
      / \
     7   4
```

- LCA(5, 1) = 3
    
- LCA(5, 4) = 5
    
- LCA(6, 4) = 5
    

Notice that the LCA of `5` and `4` is `5` itself because a node can be its own ancestor.

```js
var lowestCommonAncestor = function(root, p, q) {
    let curr = root;

    while(curr) {
        if(p.val < curr.val && q.val < curr.val) {
            curr = curr.left;
        }
        else if(p.val > curr.val && q.val > curr.val) {
            curr = curr.right;
        }
        else {
            return curr;
        }
    }
};

```

##  **Complexity**

- **Time:** O(h), where h is the height of the tree.
    
- **Space:** O(1), because we're using an iterative approach without recursion.    

For a balanced BST, time is O(log n). For a skewed BST, it can be O(n).
