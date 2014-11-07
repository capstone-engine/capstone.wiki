**X86**: handle 3DNow instruction *FEMMS*.

**X86**: More friendly output for some instructions.
  - `RET imm16` always prints out positive number.
  - Always print out immediate as positive number for AND/OR/XOR
  - Print negative number if possible in memory reference address.