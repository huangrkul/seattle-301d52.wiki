# Call Stack
- It is a mechanism for javascript interpreter to keep track of of its place in a script that calls multiple functions.
- When a function is called, the interpreter adds it to call stack and then starts carrying out the function.
- Any subsequent function will be added on top of the call stack and run where their calls are reached.
- When a function is finished, it will be removed from the stack.
- Having too much in the stack could result in stack overflow.
- The Javascript engine is a single-threaded interpreter comprising of a heap and a **single** call stack.  The browser provides web APIs like the DOM, AJAX, and Timers.
- Call stack uses LIFO principle (Last In First Out) and it is synchronous 

# Error Handling
- Try and Catch is a way to catch error while your program will keep running.
- console.error will output errors and console.trace() to see the stack trace.
- Since JavaScript is not a compiled language, the errors will happen at runtime. Meaning you can only see it when the code has been ran.
 