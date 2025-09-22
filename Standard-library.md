Standard library ~functions~ named lambdas & stuff

## pio
Serial Output.
The named lambda `pio(value)` will set the virtual Serial pin, which after recieving 8 bits of data will print it to the virtual Serial console.

```
pio(0)
pio(1)
pio(0)
pio(0)
pio(0)
pio(0)
pio(0)
pio(1)
```
 
you can only use a single bit value btw
(this code prints A and that's it)


## leak
named lambda from PHP4 that leaks n bytes of memory

## die
level 1 renames this file (including the extention)
level 2: moves the file for this program to a random lacation on your pc
level 3: moves the file for this program to a random lacation on your pc and renames this file (including the extention)

```
fuck{<level>}
```

if it errors then it deletes the file

## Makesandwich
Makesandwich is a named lambda that will tell your computer to make you a sandwich, specify the ingredients in the arguments of the function as so:

```
Makesandwich('tomato",'ham",'salad",'mayo")
```

## amogus
a fu******- i mean- a named lambda that takes a single integer as an argument and does different things depending on it:
- `amogus(1)` start Among Us on the user's computer if installed and possible, otherwise show an error message and play amogus drip song
- `amogus(2)` print an ascii art amogus to stdout
- `amogus(3)` play amogus drip song

## explodeCPU
makes the CPU short itself out and die permanently. requires a special opcode built into its ISA (explode).
```
explodeCPU()
```