(Look [here](https://github.com/aquynh/capstone/wiki/ChangeLog-3.0) for the detailed changelog of v3.0)

This page details all the changes in the [**next**](https://github.com/aquynh/capstone/tree/next) branch, against the **master** branch. This *next* branch will become the _next version_, and will be merged into the *master* branch when next version is released.

The latest *next* code can be directly retrieved from [https://github.com/aquynh/capstone/archive/next.zip](https://github.com/aquynh/capstone/archive/next.zip), or via git - **see instructions at the bottom of this page**.

NOTE: changes are listed in time order: newer changes are at the top, older changes are at the bottom.

---

**X86**:
- Handle the opcode `0x82` (non-64bit instructions)
- Properly handle instructions using *CR9*~*CR15* registers.
- Remove dead *SSE_CC* constants. // 4.0
- Add new registers *DR8*-*DR15*. // 4.0
- New undocumented instructions *FDISI8087_NOP*, *FENI8087_NOP* & *FFREEP*.
- Handle undocumented immediates for *SSE*'s *(V)CMPPS/PD/SS/SD* instructions.
- Print *LJUMP*/*LCALL* without * as prefix for Intel syntax.
- Handle REX prefix properly for *segment*/*MMX* related instructions (*x86_64*).
- Instruction with length *> 15* is consider *invalid*.
- Handle some tricky encodings for instructions *MOVSXD*, *FXCH*, *FCOM*, *FCOMP*, *FSTP*, *FSTPNCE*, *NOP*.
- Handle some tricky code for some *X86_64* instructions with *REX* prefix.
- Add missing operands in *detail* mode for *PUSH <segment>*, *POP <segment>*, *IN/OUT reg, reg*
- *MOV32ms* & *MOV32sm* should reference *word* rather than *dword*.

**Arm64**
- Print absolute (rather than relative) address for instructions *B*, *BL*, *CBNZ*, *ADR*.

**Arm**
- *BL* & *BLX* do not read *SP*, but *PC* register. 
- Alias *LDR* instruction with operands *[sp], 4* to *POP*.
- Print immediate operand of *MVN* instruction in positive hexadecimal form.

**PPC**
- Fix some compilation bugs when *DIET* mode is enable.
- Populate *SLWI*/*SRWI* instruction details with *SH* operand.


**Python**
- Fix a NULL memory access issue when SKIPDATA & Detail modes are enable at the same time. 
- Fix a memory leaking bug when  when we stop enumeration over the disassembled instructions prematurely.
- Export generic operand types & groups (*CS_OP_xxx* & *CS_GRP_xxx*).

---

### Checkout -next branch


To checkout **next** branch, simply do this:

```bash
    $ git pull
    $ git checkout next
```

Then make sure to compile and install new code:

```bash
    $ ./make.sh
    $ sudo ./make.sh install
```

The *next* branch is frequently updated, so make sure to always get the latest code with:

```bash
    $ git pull origin next
```

Any time you want to get back to **master** branch, do:

```bash
    $ git checkout master
```