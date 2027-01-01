

**Difficulty:** Medium  
**Pattern:** Graphs, DFS, Topological Sorting, Cycle Detection  
**Related:** [Course Schedule I (LeetCode 207)](https://leetcode.com/problems/course-schedule/)

## Problem

Given `numCourses` and an array of prerequisites, return a valid ordering of courses that allows you to finish all courses.

Each pair `[a, b]` means you must complete course `b` before taking course `a`.

If no valid ordering exists, return an empty array.

## Key Insight

This is a **Topological Sorting** problem.

Topological sorting is the process of arranging vertices in a directed graph such that for every directed edge `u → v`, vertex `u` appears before vertex `v`.

In our case:

`Prerequisite → Dependent Course`

For example:

```
numCourses = 4
prerequisites = [
    [1, 0],
    [2, 0],
    [3, 1],
    [3, 2]
]
```

Produces:

```
    0
   / \
  1   2
   \ /
    3
```

A valid ordering is:

```
[0, 1, 2, 3]
```

Another valid ordering is:

```
[0, 2, 1, 3]
```

Courses 1 and 2 are independent of each other, so their relative ordering doesn't matter.

**Important:** A directed graph has a valid topological ordering if and only if it contains no directed cycles.

This means we need both:

1. Cycle detection.
    
2. A way to produce a valid ordering.
    

## Approach: DFS + Postorder Traversal

We can reuse the same DFS cycle detection approach from Course Schedule I.

We maintain three things:

|Data structure|Purpose|
|---|---|
|`visiting`|Tracks nodes currently being explored|
|`visited`|Tracks nodes completely explored and confirmed safe|
|`order`|Stores the course ordering|

### 1. Build the adjacency list

For every prerequisite pair `[course, prerequisite]`, create an edge from the prerequisite to the course.

```
const graph = Array.from({ length: numCourses }, () => [])

for (const [course, prerequisite] of prerequisites) {
    graph[prerequisite].push(course)
}
```

This represents the direction in which courses can be taken:

`Prerequisite → Course`

### 2. Detect cycles

We use the same two-set technique from Course Schedule I.

```
if (visiting.has(course)) return false
if (visited.has(course)) return true
```

- If a course is already in `visiting`, we've encountered a node in the current DFS path. This indicates a cycle.
    
- If a course is already in `visited`, we've completely explored it and confirmed it is safe. We don't need to explore it again.
    

### 3. Build the ordering using postorder

This is the important difference from Course Schedule I.

We push a course into `order` **after exploring all its neighbours**.

```
visiting.add(course)

for (const neighbor of graph[course]) {
    if (!dfs(neighbor)) return false
}

visiting.delete(course)
visited.add(course)

order.push(course)
```

Why?

Because postorder places dependent courses into the temporary result before their prerequisites.

We then reverse the result to get the correct topological ordering.

## JavaScript Solution

```js
/**
 * @param {number} numCourses
 * @param {number[][]} prerequisites
 * @return {number[]}
 */
var findOrder = function(numCourses, prerequisites) {
    const graph = Array.from({ length: numCourses }, () => [])

    // Build adjacency list
    for (const [course, prerequisite] of prerequisites) {
        graph[prerequisite].push(course)
    }

    const order = []
    const visited = new Set()
    const visiting = new Set()

    function dfs(course) {
        // Cycle detected
        if (visiting.has(course)) return false

        // Already explored and confirmed safe
        if (visited.has(course)) return true

        // Start exploring
        visiting.add(course)

        // Explore neighbours
        for (const neighbor of graph[course]) {
            if (!dfs(neighbor)) return false
        }

        // Finished exploring this course
        visiting.delete(course)
        visited.add(course)

        // Postorder: push after exploring neighbours
        order.push(course)

        return true
    }

    // Visit every course, including disconnected components
    for (let course = 0; course < numCourses; course++) {
        if (!dfs(course)) return []
    }

    // Reverse postorder to get valid course ordering
    return order.reverse()
};
```

## Understanding Postorder Traversal

Consider:

```
0 → 1 → 2
```

Starting DFS at course `0`:

|Step|Action|Temporary order|
|---|---|---|
|1|Enter 0|`[]`|
|2|Enter 1|`[]`|
|3|Enter 2|`[]`|
|4|Finish 2, push|`[2]`|
|5|Finish 1, push|`[2, 1]`|
|6|Finish 0, push|`[2, 1, 0]`|

After reversing:

```
[0, 1, 2]
```

This is a valid ordering.

### Why does reversing postorder work?

Consider any directed edge:

```
u → v
```

Here, `u` is the prerequisite and `v` is the dependent course.

When DFS explores `u`, it explores `v` before finishing `u`, unless `v` has already been completely explored.

Therefore, `v` gets pushed into `order` before `u`.

Postorder:

```
v appears before u
```

Reverse:

```
u appears before v
```

This is exactly the ordering we need.

The property holds for every edge in a DAG.

## Why Preorder Doesn't Work With This Implementation

Preorder means pushing a course immediately when entering DFS.

For example:

```
function dfs(course) {
    order.push(course)

    visiting.add(course)

    for (const neighbor of graph[course]) {
        if (!dfs(neighbor)) return false
    }

    visiting.delete(course)
    visited.add(course)

    return true
}
```

Consider this test case:

```
numCourses = 4

prerequisites = [
    [1, 0],
    [2, 0],
    [3, 1],
    [3, 2]
]
```

Graph:

```
    0
   / \
  1   2
   \ /
    3
```

Traversal:

1. Enter `0`, push `0`.
    
2. Enter `1`, push `1`.
    
3. Enter `3`, push `3`.
    
4. Finish exploring `3`.
    
5. Backtrack to `0` and enter `2`, push `2`.
    
6. Encounter `3` again. It is already in `visited`, so return immediately.
    

Result:

```
[0, 1, 3, 2]
```

This is invalid because course `2` must come before course `3`.

### What's the problem?

Course `3` has two prerequisites: `1` and `2`.

Preorder commits course `3` to the result when it first encounters it through course `1`.

However, it hasn't yet explored the other branch through course `2`.

The `visited` set prevents us from exploring `3` again, but it doesn't fix the ordering.

**The important distinction:**

- Preorder: Push immediately upon entering a node.
    
- Postorder: Push only after finishing exploration of the node's neighbours.
    

Postorder + reverse is the conventional DFS topological sorting technique.

## Complexity Analysis

Let:

- `V` = number of courses.
    
- `E` = number of prerequisite relationships.
    

|Operation|Complexity|
|---|---|
|Build adjacency list|O(V + E)|
|DFS traversal|O(V + E)|
|Reverse ordering|O(V)|
|Overall time|O(V + E)|
|Space|O(V + E)|

**Time Complexity:** $O(V + E)$

Each vertex and edge is processed at most once.

**Space Complexity:** $O(V + E)$

- Adjacency list: O(V + E)
    
- `visiting`: O(V)
    
- `visited`: O(V)
    
- Recursive call stack: O(V)
    
- `order`: O(V)
    

## Alternative: Kahn's Algorithm (BFS)

Topological sorting can also be implemented using BFS.

The basic idea:

1. Calculate the indegree of every node (number of incoming edges).
    
2. Add all nodes with indegree `0` to a queue.
    
3. Process nodes from the queue.
    
4. For every processed node, decrease the indegree of its neighbours.
    
5. When a neighbour's indegree reaches `0`, add it to the queue.
    
6. If the number of processed nodes equals `numCourses`, we found a valid ordering.
    
7. Otherwise, a cycle exists.
    

This is called Kahn's Algorithm.

It also runs in O(V + E) time.

Worth studying separately because it offers another way to understand topological sorting.

## Course Schedule I vs Course Schedule II

|Feature|Course Schedule I|Course Schedule II|
|---|---|---|
|LeetCode|207|210|
|Objective|Determine feasibility|Return valid ordering|
|Cycle detection|DFS|DFS|
|`visiting`|Yes|Yes|
|`visited`|Yes|Yes|
|Result array|No|Yes|
|Postorder + reverse|No|Yes|
|Return|Boolean|Array|

## Key Takeaways

1. Course Schedule II is a topological sorting problem.
    
2. Topological sorting arranges vertices according to directed edge dependencies.
    
3. A directed graph containing a cycle cannot be topologically sorted.
    
4. `visiting` detects cycles by tracking nodes in the current DFS path.
    
5. `visited` prevents redundant exploration of completed nodes.
    
6. Postorder means pushing nodes after exploring all their neighbours.
    
7. Reversing postorder gives a valid topological ordering.
    
8. Always iterate through every course because the graph may have disconnected components.
    
9. Kahn's Algorithm provides an alternative BFS-based topological sort.
    

## Mental Model

Think of course scheduling as resolving dependencies.

You cannot schedule a course until its prerequisites have been accounted for.

DFS postorder explores the dependency graph first, then records courses as their exploration finishes.

Reversing that result gives us an ordering where prerequisites appear before dependent courses.

**Remember: Topological sorting is about respecting dependencies, not simply visiting every node.**