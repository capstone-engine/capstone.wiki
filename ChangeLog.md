(Look [here](https://github.com/aquynh/capstone/wiki/ChangeLog-2.1) for the detailed changelog of v2.1)

This page details all the changes in the **next** branch, against the **master** branch. This *next* branch will become _next version_, and will be merged into the *master* branch when next version is released.

The latest *next* code can be directly retrieved from [https://github.com/aquynh/capstone/archive/next.zip](https://github.com/aquynh/capstone/archive/next.zip), or via git - see instructions at the bottom of this page.

NOTE: changes are listed in time order: newer changes are at the top, older changes are at the bottom.

- *ARM*: support assembly syntax **CS_OPT_SYNTAX_NOREGNAME** that prints out registers with numbers (ex: rather than register name `fp` (default), printing out `r11` instead)

- **API version** bumped to **2.2** due to the addition of Sparc.

- **Sparc**: add Sparc architecture support, including *SparcV9*. So now Capstone supports 6 archs: Arm, Arm64, Mips, PPC, Sparc & X86.

- Fixed a **buffer-overflow/info-leaking** bug in **Thumb** mode of *ARM* arch. This bug was there since version *1.0*.

- Reduced stack variable size of *insn_cache* in *cs_disasm_ex()* if *USE_SYS_DYN_MEM* is redefined. This **fixes a crash bug in OSX kernel** when embedding Capstone: this is due to *too big kernel stack memory allocated*. 

  This fix also allows to embed Capstone into **Linux kernel**, too.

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