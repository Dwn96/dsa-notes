
## 1. What is a Graph?

A **graph** is a non-linear data structure consisting of vertices (nodes) connected by edges.

Formally:

$$G = (V, E)$$

Where:

- $V$ represents the set of vertices.
    
- $E$ represents the set of edges connecting vertices.
    

For example, consider a network of cities connected by roads:

- Cities represent vertices.    
- Roads represent edges.    

Unlike trees, graphs don't necessarily have a root or parent-child relationships. A node can connect to multiple other nodes.

### Important terminology

|Term|Meaning|
|---|---|
|Vertex|An individual node in a graph|
|Edge|A connection between two vertices|
|Neighbor|A vertex directly connected to another vertex|
|Degree|Number of edges connected to a vertex in an undirected graph|
|Path|A sequence of vertices connected by edges|
|Cycle|A path that starts and ends at the same vertex|
|Connected component|A maximal set of vertices where every vertex is reachable from every other vertex|

## 2. Types of Graphs

### Undirected Graph

Edges have no direction. Connections are bidirectional.

If A connects to B, B also connects to A.

Example: Facebook friendships.

### Directed Graph (Digraph)

Edges have a direction.

If A points to B, it doesn't necessarily mean B points to A.

Example: Twitter follows.

### Weighted Graph

Edges have associated numerical values called weights.

Weights can represent:

- Distance    
- Cost    
- Travel time    

Example: A road network where edges represent distances between cities.

### Unweighted Graph

Edges simply indicate whether a connection exists. They don't carry numerical weights.

### Cyclic Graph

A graph containing at least one cycle.

### Acyclic Graph

A graph containing no cycles.

### Directed Acyclic Graph (DAG)

A directed graph that contains no cycles.

Common applications:

- Task scheduling    
- Dependency resolution    
- Build systems    
- Topological sorting
    

### Trees are special graphs

A tree is a connected, undirected and acyclic graph.

For a tree containing $V$ vertices:

$$E = V - 1$$

Unlike general graphs, trees have no cycles.

## 3. Graph Representations

There are two common ways to represent graphs in code.

### A. Adjacency List

An adjacency list stores each vertex alongside the vertices it connects to.

Example: An undirected graph.

```js
const graph = new Map([
    ['A', ['B', 'C']],
    ['B', ['A', 'D']],
    ['C', ['A', 'D']],
    ['D', ['B', 'C', 'E']],
    ['E', ['D']]
]);
```

Accessing neighbors:

```js
graph.get('A'); // ['B', 'C']
graph.get('D'); // ['B', 'C', 'E']
```

For undirected graphs, every edge must be represented in both directions.

For example, if A connects to B, both adjacency lists must reflect that connection.

**Advantages:**

- Memory efficient for sparse graphs.    
- Easy to iterate over a vertex's neighbors.    
- Commonly used in graph interview problems.
    

Space complexity:

$$O(V + E)$$

### B. Adjacency Matrix

An adjacency matrix represents connections using a 2D array.

```js
const graph = [
    [0, 1, 1, 0],
    [1, 0, 0, 1],
    [1, 0, 0, 1],
    [0, 1, 1, 0]
];
```

Each row and column represents a vertex.

A `1` means an edge exists. A `0` means no edge exists.

For example:

```js
graph[0][1] === 1; // A connects to B
```

For undirected graphs, the matrix is symmetric.

**Advantages:**

- Checking whether an edge exists takes constant time.    
- Useful for dense graphs.
    

Space complexity:

$$O(V^2)$$

### Adjacency List vs Adjacency Matrix

|Operation|Adjacency List|Adjacency Matrix|
|---|---|---|
|Space|$O(V + E)$|$O(V^2)$|
|Check if edge exists|$O(\text{degree}(v))$|$O(1)$|
|Iterate neighbors|$O(\text{degree}(v))$|$O(V)$|

**General rule:** Prefer adjacency lists for most interview problems, especially sparse graphs.

## 4. Graph Traversal

Graph traversal means visiting vertices in a graph systematically.

There are two fundamental traversal algorithms:

- Breadth-First Search (BFS)    
- Depth-First Search (DFS)
    

### A. Breadth-First Search (BFS)

BFS explores neighboring vertices before moving further away.

It uses a **Queue** (FIFO).

General implementation:

```js
function bfs(graph, start) {
    const visited = new Set([start]);
    const queue = [start];

    while (queue.length > 0) {
        const node = queue.shift();

        console.log(node);

        for (const neighbor of graph.get(node) || []) {
            if (!visited.has(neighbor)) {
                visited.add(neighbor);
                queue.push(neighbor);
            }
        }
    }
}
```

Important details:

1. Initialize a queue with the starting vertex.
    
2. Mark the starting vertex as visited.
    
3. Remove the next vertex from the queue.
    
4. Process its neighbors.
    
5. Add unvisited neighbors to the queue and mark them visited.
    
6. Continue until the queue is empty.
    

**Why mark nodes visited when adding them to the queue?**

To prevent the same vertex from being added multiple times through different paths.

BFS is particularly useful for:

- Finding shortest paths in unweighted graphs.
    
- Level-order traversal.
    
- Finding connected components.
    
- Exploring nodes by distance.
    

### B. Depth-First Search (DFS)

DFS explores as far as possible along one path before backtracking.

It uses a **Stack** (LIFO) or recursion.

Recursive implementation:

```js
function dfs(graph, node, visited = new Set()) {
    if (visited.has(node)) return;

    visited.add(node);

    console.log(node);

    for (const neighbor of graph.get(node) || []) {
        dfs(graph, neighbor, visited);
    }
}
```

Important details:

1. Start at a vertex.
    
2. Mark it as visited.
    
3. Process the vertex.
    
4. Recursively explore each unvisited neighbor.
    
5. Backtrack when there are no more unvisited neighbors.
    

DFS is particularly useful for:

- Connected components.
    
- Cycle detection.
    
- Path exploration.
    
- Backtracking problems.
    
- Topological sorting.
    

### BFS vs DFS

|Property|BFS|DFS|
|---|---|---|
|Data structure|Queue|Stack / Recursion|
|Exploration|Level by level|Deep before backtracking|
|Shortest unweighted path|Yes|Not guaranteed|
|Common applications|Shortest paths, levels|Cycles, components, backtracking|

### Graph traversal complexity

Using an adjacency list, both BFS and DFS have:

Time complexity:

$$O(V + E)$$

Space complexity:

$$O(V)$$

Each vertex is visited at most once and each edge is examined a constant number of times.

## 5. The Visited Set

One major difference between trees and general graphs is that graphs can contain cycles.

Consider:

```
A -- B
|    |
C -- D
```

Without tracking visited vertices, a traversal could repeatedly move between A, B, C and D.

We therefore maintain a `Set`:

```
const visited = new Set();
```

Before processing a neighbor:

```
if (!visited.has(neighbor)) {
    visited.add(neighbor);
    // Continue traversal
}
```

**Important:** Mark vertices as visited when discovering them, not after processing them. This prevents duplicate queue entries in BFS and repeated exploration in DFS.

## 6. Graphs vs Trees

|Property|Trees|General Graphs|
|---|---|---|
|Root|Usually has one|Not necessarily|
|Parent-child relationship|Yes|Not necessarily|
|Cycles|No|Possible|
|Multiple paths between nodes|No unique simple path|Possible|
|Connected|Yes|Not necessarily|
|Traversal|BFS / DFS|BFS / DFS|

Trees are special cases of graphs, so the traversal concepts we've already learned still apply.

The main additional concern when traversing general graphs is handling cycles and disconnected components.

## 7. Disconnected Graphs

A graph is connected if every vertex is reachable from every other vertex.

A disconnected graph contains multiple connected components.

Consider:

```
A -- B -- C

D -- E

F
```

There are three connected components:

- A, B, C
    
- D, E
    
- F
    

A BFS or DFS starting at A only visits A, B and C.

To traverse every vertex in a potentially disconnected graph, we iterate through all vertices and start a traversal whenever we encounter an unvisited vertex.

```js
function traverseAll(graph) {
    const visited = new Set();

    for (const node of graph.keys()) {
        if (!visited.has(node)) {
            dfs(graph, node, visited);
        }
    }
}
```

This pattern is particularly important for counting connected components.

## 8. Key Takeaways

1. A graph consists of vertices and edges.
    
2. Graphs can be directed, undirected, weighted, unweighted, cyclic or acyclic.
    
3. Trees are connected, undirected and acyclic graphs.
    
4. Adjacency lists are generally preferred for interview problems.
    
5. BFS uses a queue and explores level by level.
    
6. DFS uses a stack or recursion and explores deeply before backtracking.
    
7. A visited Set prevents repeated exploration and infinite loops.
    
8. A disconnected graph contains multiple connected components.
    
9. BFS and DFS both take $O(V + E)$ time with adjacency lists.
    

