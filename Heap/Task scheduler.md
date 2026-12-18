
## Approach: Greedy + Max Heap + Queue

### Core idea

- Count the frequency of each task.
    
- Use a **max heap** to prioritize the task with the highest remaining frequency.
    
- Use a **queue** to track tasks that are cooling down.
    
- Each CPU cycle executes one task or remains idle.
    

### Algorithm

1. Build a frequency map of the tasks.
    
2. Insert the frequencies into a max heap.
    
3. For each CPU cycle:
    
    - Increment the cycle counter.
        
    - Extract the highest frequency from the heap.
        
    - Decrement it by 1 because one instance has been executed.
        
    - If the remaining frequency is greater than 0, add it to the cooldown queue with its next available cycle.
        
    - If the task at the front of the queue has completed its cooldown, return it to the heap.
        
4. Continue until both the heap and queue are empty.
    
5. Return the total number of cycles.
    

### Key insights

- We don't need to retain task identities. Only their frequencies matter because tasks with the same frequency are interchangeable for scheduling.
    
- The heap prioritizes tasks with the most remaining executions.
    
- The queue ensures a task cannot execute again before its cooldown expires.
    
- Decrementing a frequency represents completing one instance of that task.
    
- A frequency is returned to the heap only after its cooldown expires.
    

### Cooldown calculation

If a task executes at cycle `c` with cooldown `n`, its next available cycle is:

`c + n + 1`

When using the implementation's incremented cycle counter, we store:

`availableAt = cycle + n`

This is because the queue check happens at the end of the cycle.

### Complexity

Let `T` be the number of tasks and `K` the number of distinct tasks (at most 26).

- Time: $O(T \log K)$
    
- Space: $O(K)$
    

### Pattern recognition

Use **Greedy + Max Heap + Queue** when:

- You need to repeatedly prioritize the item with the highest remaining frequency.
    
- Items have temporary availability constraints.
    
- You need to track when previously processed items become available again.


```js
var leastInterval = function(tasks, n) {
    const freq = {}

    for(const task of tasks) {
        freq[task] = (freq[task] || 0) + 1
    }

    const maxHeap = new MaxPriorityQueue()
    const queue = []

    for(const count of Object.values(freq)) {
        maxHeap.enqueue(count)
    }

    let cycle = 0

    while(!maxHeap.isEmpty() || queue.length > 0) {
        cycle++

        if(!maxHeap.isEmpty()) {
            const count = maxHeap.dequeue() - 1

            if(count > 0) {
                queue.push([count, cycle + n])
            }
        }

        if(queue.length > 0 && queue[0][1] === cycle) {
            const [count] = queue.shift()
            maxHeap.enqueue(count)
        }
    }

    return cycle
}

```