# Conditionals
Using WHILE loops, it is possible to create multiple conditionals. This wiki page is designed to help and guide developers towards making various conditional statements.
## WHILE Loops
WHILE loops are the most basic form of structure there are. Using them, it is possible to output arithmetic continuously, among other simple loops. Say that you would like to output a simple sequence of the powers of a certain number. Using `READ`, we can output any sequence of powers we desire.
```ysm
ECHO Input power sequence starter (2, 3, 4, etc.):
READ 0
ECHO Input range of powers (10, 25, 100, etc.):
READ 2
WHILE 1 NEQL $2
ECHO $0
MLT 0 $0
ADD 1 1
WHILEND 1
```
The code above reads the user's input on how many numbers they would like to see and what the power sequence should be. For example, inputting `2` and `100` prints out powers of two from 2^1 to 2^100.
## If Statements
Natively, Youhssembly doesn't have if statements. Instead, they can be recreated just like you'd recreate an if statement in BrainFK.
```ysm
ECHO Insert passcode:
READ 0
WHILE 0 NEQL 1234
ECHO ERR: Incorrect passcode. Try again.
ECHO Insert passcode:
READ 0
WHILEND 0
ECHO SUCCESS: Log in successful! Welcome, $0
```
The code above is a recreation of a previously used example in the [READ](https://github.com/YouhWithAnH/youhssembly/wiki/Opcodes#read-addr) article of the wiki. We can use the while loop as an if statement to check if the passcode inserted by the user is correct. In this case, if the passcode inserted is not "1234", you are given an error and prompted to insert the passcode again. If it is 1234, the `WHILE` loop is ignored and you can successfully "log in".