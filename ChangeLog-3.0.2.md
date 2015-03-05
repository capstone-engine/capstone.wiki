(Look [here](https://github.com/aquynh/capstone/wiki/ChangeLog-3.0.1) for the detailed changelog of v3.0.1)

NOTE: changes are listed in time order: newer changes are at the top, older changes are at the bottom.

---

**Library**:
- On *nix, only export symbols that are part of the API (instead of all the internal symbols).

**Mips**:
- Sanity check for the input size for *MIPS64* mode.

**Arm**:
- Fix a bug where `arm_op_mem.disp` is wrongly calculated (in *DETAIL* mode).
- Fix a bug when handling the *If-Then* block.

**X86**:
- More flexible on the order of prefixes, so better handle some tricky instructions.
- *REPNE* prefix can go with *STOS* & *MOVS* instructions.
- Fix a compilation bug for *X86_REDUCE* mode.
- Fix operand size of instructions with operand `PTR []`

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