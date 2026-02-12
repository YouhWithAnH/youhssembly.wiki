# Opcodes
Opcodes are special sequences of characters that communicate to the program. To use an opcode, write its name in capitalized letters at the beginning of a new line. Non-opcode first characters are ignored, and can be used for comments. However, this could slow down the program significantly.
## Memory opcodes
Certain opcodes are used to directly access memory. A list of them and their uses follows below.
### REG `<addr> <value>`
Registers a value to a memory address. The code
```ysm
REG 0 1
```
registers to address [0] the value of 1. If printed, address 0 will now say 1.
***
### MOV `<addr_sender> <addr_receiver>`
Despite its name, `MOV` copies data from a sender address to a receiver address instead of moving it over. The code
```ysm
REG 0 1
MOV 0 1
```
registers address [0] to be 1, and then copies [0]'s value into address [1].
***
### LDA `<value>`
Stores an integer value into the accumulator byte. The code
```ysm
REG 0 1
LDA $0
```
registers [0] as 1 and stores [0]'s value in the accumulator byte.
***
### STA `<addr>`
Stores the value in the accumulator byte to an address. The code
```ysm
REG 1 1
LDA $1
STA 0
```
registers [1] as 1, stores [1]'s value in the accumulator and stores that value in [0].
***
### READ `<addr>`
Reads an inputted value that satisfies `0 <= <value> <= int_limit`. The code
```ysm
ECHO Please input a password:
READ 0
WHILE 0 NEQL 1234
ECHO Incorrect password, try again.
READ 0
WHILEND 0
ECHO -------------------------
ECHO Log in successful!
ECHO -------------------------
```
is a rudimentary system that takes the user's input as a password. If it is 1234, the user is let in. Otherwise, the user is not and is prompted to input again.
## Print opcodes
Two opcodes are reserved for outputting value into the console. These instructions print values on a new line. A list of them and their uses follows below.
### CHR `<addr>`
Says an address's value as an ASCII character. The code
```ysm
REG 0 65
CHR 0
```
registers [0] as 65 and prints out ASCII character 65 (A) in a new line.
***
### ECHO `<keywords>`
`ECHO` is a unique function in the sense that it is the only function to take limitless parameters. It prints out a string of inputted keywords into the console, and is very useful for separating values when debugging. Starting a parameter with `$<addr>` prints out that address's value. The code
```ysm
ECHO HELLO!!! HI!!!
```
prints out `HELLO!!! HI!!! ` into the console.
## Arithmetic opcodes
Opcodes for arithmetic expressions are also implemented, covering the four basic operations of mathematics. A list of them and their uses follows below.
### ADD `<addr> <value>`
Adds a value to an address. The code
```ysm
REG 0 1
ECHO $0
ADD 0 1
ECHO $0
```
registers [0] as 1, outputs `1`, adds 1 to [0] and outputs `2`, which is [0]'s new value.
***
### SUB `<addr> <value>`
Subtracts a value to an address. This is the only function that outputs a negative value, but negative values cannot be inserted as parameters. The code
```ysm
REG 0 1
ECHO $0
SUB 0 1
ECHO $0
```
registers [0] as 1, outputs `1`, subtracts 1 to [0] and outputs `0`.
***
### MLT `<addr> <value>`
Multiplies an address's value by the value parameter passed. The code
```ysm
REG 0 2
ECHO $0
MLT 0 2
ECHO $0
```
registers [0] as 2, outputs `2`, multiplies by 2 and outputs `4`.
***
### DIV `<addr> <value>`
Divides an address's value by the value parameter passed. Youhssembly does not support floats, and therefore takes the floor of the division. The code
```ysm
REG 0 2
ECHO $0
DIV 0 3
ECHO $0
```
registers [0] as 2, outputs `2`, divides by 3 and outputs `0`, as the floor of 2/3 is 0.
***
### EXP `<addr> <value>`
Works as repeated multiplication. The code
```ysm
READ 0
WHILE 1 NEQL 10
ECHO $0
EXP 0 $0
ADD 1 1
WHILEND 1
```
scales extremely fast, such so that a 2 loop grows out of scale at magnitude 5 (2 ** 65536).
## Loop opcodes
Two opcodes handle conditional looping. They follow below.
### WHILEND `<addr>`
Ends a loop on address `<addr>`.
***
### WHILE `<addr> <cond> <value>`
> [!NOTE]
> A while loop iterates the amount of times given as the value for any register with the value 0. For example, `WHILE 1 NEQL 10` for [1] = 0 runs 10 times, but 9 times for [1] = 1.

Executes a while loop under a given condition. Conditions are as follows:
* EQL: `$<addr> == <value>`
* NEQL: `$<addr> != <value>`

Since `WHILE` loops run forever until the goal is met, NEQL and EQL can be used to simulate `<=`, `<`, `>` and `>=` operations. The code
```ysm
REG 1 0
WHILE 1 NEQL 10
ADD 0 1
ECHO $0
ADD 1 1
WHILEND 1
```
registers [1] as 1, initiates a loop, adds 1 to [0], outputs [0] adds 1 to [1] so that the loop iterates 10 times and closes the loop on address [1]. The output of the function should be
```
1
2
3
4
5
6
7
8
9
10
Elapsed program time: <program time>
```