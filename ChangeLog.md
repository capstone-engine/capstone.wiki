(Look [here](https://github.com/aquynh/capstone/wiki/ChangeLog-2.1.2) for the detailed changelog of v2.1.2)

This page details all the changes in the [**next**](https://github.com/aquynh/capstone/tree/next) branch, against the **master** branch. This *next* branch will become the _next version_, and will be merged into the *master* branch when next version is released.

The latest *next* code can be directly retrieved from [https://github.com/aquynh/capstone/archive/next.zip](https://github.com/aquynh/capstone/archive/next.zip), or via git - **see instructions at the bottom of this page**.

NOTE: changes are listed in time order: newer changes are at the top, older changes are at the bottom.

---
*Below is the ChangeLog for v3.0. For more details, see the links at the bottom*.

- **API**
  - New API **cs_disasm_iter** & **cs_malloc**. See online doc at [http://capstone-engine.org/iteration.html](http://capstone-engine.org/iteration.html)
  - Renamed API *cs_disasm_ex* to **cs_disasm** (*cs_disasm_ex* is still supported, but marked obsolete to be removed in future)
  - Support [SKIPDATA mode](http://capstone-engine.org/skipdata.html), so Capstone can jump over unknown data and keep going from the next legitimate instruction.
  - More details provided in *cs_detail* struct for all architectures.
  - API version was bumped to *3.0*.

- **Bindings support**
  - Python binding supports *Python3* (besides Python2).
  - Support [Ocaml binding](https://github.com/aquynh/capstone/blob/next/bindings/ocaml/README).

- **Architectures**
  - New architectures: *Sparc*, *SystemZ* & *XCore*.
  - Important bugfixes for *Arm*, *Arm64*, *Mips*, *PowerPC* & *X86*.
  - Support more instructions for *Arm*, *Arm64*, *Mips*, *PowerPC* & *X86*.
  - Always expose absolute addresses rather than relative addresses (*Arm*, *Arm64*, *Mips*, *PPC*, *Sparc*, *X86*).
  - Use common instruction operand types *REG*, *IMM*, *MEM* & *FP* across all architectures (to enable cross-architecture analysis).
  - Use common instruction group types across all architectures (to enable cross-architecture analysis).

  - **X86**
    - *X86* engine is mature & handles all the *malware tricks* (that we are aware of).
    - Added a lot of new instructions (such as *AVX512*, *3DNow*, etc).
    - Add prefixed symbols *X86_PREFIX_REP/REPNE/LOCK/CS/DS/SS/FS/GS/ES/OPSIZE/ADDRSIZE* (*x86.h*).
    - Print immediate in positive form & hexadecimal for *AND*/*OR*/*XOR* instructions.
    - More friendly disassembly for *JMP16i* (in the form *segment*:*offset*)

  - **Mips**
    - Engine added supports for new hardware modes: *Mips32R6* (*CS_MODE_MIPS32R6) & *MipsGP64* (*CS_MODE_MIPSGP64).
    - Removed the ABI-only mode *CS_MODE_N64*.
    - New modes **CS_MODE_MIPS32** & **CS_MODE_MIPS64** (instead of *CS_MODE_32* & *CS_MODE_64*).


  - **ARM**
    - Support new mode *CS_MODE_V8* for *Armv8 A32* encodings.
    - Print immediate in positive form & hexadecimal for *AND/ORR/EOR/BIC* instructions

  - **ARM64**
    - Print immediate in hexadecimal for *AND/ORR/EOR/TST* instructions.

  - **PowerPC**
    - Do not print a dot in front of absolute address.


- Support for [Microsoft Visual Studio](https://github.com/aquynh/capstone/blob/next/COMPILE_MSVC.TXT) (so Windows native compilation using *MSVC* is possible).

- Support [CMake compilation](https://github.com/aquynh/capstone/blob/next/COMPILE_CMAKE.TXT).

- Cross-compile for *Android*.

- Build libraries/tests using [XCode project](https://github.com/aquynh/capstone/blob/next/xcode/README.md)

- Much faster, while consuming less memory for all architectures.

---
More details on the changes since 2.1.2 to 3.0-rc3:

- [ChangeLog since 3.0-rc3](https://github.com/aquynh/capstone/wiki/ChangeLog-since-3.0-rc3)

- [ChangeLog since 3.0-rc2](https://github.com/aquynh/capstone/wiki/ChangeLog-since-3.0-rc2)

- [ChangeLog since 3.0-rc1](https://github.com/aquynh/capstone/wiki/ChangeLog-since-3.0-rc1)

- [ChangeLog since 2.1.2 to 3.0-rc1](https://github.com/aquynh/capstone/wiki/ChangeLog-from-2.1.2-to-3.0-rc1)

---

## Checkout -next branch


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