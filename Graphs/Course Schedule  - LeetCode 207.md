
**Difficulty:** Medium  
**Pattern:** Graphs, DFS, Cycle Detection  
**Related concept:** Directed Acyclic Graphs (DAGs)

## Problem

There are `numCourses` courses labeled from `0` to `numCourses - 1`.

You're given an array `prerequisites` where each pair `[a, b]` means you must complete course `b` before taking course `a`.

Return `true` if it's possible to finish all courses. Otherwise, return `false`.

## Key Insight

This is a **directed graph cycle detection problem**.

A course depends on another course. We can represent this dependency using a directed edge:

`Prerequisite → Course`

For example:

```
numCourses = 4
prerequisites = [[1, 0], [2, 1], [3, 2]]
```

Produces:

```
0 → 1 → 2 → 3
```

We can complete all courses because there are no circular dependencies.

However:

```
numCourses = 2
prerequisites = [[1, 0], [0, 1]]
```

Produces:

```
0 → 1
↑   |
└───┘
```

Neither course can be completed first.

**The key observation:**

- If the directed graph contains a cycle, return `false`.
    
- If the directed graph contains no cycles, return `true`.
    

A directed graph without cycles is called a **Directed Acyclic Graph (DAG)**.

## Approach: DFS with Two Sets

We use two sets to track the state of each node during DFS.

### 1. `visiting`

Contains nodes currently being explored in the active DFS path.

If we encounter a node that's already in `visiting`, we've found a cycle.

Why?

Because we've reached a node that we're still in the process of exploring. This means there's a path leading back to an earlier node.

### 2. `visited`

Contains nodes we've completely explored and confirmed to be safe.

If we encounter a node already in `visited`, we return `true` immediately.

Why?

We've already explored that node and all its descendants without finding a cycle. There's no reason to repeat that work.

This is essentially memoization.

## JavaScript Solution

```js
/**
 * @param {number} numCourses
 * @param {number[][]} prerequisites
 * @return {boolean}
 */
var canFinish = function(numCourses, prerequisites) {
    const graph = Array.from({ length: numCourses }, () => [])

    // Build adjacency list
    for (const [course, prerequisite] of prerequisites) {
        graph[prerequisite].push(course)
    }

    const visiting = new Set()
    const visited = new Set()

    function dfs(course) {
        // Encountered a node in the current DFS path
        if (visiting.has(course)) return false

        // Already explored this node and confirmed it's safe
        if (visited.has(course)) return true

        // Start exploring this node
        visiting.add(course)

        // Explore all neighbours
        for (const neighbor of graph[course]) {
            if (!dfs(neighbor)) return false
        }

        // Finished exploring this node
        visiting.delete(course)
        visited.add(course)

        return true
    }

    // Check every course, including independent components
    for (let course = 0; course < numCourses; course++) {
        if (!dfs(course)) return false
    }

    return true
};
```

## Understanding the DFS Lifecycle

Every node goes through the following lifecycle:

1. Add it to `visiting`.
    
2. Explore all its neighbours recursively.
    
3. Remove it from `visiting`.
    
4. Add it to `visited`.
    
5. Return `true`.
    

In code:

```js
visiting.add(course)

for (const neighbor of graph[course]) {
    if (!dfs(neighbor)) return false
}

visiting.delete(course)
visited.add(course)

return true
```

**Important:** A node only enters `visited` after all its neighbours have been explored successfully.

### Why do we need both sets?

Consider this graph:

```
    0
   / \
  1   2
   \ /
    3
```

DFS starts at `0`.

First traversal:

```
0 → 1 → 3
```

After exploring `3` and `1`, both are marked as `visited`.

We backtrack to `0` and explore `2`.

Second traversal:

```
0 → 2 → 3
```

We encounter `3` again.

However, `3` is already in `visited`, meaning we've completely explored it before.

We can safely return `true` without exploring it again.

This is why `visiting` and `visited` have different responsibilities:

|Set|Meaning|Encounter again|
|---|---|---|
|`visiting`|Currently exploring|Cycle detected|
|`visited`|Completely explored and safe|Return `true`|

## Important Implementation Details

### Why build the graph as `prerequisite → course`?

Given:

```
[1, 0]
```

We know course `0` must be completed before course `1`.

Therefore:

```
graph[0].push(1)
```

This creates:

```
0 → 1
```

The direction represents the order of progression.

Reversing all edges would also preserve cycle detection, but prerequisite-to-course is more natural and useful for topological sorting.

### Why iterate over every course?

```
for (let course = 0; course < numCourses; course++) {
    if (!dfs(course)) return false
}
```

Not every course necessarily belongs to the same connected component.

Some courses may be completely independent.

Starting DFS from every course ensures we inspect the entire graph, including disconnected components.

The `visited` set prevents unnecessary repeated exploration.

### Why return true when a node has no neighbours?

A course with no outgoing edges has no further dependencies to explore.

It is safe to complete, so DFS returns `true` and marks it as visited.

## Complexity Analysis

Let:

- `V` = number of courses
    
- `E` = number of prerequisite relationships
    

|Operation|Time Complexity|
|---|---|
|Build adjacency list|O(V + E)|
|DFS traversal|O(V + E)|
|Overall|O(V + E)|

**Time Complexity:** $O(V + E)$

Every vertex and edge is processed at most once.

**Space Complexity:** $O(V + E)$

- Adjacency list: $O(V + E)$
    
- `visiting` set: $O(V)$
    
- `visited` set: $O(V)$
    
- Recursive call stack: $O(V)$
    

## Key Takeaways

1. Course Schedule is a directed graph cycle detection problem.
    
2. A directed graph containing a cycle cannot be topologically sorted.
    
3. `visiting` tracks nodes in the current DFS path.
    
4. Encountering a node in `visiting` means we've found a cycle.
    
5. `visited` tracks nodes that have been completely explored and confirmed safe.
    
6. Encountering a node in `visited` means we can skip exploring it again.
    
7. Always check every node because a graph can contain disconnected components.
    
8. The `visited` set acts as memoization, avoiding redundant traversals.
    

## Connection to Other Problems

- **LeetCode 210: Course Schedule II**: Instead of determining whether courses can be completed, return a valid ordering of courses. This introduces topological sorting.
    
- **LeetCode 802: Find Eventual Safe States**: Uses DFS state tracking to identify nodes that cannot lead to a cycle.
    
- **LeetCode 1466: Reorder Routes to Make All Paths Lead to the City Zero**: Another graph traversal problem involving directed edges.
    

## Mental Model

Think of DFS as following a chain of dependencies.

- `visiting` means we're still following that chain.
    
- `visited` means we've completely verified that branch.
    
- Encountering something in `visiting` means we've looped back into our current chain.
    

**The fundamental trick: distinguish between a node we've seen before and a node we're currently exploring.**