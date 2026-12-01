
## **1. What is amortized complexity?**

Amortized complexity analyses the cost of a sequence of operations rather than the cost of an individual operation.

The idea is that some operations may be expensive but occur infrequently enough that their cost is spread across many cheap operations.

**Key distinction:** Amortized complexity is not the same as average-case complexity. It does not rely on assumptions about random inputs or probability distributions.

## **2. Example: Dynamic Arrays**

Consider a dynamic array that starts with a capacity of 1 and doubles its capacity whenever it becomes full.

When inserting elements:

|Insertion|Capacity|Elements copied|Cost|
|---|---|---|---|
|1|1|0|1|
|2|2|1|2|
|3|4|2|3|
|4|4|0|1|
|5|8|4|5|
|6|8|0|1|
|7|8|0|1|
|8|8|0|1|
|9|16|8|9|

Most insertions are cheap. Occasionally, an insertion triggers a resize which requires copying existing elements.

- Normal insertion: O(1)
    
- Insertion requiring resize: O(n)
    
- Amortized insertion: O(1)
    

### **Why is it O(1) amortized?**

### **Why is it O(1) amortized?**

Suppose we insert `n` elements.

The total copying work is bounded by:

$$  
1 + 2 + 4 + 8 + \dots + 2^k  
$$

This is a geometric series.

Its sum is:

$$  
S = 2^ - 1  
$$

Since the array doubles its capacity and the final capacity is proportional to `n`:

$$  
S = O(n)  
$$

Therefore, the amortized cost per insertion is:

![[Pasted image 20261125095237.png]]

Even though individual insertions can cost `O(n)`, the total cost across `n` insertions is `O(n)`.

## **3. Amortized vs Average-Case vs Worst-Case**

|Analysis|Meaning|
|---|---|
|Worst-case|Maximum cost of an individual operation|
|Average-case|Expected cost under an assumed input distribution|
|Amortized|Cost per operation across a sequence of operations|

The important distinction is that amortized analysis provides a guarantee across a sequence of operations without requiring random inputs.

## **4. Common examples**

|Data structure / Operation|Amortized complexity|
|---|---|
|Dynamic array `push()`|O(1)|
|Dynamic array resizing|O(n)|
|Hash table insertion|O(1)|
|Stack push/pop|O(1)|
|Queue using two stacks|O(1) per operation|

Hash tables also have occasional expensive operations such as resizing and rehashing, which explains their O(1) amortized insertion complexity under typical resizing strategies.

## **Key takeaway**

When you see **O(1) amortized**, think:

> An individual operation might occasionally be expensive, but across a sequence of operations, the average cost per operation remains constant.