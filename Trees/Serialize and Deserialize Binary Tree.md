## **Approach: Preorder DFS**

The goal is to convert a binary tree into a string and later reconstruct the exact same tree from that string.

We use **preorder DFS (Root → Left → Right)** for both operations.

## **1. Serialization**

Convert the tree into a string by traversing it using preorder DFS.

- Record the current node's value.    
- Recursively serialize the left subtree.    
- Recursively serialize the right subtree.    
- Represent missing nodes (`null`) with `"N"`.
    

Example:

```
       1
      / \
     2   3
        / \
       4   5
```

Serialized result:

```
1,2,N,N,3,4,N,N,5,N,N
```

**Why record null nodes?**

Without null markers, we lose structural information.
For example, these two trees would produce the same sequence if we only recorded node values:

```
    1          1
   /            \
  2              2
```

Null markers preserve the exact position of missing children, allowing us to reconstruct the original tree.

## **2. Deserialization**

Reconstruct the tree by consuming the serialized values in preorder.

Maintain a shared `index` to track the next value to process.

For each recursive call:

1. Read the next value and increment `index`.    
2. If the value is `"N"`, return `null`.    
3. Otherwise, create a new tree node.    
4. Recursively construct its left subtree.    
5. Recursively construct its right subtree.    
6. Return the completed node.
    

```js
const values = data.split(',')
let index = 0

function dfs() {
    const val = values[index++]

    if (val === 'N') return null

    const node = new TreeNode(Number(val))

    node.left = dfs()
    node.right = dfs()

    return node
}
```

### **Important insight: Recursive contract**

Each `dfs()` call is responsible for constructing an entire subtree and returning its root node (or `null`).

```
node.left = dfs()
node.right = dfs()
```

- The first call constructs the entire left subtree.
    
- Once it finishes, execution resumes at the parent.
    
- The second call constructs the entire right subtree.
    
- Once both finish, the parent node is complete and gets returned.
    

**The shared index is important:** It moves forward through the serialized values and never resets during backtracking.

## **3. Complexity Analysis**

Let \(n\) be the number of nodes.

|Operation|Time|Space|
|---|---|---|
|Serialization|\(O(n)\)|\(O(n)\)|
|Deserialization|\(O(n)\)|\(O(n)\)|

- Both operations process every node and null position exactly once.
    
- Recursion stack space is \(O(h)\), where \(h\) is the tree height.
    
- The serialized representation requires \(O(n)\) space.
    

## **4. Key Takeaways**

- Preorder DFS makes serialization and reconstruction straightforward.
    
- Null markers are essential for preserving tree structure.
    
- Serialization records `Root → Left → Right`.
    
- Deserialization consumes values in the same order.
    
- Each recursive call constructs and returns an entire subtree.
    
- A shared index allows us to consume the serialized sequence without manually backtracking.

Full solution
```js
/**
 * Definition for a binary tree node.
 * function TreeNode(val) {
 *     this.val = val;
 *     this.left = this.right = null;
 * }
 */

var serialize = function(root) {
    const res = []

    function dfs(node) {
        // Record null nodes to preserve the tree structure
        if (!node) {
            res.push('N')
            return
        }

        // Preorder: Root -> Left -> Right
        res.push(node.val)

        dfs(node.left)
        dfs(node.right)
    }

    dfs(root)

    return res.join(',')
};

var deserialize = function(data) {
    const values = data.split(',')
    let index = 0

    function dfs() {
        // Consume the next serialized value
        const val = values[index++]

        // Null marker means there is no node here
        if (val === 'N') return null

        // Create the current node
        const node = new TreeNode(Number(val))

        // Reconstruct the left and right subtrees
        node.left = dfs()
        node.right = dfs()

        // Return the completed subtree
        return node
    }

    return dfs()
};

```