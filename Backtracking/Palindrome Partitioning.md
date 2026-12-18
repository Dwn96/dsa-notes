	`1## **Core idea**

Backtracking by choosing where to cut the string.

At each index, try every possible substring starting from that index. Only explore a substring if it is a palindrome.

## **Solution**

```js
function isPalindrome(str) {
    let i = 0
    let j = str.length - 1

    while(i < j) {
        if(str[i] !== str[j]) return false
        i++
        j--
    }

    return true
}

/**
 * @param {string} s
 * @return {string[][]}
 */
var partition = function(s) {
    const res = []
    const curr = []

    function dfs(start) {
        if(start === s.length) {
            res.push([...curr])
            return
        }

        for(let i = start; i < s.length; i++) {
            const subStr = s.slice(start, i + 1)

            if(!isPalindrome(subStr)) continue

            curr.push(subStr)
            dfs(i + 1)
            curr.pop()
        }
    }

    dfs(0)
    return res
};
```

## **Algorithm**

1. Start DFS at index `0`.
    
2. Try every possible ending index `i`.
    
3. Extract the substring using `s.slice(start, i + 1)`.
    
4. Skip it if it isn't a palindrome.
    
5. Add valid substrings to `curr` and recurse from `i + 1`.
    
6. Backtrack by removing the last substring.
    
7. When `start === s.length`, save a copy of the completed partition.
    

## **Key insights**

**1.** `start` **represents the next index to process.**

We use `dfs(i + 1)` because we've consumed the substring from `start` through `i`.

**2. The loop determines where to cut.**

For `"aab"` starting at index `0`, we try `"a"`, `"aa"` and `"aab"`.

**3. Palindrome validation**

Two pointers move inward. A mismatch immediately invalidates the substring.

**4. Base condition**

`start === s.length` means we've consumed the entire string and found one complete valid partition.

**5. Backtracking**

Choose → Explore → Undo.

`[...curr]` creates a copy because `curr` will be mutated as we backtrack.

## **Complexity**

Let $n$ be the length of the string.

- **Time:** $O(n^2 \cdot 2^n)$ worst case due to substring creation and palindrome checking.
    
- **Auxiliary space:** $O(n)$ for recursion and the current partition, excluding output.