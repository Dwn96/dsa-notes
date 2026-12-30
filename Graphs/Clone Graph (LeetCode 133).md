

**Medium** | Graphs | DFS | HashMap

## **Problem**

Given a reference to a node in a connected undirected graph, return a deep copy of the graph.

Each node contains:

- `val`: An integer representing the node's value.
    
- `neighbors`: An array of references to its neighboring nodes.
    

The cloned graph must have the same structure as the original but contain entirely new node objects.

## **Approach: DFS + HashMap**

We use DFS to traverse the graph and a HashMap to keep track of cloned nodes.

The HashMap stores:

`originalNode → clonedNode`

This allows us to:

1. Check whether a node has already been cloned.
    
2. Reuse an existing clone instead of creating duplicates.
    
3. Prevent infinite recursion when encountering cycles.
    

### **Algorithm**

1. If the input node is `null`, return `null`.
    
2. Initialize an empty HashMap.
    
3. Define a recursive DFS function:
    
    - If the original node already exists in the map, return its clone.
        
    - Create a new node with the same value.
        
    - Store the original-to-clone mapping immediately.
        
    - Iterate through the original node's neighbors.
         
    - Recursively clone each neighbor and add the returned clone to the current clone's neighbors.
        
    - Return the cloned node.
        
    
4. Return the result of DFS starting from the input node.
    

## **JavaScript Solution**

```js
/**
 * // Definition for a Node.
 * function Node(val, neighbors) {
 *     this.val = val;
 *     this.neighbors = neighbors || [];
 * }
 */

/**
 * @param {Node} node
 * @return {Node}
 */
var cloneGraph = function(node) {
    if (!node) return null

    const map = new Map()

    const dfs = (node) => {
        // Return existing clone if already visited
        if (map.has(node)) {
            return map.get(node)
        }

        // Create a clone
        const clone = new Node(node.val)

        // Register clone before exploring neighbors
        map.set(node, clone)

        // Clone and connect all neighbors
        for (const neighbor of node.neighbors) {
            clone.neighbors.push(dfs(neighbor))
        }

        return clone
    }

    return dfs(node)
};
```

## **Key Concepts**

### **1. Why use a HashMap?**

Graphs can contain cycles and multiple paths leading to the same node.

Without tracking visited nodes, we could:

- Create multiple clones of the same original node.
    
- Enter infinite recursion when traversing cycles.
    

The HashMap guarantees that each original node is cloned exactly once.

### **2. Why use the original node as the Map key?**

We use:

```
map.set(node, clone)
```

Rather than:

```
map.set(node.val, clone)
```

Using the original node as the key tracks object identity directly. This ensures we distinguish actual node objects rather than relying on their values.

### **3. Why register the clone before traversing neighbors?**

```
const clone = new Node(node.val)
map.set(node, clone)
```

This is essential.

Consider a cycle:

`1 → 2 → 3 → 1`

When DFS reaches node 1 again from node 3, it checks the map and immediately returns the existing clone.

If we only registered node 1 after processing its neighbors, DFS would attempt to clone node 1 again, causing infinite recursion.

**Rule:** Create the clone and register it before exploring its neighbors.

### **4. Why push the result of DFS?**

```
clone.neighbors.push(dfs(neighbor))
```

DFS returns the cloned version of the neighbor.

We use that returned reference to establish connections between cloned nodes rather than accidentally connecting original nodes to cloned nodes.

## **Complexity Analysis**

Let:

- $V$ = number of vertices.
    
- $E$ = number of edges.
    

|Complexity|Cost|Explanation|
|---|---|---|
|Time|$O(V + E)$|Every node and adjacency list is processed once.|
|Auxiliary space|$O(V)$|HashMap and recursion stack.|
|Total space|$O(V + E)$|Includes the newly cloned graph.|