See [[Arithmetic]] for a few more expressions.

# Core Datatypes

## Array\<T\>
An array containing values of type `T`

## Number
`Number` type that can be numbers like python

Example number literal: `69`

## Tristate boolean
`true`, `maybe`, `false`

## None
`None`

## The segfault Type
This is created when the program otherwise would segfault, taking errors as types to the next level 

`var x: segfault = #`

## egg
`🥚` is a literal and value of the egg datatype. if you push it to the stack and push too many values ontop of it (random amount between 3 and 10 stack values generated on egg creation), it will break and disappear and turn the thing under it (if it exists) into a gooey version of the value. All values have a gooey variant. If a value is gooey, it is not wrapped in a type, but rather a hidden attribute on the value is set.


# Other Expressions

TODO: Some of these operators have no operands. Can they be used in expressions or are they like statements?

## Strings & chars
Chars are actually just integers and there is no primitive/core char type, maybe `Char` is a type alias for `Number` though.

String literals take the form of `'strign"` (starting with single quote and ending with double quote, and potentially containing ascii only(?)). I don't know if we have decided what type `String`s are, they are either (null terminated?) `Array<Number>` meaning an array of numbers, or (null terminated?) linked lists. String literals can contain C-like escape sequences. `String` is a type alias for the underlying composite type.

## Generics
Example: `Array<Number>`

## Bitwise Operators
```
; AND
a b &&
; OR
a b ||
; XOR
a b !|
; NOT
a !!
; shift right
a ->
; shift left
a <-
```

## Release bees
Use the `¥` operator to release bees to someone. We do not yet know who.

## Remove herobrine
use the `- -` operator to remove herobrine (if herobrine is included for long enough the program crashes)

herobrine appears 10 seconds after the previous `- -` or the program start, and if the "removed herobrine" call is not made for more than 10 seconds after that the program crashes

## Vibe
An operator called "Vibe"

`Vibe (Claude|GPT|Grok|Gemini|OLlama|Cleverbot|NeuroSama) [Version] [System Prompt] [User Prompt]`

Inserts the response at preprocess time
