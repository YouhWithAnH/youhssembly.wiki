# 1. Opcodes
Opcodes are special sequences of characters that communicate to the program. To use an opcode, write its name in capitalized letters at the beginning of a new line. Non-opcode first characters are ignored, and can be used for comments. However, this could slow down the program significantly.
## 1.1. Memory opcodes
Certain opcodes are used to directly access memory. A list of them and their uses follows below.
### 1.1.1. REG `<addr> <value>`
Registers a value to a memory address. The code
```ysm
REG 0 1
```
registers to address [0] the value of 1. If printed, address 0 will now say 1.
### 1.1.2. MOV `<addr_sender> <addr_receiver>`
Despite its name, `MOV` copies data from a sender address to a receiver address instead of moving it over. The code
```ysm
REG 0 1
MOV 0 1
```
registers address [0] to be 1, and then copies [0]'s value into address [1].
### 1.1.3. LDA `<value>`
Stores an integer value into the accumulator byte. The code
```ysm
REG 0 1
LDA $0
```
registers [0] as 1 and stores [0]'s value in the accumulator byte.
### 1.1.4. STA `<addr>`
Stores the value in the accumulator byte to an address. The code
```ysm
REG 1 1
LDA $1
STA 0
```
registers [1] as 1, stores [1]'s value in the accumulator and stores that value in [0].
***
## 1.2. Print opcodes
Two opcodes are reserved for outputting value into the console. These instructions print values on a new line. A list of them and their uses follows below.
### 1.2.1. CHR `<addr>`
Says an address's value as an ASCII character. The code
```ysm
REG 0 65
CHR 0
```
registers [0] as 65 and prints out ASCII character 65 (A).
### 1.2.2. ECHO `<keywords>`
`ECHO` is a unique function in the sense that it is the only function to take limitless parameters. It prints out a string of inputted keywords into the console, and is very useful for separating values when debugging. Starting a parameter with `$<addr>` prints out that address's value. The code
```ysm
ECHO HELLO!!! HI!!!
```
prints out `HELLO!!! HI!!! ` into the console.
***
## 1.3. Arithmetic opcodes
Opcodes for arithmetic expressions are also implemented, covering the four basic operations of mathematics. A list of them and their uses follows below.
### 1.3.1. ADD `<addr> <value>`
Adds a value to an address. The code
```ysm
REG 0 1
ECHO $0
ADD 0 1
ECHO $0
```
registers [0] as 1, outputs `1`, adds 1 to [0] and outputs `2`, which is [0]'s new value.
### 1.3.2. SUB `<addr> <value>`
Subtracts a value to an address. This is the only function that outputs a negative value, but negative values cannot be inserted as parameters. The code
```ysm
REG 0 1
ECHO $0
SUB 0 1
ECHO $0
```
registers [0] as 1, outputs `1`, subtracts 1 to [0] and outputs `0`.
### 1.3.3. MLT `<addr> <value>`
Multiplies an address's value by the value parameter passed. The code
```ysm
REG 0 2
ECHO $0
MLT 0 2
ECHO $0
```
registers [0] as 2, outputs `2`, multiplies by 2 and outputs `4`.
### 1.3.4. DIV `<addr> <value>`
Divides an address's value by the value parameter passed. Youhssembly does not support floats, and therefore takes the floor of the division. The code
```ysm
REG 0 2
ECHO $0
DIV 0 3
ECHO $0
```
registers [0] as 2, outputs `2`, divides by 3 and outputs `0`, as the floor of 2/3 is 0.
***
## 1.4. Loop opcodes
Two opcodes handle conditional looping. They follow below.
### 1.4.1. WHILEND `<addr>`
Ends a loop on address `<addr>`.
### 1.4.2. WHILE `<addr> <cond> <value>`
Executes a while loop under a given condition. Conditions are as follows:
* EQL: `$<addr> == <value>`
* NEQL: `$<addr> != <value>`

Since `WHILE` loops run forever until the goal is met, NEQL and EQL can be used to simulate `<=`, `<`, `>` and `>=` operations.