# Memory
## Addresses
Addresses are units of memory that hold integer values from 0 to the integer limit (preset: `2 ** 1024`). Addresses can be referenced in code by typing out their integer value, from 0 to the amount of memory bytes. By default, you can't reference an address's value outside of a function that specifically requires it. To circumvent this, you can use `$<addr>` to reference the value of an address.
```ysm
REG 0 10
MOV 0 1
^^ references address in respective params
ADD 1 $1
^^ references address and adds address' value onto itself (multiplies by 2)
```
## Accumulator
The accumulator is a single byte that is held off the main memory bytes. This is used for indirect memory access and can improve performance when limiting the amount of bytes in memory. To reference the value in the accumulator, use `$ACC` in a parameter. The accumulator byte, unlike other addresses, cannot be referenced in WHILE loops. The code
```ysm
REG 0 10
WHILE 0 NEQL 1
LDA $0
ECHO $ACC
SUB 0 1
WHILEND 0
```
counts down from 10 to 1. Though this routine is not optimized and can be passed with less instructions, it serves an optimization purpose in case you had to utilize an extra byte, such as summing two numbers.