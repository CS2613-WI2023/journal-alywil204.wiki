## Under the hood

### Pairs and Lists
Racket has a data type called a pair, and lists are actually pairs where the first item in the pair is a value and the second item in the pair is a list. Lists can be null, so a list can have only one value, or no values. [[1]](https://docs.racket-lang.org/guide/pairs.html) This helps to ensure that tail recursion, which we will talk about next, is well optimised in Racket as a feature of the language. [[2]](https://docs.racket-lang.org/guide/Lists__Iteration__and_Recursion.html?q=tail%20recursion#%28part._tail-recursion%29) However, accessing specific list elements will be slower, as Racket must traverse the list to find the element you are looking for. [[3]](https://beautifulracket.com/explainer/lists.html#random-access) The best way to recurse over a list would be using the `first` and `rest` methods, that is, doing an operation with the first element of a list and then calling the recursive function on the rest of the list. [[4 (Section 2.3.2)]](https://docs.racket-lang.org/guide/Lists__Iteration__and_Recursion.html)

### Tail recursion
The gist of tail recursion is that in a tail recursive function, the return value of the recursive call does not need to have any further operations performed on it. Therefore, when we call the recursive function, we do not need to keep the current function execution's state on the stack, because we can just directly return the result of the recursion. [[5]](https://beautifulracket.com/explainer/recursion.html#tail-recursion)
Example: Summing a list of numbers
```racket
(define (sum-lst lst)
  (if (null? lst)
      (0)
      (+ (first lst) (sum-lst (rest lst)))
  )
)
```
This version of the sum function would not be tail-recursive, because we need to keep track of each (first lst) on the stack so that after the recursive call completes, we can return the sum of (first lst) and the recursive call. However, we could rewrite the function like so:
```racket
(define (sum-lst lst [sum 0])
  (if (null? lst)
      (sum)
      (sum-lst (rest lst) (+ (first lst) sum))
  )
)
```
We can see that we directly return the recursive call from the function, meaning that when we do the recursion, we do not need to keep any of the previous function execution's states on the stack, so can replace the call on the stack instead of growing the stack.