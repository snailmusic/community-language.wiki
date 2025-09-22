# Stack operations
## Stack
FIFO, Maximum size determined by implementation (and during creation?), mutliple can be created during runtime. can store any data type (pointers to heap)
## • (add to stack)
Adds a value to the stack
`12•`
## ? (pop from stack)
Pops from the front (top) of the stack
`?`

## & (Rotate stack)
Rotates the stack [Number] amount of times, moving the bottom element to the top
`200&`

## @ Replace a stack

A stack can be replaced with another one with the `@` operator.
The top element of a stack is removed and used as a hash to a new stack, with the stack pointer being at the top of said stack, and a new one being created

## The Global Stack Globninator

Using the `|` operator pops a "destination" takes all defined stacks, sums all of their values and push them into the destination stack

<small>you can push the stack to the stack using a struct: `[•]•`</small>

## Halting Decider
the `#` operator interprets the current stack as a `dc` program and pushes 1 if said program halts, and 0 otherwise

## Push to stack
`!a`
Takes the value converts it to trinary preforms the crazy op from malboldge to every two trits (if there is a single trit like 2 it becomes 02) converts it back then pushs it to stack