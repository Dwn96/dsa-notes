**LeetCode:** 124  
**Difficulty:** Hard  
**Topics:** Binary Trees, DFS, Recursion, Postorder Traversal

## **1. Problem summary**

Given a binary tree, find the maximum sum of any valid path.

A valid path:

- Can start and end at any nodes.    
- Must follow parent-child connections.    
- Cannot visit the same node more than once.    
- Must contain at least one node.    
- Does not have to pass through the root.
    

Example:

```
       -10
       /  \
      9    20
          /  \
         15   7
```

Maximum path:

```
15 -> 20 -> 7

Sum = 15 + 20 + 7 = 42
```

## **2. Core insight**

The key to this problem is understanding that **we calculate two different things at every node**:

1. The maximum path passing through the current node.    
2. The maximum path contribution we can return to its parent.    

These are not necessarily the same.

### **A. Maximum path through the current node**

We can use both left and right subtrees because the current node connects them.

\[ pathSum = leftGain + node.val + rightGain \]

Example:

```
       10
      /  \
     5    15
```

The maximum path through `10` is:

\[ 5 + 10 + 15 = 30 \]

We use this value to update our global maximum.

### **B. Maximum gain returned to the parent**

The parent can only extend one branch.

We cannot return a path containing both children because that would create a branching path.

Therefore:

\[ gain = node.val + max(leftGain, rightGain) \]

For the same example:

```
       10
      /  \
     5    15
```

We return:

\[ 10 + max(5, 15) = 25 \]

We return `25`, not `30`, because the parent can only extend one branch.

## **3. Why use Math.max(0, dfs(child))?**

```js
const leftGain = Math.max(0, dfs(node.left))
const rightGain = Math.max(0, dfs(node.right))
```

A negative child contribution would reduce our path sum.

We therefore treat negative contributions as zero.

Example:

```
       10
      /  \
    -5    15
```

Without ignoring the negative contribution:

\[ 10 + (-5) + 15 = 20 \]

By ignoring it:

\[ 10 + 0 + 15 = 25 \]

We get a better path by excluding the negative subtree.

**Important:** We ignore negative contributions, not necessarily negative nodes.

Consider:

```
       -10
       /  \
     -20  -30
```

The answer is `-10`, not `0`.

This is because the current node is always included in the path calculation.

## **4. Why postorder DFS?**

We use postorder traversal:

\[ Left \rightarrow Right \rightarrow Root \]

We need information from both children before calculating the current node's maximum gain.

The calculation depends on:

```js
const leftGain = Math.max(0, dfs(node.left))
const rightGain = Math.max(0, dfs(node.right))
```

Postorder ensures both recursive calls finish before we process the current node.

This is an example of **bottom-up recursion**:

1. Leaves calculate their contributions.    
2. Their parents use those contributions.    
3. Grandparents use their children's contributions.    
4. Eventually, the root is processed.
    

## **5. JavaScript solution**

```js
var maxPathSum = function(root) {
    let maxSum = -Infinity

    function dfs(node) {
        if (!node) return 0

        // Get the maximum contribution from each child
        const leftGain = Math.max(0, dfs(node.left))
        const rightGain = Math.max(0, dfs(node.right))

        // Maximum path passing through the current node
        const pathSum = node.val + leftGain + rightGain

        // Update the global maximum
        maxSum = Math.max(maxSum, pathSum)

        // Return only one branch to the parent
        return node.val + Math.max(leftGain, rightGain)
    }

    dfs(root)

    return maxSum
};
```

## **6. Important implementation details**

|Code|Purpose|
|---|---|
|`maxSum = -Infinity`|Handles trees containing only negative values|
|`if (!node) return 0`|Empty child contributes nothing|
|`Math.max(0, dfs(node.left))`|Ignores negative child contributions|
|`node.val + leftGain + rightGain`|Calculates the complete path through current node|
|`Math.max(leftGain, rightGain)`|Selects one branch to return to parent|

### **Why initialize maxSum to -Infinity?**

We cannot initialize it to `0`.

A tree containing only negative values must still return a negative answer because an empty path is invalid.

Initializing to `-Infinity` ensures the first actual node updates the maximum.

## **7. Complexity analysis**

Let \(n\) be the number of nodes and \(h\) the height of the tree.

|Complexity|Value|Explanation|
|---|---|---|
|Time|\(O(n)\)|Every node is visited once|
|Space|\(O(h)\)|Recursive call stack|

- Balanced tree: \(O(\log n)\) auxiliary space.
    
- Skewed tree: \(O(n)\) auxiliary space.