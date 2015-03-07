(Look [here](https://github.com/aquynh/capstone/wiki/ChangeLog-3.0.2) for the detailed changelog of v3.0.2)

This page details all the changes in the [**next**](https://github.com/aquynh/capstone/tree/next) branch, against the **master** branch. This *next* branch will become the _next version_, and will be merged into the *master* branch when next version is released.

The latest *next* code can be directly retrieved from [https://github.com/aquynh/capstone/archive/next.zip](https://github.com/aquynh/capstone/archive/next.zip), or via git - **see instructions at the bottom of this page**.

NOTE: changes are listed in time order: newer changes are at the top, older changes are at the bottom.

---

**Library**:
- *make.sh* has been rewritten to be faster & more portable.
- *pkg-config* is consistent with installation.
- On *nix, only export symbols that are part of the API (instead of all the internal symbols).

**PowerPC**:
- Update core with *164* instructions added (with new *QPX* extension).

**Mips**:
- Update core with *40* instructions added.
- Sanity check for the input size for *MIPS64* mode.

**Arm**:
- Update core with *2* instructions added.
- Fix a bug where `arm_op_mem.disp` is wrongly calculated (in *DETAIL* mode).
- Fix a bug when handling the *If-Then* block.
- Add *lshift* field to *arm_op_mem*.

**X86**:
- Update core with *46* instructions added.
- More flexible on the order of prefixes, so better handle some tricky instructions.
- *REPNE* prefix can go with *STOS* & *MOVS* instructions.
- Fix a compilation bug for *X86_REDUCE* mode.
- Fix operand size of instructions with operand `PTR []`
- Add prefix constant *REPE* (= *REP*).
- Handle the opcode `0x82` (non-64bit instructions).
- Properly handle instructions using *CR9*~*CR15* registers.
- Remove dead *SSE_CC* constants.
- Add new registers *DR8*-*DR15*.
- New undocumented instructions *FDISI8087_NOP*, *FENI8087_NOP* & *FFREEP*.

**MSVC**:
- Compile `capstone.dll` with static runtime MSVCR built in.

**Python**:
- Fix a compiling issue of *Cython* binding with *gcc 4.9*.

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