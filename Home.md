# Intro
Youhssembly is a programming language designed for, well, nothing. It utilizes assembly-like syntax to register instructions to a given memory array (in this case, memory is simulated by using lists). You can modify the size of your memory by editing the amount of bytes in the code. By default, the code comes with the following configuration:
```python
mem_tape = [0] * 4096
alloc = [0]

# ...

   int_limit = 2 ** 1024
```
It is important to denote that the accumulator byte `alloc` is a list such so that it only reads the first element of said list.
Any other info can be found in its dedicated wiki page.