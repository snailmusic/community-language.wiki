## Statement separator
use the sequence `⛃╘⼫` to separate statements (like ; in other languages)

## Comments
If a line contains a semicolon, any characters in that line that are before its last semicolon are ignored by the interpreter and treated as comments
```
comment ;
comment ; code here
```

## Variables
Syntax is `var x: Type = expr`

## Structs
Allow storing multiple data types in one structure

Static vars are capitalized (only really used for lambdas)

```
var x = [
   a:Number,
   b:Number,

   New:(a:Number, b:Number) -> x = {
        x(a,b)
    }
]
```
and perhaps another syntax:
```
struct x [
  a: Number,
  b: Number,

  New: (a: Number, b: Number) -> Self {
    Self(a, b)
  }
]
```

## Loss
that loss unicode thing. crashes the program

TODO: explain this?

## Catgirls
The `:3` keywords uses `uwurandom` to constantly generate text to the standard output. The program will not halt nor respond to signals

TODO: add Catboys and Nyanbinaries for gender equality, potentially Moon rabbits aswell

## desktop
prints your desktop image to the console as unicode art

```
+---+
|Why|
+---+
```

## meow
`meow` pops a file descriptor from top of stack, then a string and writes it to the file descriptor as utf8 (if our strings will support unicode). the standard file descriptors 0, 1, and 2 work for the standard io streams

hello world:

```
'Hello, world!\n"• ⛃╘⼫ 1• ⛃╘⼫ meow ⛃╘⼫
```

## Convert to base 7
makes all numbers base 7
```
mmm seven
```
TODO: how?

## Deletion
using the `⩎` allows you to delete anything.

Including the bytecode, the program assigned ram (frees that ram), the stack and the heap, numbers and keywords, variables, and others

Implemented like `dreambird` GolfOfMexico