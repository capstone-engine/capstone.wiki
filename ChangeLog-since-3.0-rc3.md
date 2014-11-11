**PPC**:
  - Do not print a dot in front of absolute address.
  - Fix *MR* instruction.

**Sparc**:
  - Add missing *ICC*/*XCC* registers in operands[] for some alias instructions.
  - Print absolute address for *Bxx* & *CALL* instructions (rather than relative address).

**ARM**: 
  - New field *mem_barrier* in *cs_arm* struct.
  - Support new mode *CS_MODE_V8* for *Armv8 A32* encodings. (see [this commit](https://github.com/aquynh/capstone/commit/c942f22a095fa5117fba8d2227cc1465aa2202c2))
  - Print floating point number in *%e* format.
  - Print some special registers in lowercase (so to be consistent)
  - Print immediate in positive form for *AND/ORR/EOR/BIC* instructions

**Mips**: 
  - Handle Mips32R6 mode properly.
  - Fix some Mips64 instructions.

**Arm64**:
  - Print shifter in decimal mode. This is to be consistent with ARM engine 
  - Add missing commas in *SBFIZ/UBFIZ/SBFX/UBFX* instructions
  - print immediate in hexa for binary bitwise arith instructions: *AND/ORR/EOR/TST*.

**X86**: More friendly output for some instructions.
  - `RET imm16` always prints out positive number.
  - Always print out immediate as positive number for *AND*/*OR*/*XOR*.
  - Print negative number if possible in memory reference address.
  - Fix *CRC32* instruction.
  - Handle 3DNow instruction *FEMMS*.
  - More friendly disassembly for *JMP16i* (in the form *segment*:*offset*)
