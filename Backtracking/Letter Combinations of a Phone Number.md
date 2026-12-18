## **Approach: Backtracking**

Generate all possible combinations by choosing exactly one letter from each digit.

Each digit has its own set of available letters. We explore every possible choice before moving to the next digit.

## **Key Insight**

- Each recursion level represents one digit.
    
- At each level, iterate through the letters mapped to that digit.
    
- Append a letter to `current`.
    
- Recurse to process the next digit.
    
- Backtrack using `pop()` to undo the choice.
    
- When `index === digits.length`, we've constructed a complete combination.
    

## **Solution**

```js
var letterCombinations = function(digits) {
    if(!digits.length) return []

    const map = {
        "2": "abc",
        "3": "def",
        "4": "ghi",
        "5": "jkl",
        "6": "mno",
        "7": "pqrs",
        "8": "tuv",
        "9": "wxyz"
    }

    const result = []
    const current = []

    function backtrack(index) {
        if(index === digits.length) {
            result.push(current.join(""))
            return
        }

        const letters = map[digits[index]]

        for(const letter of letters) {
            current.push(letter)

            backtrack(index + 1)

            current.pop()
        }
    }

    backtrack(0)

    return result
};
```

## **Complexity**

Let $n$ be the number of digits and $k = 4$ be the maximum number of letters per digit.

- **Time:** $O(n \cdot 4^n)$ because there are at most $4^n$ combinations and constructing each takes $O(n)$.
    
- **Auxiliary space:** $O(n)$ for the recursion stack and current combination.
    
- **Output space:** $O(n \cdot 4^n)$.
    

## **Important Takeaways**

1. **One decision per input position:** Each recursion level processes exactly one digit.
    
2. **No** `start` **index needed:** Unlike Subsets and Combination Sum, we must process every digit in order.
    
3. **No** `used` **array needed:** Each digit is processed exactly once.
    
4. **Backtracking:** `push()` makes a choice, recursion explores it and `pop()` undoes it.
    
5. **Base case:** `index === digits.length` means one complete combination has been constructed.
    

## **General Pattern**

```js
function backtrack(index) {
    if(index === input.length) {
        result.push(...)
        return
    }

    for(const choice of choices) {
        current.push(choice)

        backtrack(index + 1)

        current.pop()
    }
}
```

**Remember:** This is the _one choice per position_ backtracking pattern. Each position has its own available choices and we must select exactly one.