# Functional Programming
- Wiki definition: Functional programming is a programming paradigm — a style of building the structure and elements of computer programs — that treats computation as the evaluation of mathematical functions and avoids changing-state and mutable data.

### Pure Function
- Pure function means no external object (or global object) is allowed unless it is passed in as parameter.
- If the function reads external file in order to proceed, it is also not a pure function since the content can change.
- Any random number generator cannot be pure since the output is not consistent.
- A pure function should not modify global object or use parameter passed by reference.
- The concept is that a function should not depend or impact other parts of the system. It should be stable, consistent, and predictable.  Same parameters should always output same result, PERIOD.

### Immutability
- When data is immutable, its state cannot change after it's created.  Instead, you create a new object with the new value using the data given.  The output from the function should always be a new object rather than modifying the object passed through.

### Referential Transparency
- pure function + immutable data = referential transparency
- "memoization" = a way to optimize the process by "caching" the result instead of calling functions that will output the same result.  Since pure function + immutable data will always return the same result.

### Functions as First-Class Entities
- This means functions are also treated as values and used as data.  It  can 1) refer to it from constants and variables.  2) pass it as a parameter to other functions. 3) return it as result from other functions.

### Higher-order Functions
- This means a function that either 1) takes one or more functions as argument, or 2) returns a function as its result.
- Some examples of higher-order functions: arr.filter(), arr.map(), arr.reduce()

# Refactoring Javscript for Performance and Readability
- hash function: a way to map a given key to a location in the hash table.  This shortens query search and optimize the process.
- The main takeaway is that "good code" is somewhere between efficient and legible.

