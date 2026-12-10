## **Approach: Backtracking with Pruning**

Generate valid parentheses strings by building them one character at a time.

Instead of generating every possible combination and validating afterward, restrict the choices at each step so invalid strings are never produced.

## **Constraints**

Track two counters:

- `open`: number of opening parentheses used.    
- `close`: number of closing parentheses used.
    

There are two rules:

1. Add `(` only when `open < n`.    
2. Add `)` only when `close < open`.
    

The second rule ensures we never close a parenthesis that hasn't been opened.

## **Solution**

```js
var generateParenthesis = function(n) {
    const res = []
    const curr = []

    function dfs(open, close) {
        if(curr.length === 2 * n) {
            res.push(curr.join(''))
            return
        }

        if(open < n) {
            curr.push('(')
            dfs(open + 1, close)
            curr.pop()
        }

        if(close < open) {
            curr.push(')')
            dfs(open, close + 1)
            curr.pop()
        }
    }

    dfs(0, 0)

    return res
};
```

## **Backtracking mechanics**

Each recursive call represents the current state of the string.

For every available choice:

1. Make the choice by pushing a character.    
2. Explore the resulting state recursively.    
3. Undo the choice by popping the character.
    

```js
curr.push(choice)
dfs(...)
curr.pop()
```

The `pop()` allows us to explore alternative choices without retaining changes from the previous branch.

## **Example: n = 2**

Valid exploration:

```js
        ""
        |
        (
       / \
     ((   ()
      |    |
    (()   ()(
      |    |
    (())  ()()
```

Result:

```
["(())", "()()"]
```

Invalid paths such as `)(` are never explored because the closing parenthesis condition prevents them.

## **Complexity**

Let $C_n$ represent the nth Catalan number.

- **Time:** $O(n \cdot C_n)$ because we generate $C_n$ strings of length $2n$.
    
- **Auxiliary space:** $O(n)$ for the recursion stack and current string, excluding the output.
    
The Catalan number formula is:

$$  
C_n = \frac1\binom  
$$
`binom` is shorthand for the **binomial coefficient**, also known as "n choose k".

It represents the number of ways to choose `k` items from `n` items when order doesn't matter.

## **Key Takeaways**

- This is backtracking with pruning.
    
- `open < n` limits the number of opening parentheses.
    
- `close < open` maintains validity throughout construction.
    
- We don't need a separate validation step because every generated string is already valid.
    
- Both choices are explored independently with backtracking.
    

**Core insight:** Rather than asking whether a completed string is valid, only allow choices that keep the string valid at every step.