(Look [here](https://github.com/aquynh/capstone/wiki/ChangeLog-3.0.1) for the detailed changelog of v3.0.1)

This page details all the changes in the [**next**](https://github.com/aquynh/capstone/tree/next) branch, against the **master** branch. This *next* branch will become the _next version_, and will be merged into the *master* branch when next version is released.

The latest *next* code can be directly retrieved from [https://github.com/aquynh/capstone/archive/next.zip](https://github.com/aquynh/capstone/archive/next.zip), or via git - **see instructions at the bottom of this page**.

NOTE: changes are listed in time order: newer changes are at the top, older changes are at the bottom.

---

**Arm64**:
- *BL* & *BLR* instructions do not read *SP* register.

**Arm**:
- Instructions *ADC* & *SBC* do not update flags.
- Add *lshift* field to *arm_op_mem*.

**X86**:
- Add prefix constant *REPE* (= *REP*).
- Properly handle LOCK, REP, REPE & REPNE prefixes.
- Handle the opcode `0x82` (non-64bit instructions).
- Properly handle instructions using *CR9*~*CR15* registers.
- Remove dead *SSE_CC* constants.
- Add new registers *DR8*-*DR15*.
- New undocumented instructions *FDISI8087_NOP*, *FENI8087_NOP* & *FFREEP*.

**Python**:
- Fix a Cython bug when *CsInsn.bytes* returns a shorten array of bytes.
- Fixed a memory leak for *Cython* disasm functions when we immaturely quit the enumeration of disassembled instructions.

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