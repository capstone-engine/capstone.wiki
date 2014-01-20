This page details all the changes in the **next** branch, against the **master** branch. This *next* branch will become _next version_, and will be merged into the *master* branch when next version is released.

The latest *next* code can be directly retrieved from [https://github.com/aquynh/capstone/archive/next.zip](https://github.com/aquynh/capstone/archive/next.zip), or via git - see instructions at the bottom of this page.


NOTE: changes are listed in order: newer changes are at the top, older changes are at the bottom.

<br>

- Capstone now can compile/install on all *nix, including *BSD, the latest FreeBSD 10 & Solaris 11.

<br>

- The API version was bumped from 1.0 to 2.0 due to lots of changes in this version.

<br>

- Python binding now supports **Cython** compiler, which significantly improves the performance. Some benchmarks  report that this is 30% faster than pure Python binding. The exact number depends on cases and running platforms, however.

    To install this Cython binding, Cython must be installed, recommended via `pip` or `easy_install` for newer version.


```bash
$ sudo pip install cython    # or  sudo easy_install cython
$ cd bindings/python
$ sudo make install_cython
```

The benchmark tool can be found in `suite/benchmark.py`

<br>
- **Big-endian** support for *Arm* & *Arm64* has been added.

<br>
- The **detail** option is **OFF** by default now. So you need to explicitly turn it *ON* if you need detail information. 

  See [http://capstone-engine.org/documentation.html](http://capstone-engine.org/documentation.html), or sample code in main repo (test\*.c for C code, test\*.py for Python, Test\*.java for Java) for how to do that.

<br>
- New option **CS_OPT_MEM** let you specify your own functions for dynamically memory management used internally by Capstone. By default, we just use system's functions: *malloc()*, *calloc()*, *realloc()*, *free()* & *vsnprintf()* (vsnprintf() is involved because it might call malloc() internally)

<br>
- **PowerPC** architecture is supported. So Capstone can disassemble 5 archs now: Arm, Arm64, Mips, PPC & X86.


<br>
- New API **cs_strerror(errno)** returns a string describing error code given in its only argument. This API should get the error code from the output of *cs_errno()*, and behaves similarly to the POSIX's *strerror()*.


<br>
- Fixed some installation issues for Gentoo.

<br>

- **Python binding**: *cs_disasm_quick()* & *Cs.disasm()* now use **generator** (rather than a list) to return the disassembled instructions. This is to improve the performance, and reduce memory usage for Python code.

<br>

- For information of structure **cs_insn**, all the fields that are only available when CS_OPT_DETAIL is set to CS_OPT_ON now must be accessed through a newly added **detail** *pointer*. The list of these fields are *regs_read*, *regs_read_count*, *regs_write*, *regs_write_count*, *groups*, *groups_count* and also union fields *arm*, *arm64*, *mips* & *x86*.


 For example, if before your code access to *regs_read_count* like:

```c
        if (insn.regs_read_count > 0)
```

  Then now your code must be rewritten as below to access the same field through the *detail* pointer:

```c
        if (insn.detail->regs_read_count > 0)
```

<br>
    **NOTE**: You only need to care about this change if you write *C program*, but all of these changes are *hidden away* in all the bindings (Python, Ruby, Java, etc), so your code written with these bindings need absolutely *no change*.

<br>

- New API added: **cs_support()** can be used to check if this lib supports a particular arch, like below:

```c
        if (cs_support(CS_ARCH_ARM64)) {
             // so this library supports ARM64
        }
```

 In case you want to check if this lib supports all archs, use the newly added **CS_ARCH_ALL** instead:

```c
        if (cs_support(CS_ARCH_ALL)) {
             // cool, this library supports everything: ARM+ARM64+MIPS+X86
        }
```

<br>

- Change API: **cs_version()** now returns combined version which encodes both major & minor versions. Thanks to this, now we can check if current API version is at least from **1.1** or newer, like below (C code):

```c
        // check if this version is not older than 1.1
        if (cs_version(&major, &minor) >= 0x0101) {
            // do something
        }
```

 In case all you need is the returned combined version, set both arguments of *cs_version()* to NULL:

```c
        // check if this version is not older than 1.1
        if (cs_version(NULL, NULL) >= 0x0101) {
            // do something
        }
```

<br>

- User now can choose which archs to be supported by modifying **config.mk** file before compiling/installing. This is handy when you want to make the library smaller, so you can embed libcapstone into your projects.

 By default, we still compile all archs like before.

 See file *COMPILE* for updated information on how to compile with *config.mk*


<br>

- Some small changes was made in internal structures but managed to make library size significantly smaller: around 40%.
  
  Before this, *libcapstone.so* was about **5.6MB**. Now it is only **3.2MB**

<br>
- Dynamically change engine's mode at run-time

  In 1.0 version we specify the engine's mode with *cs_open()* and from then on we cannot change the mode. I have added a new **CS_OPT_MODE** option, so that now we can change engine's mode at run-time. 
  
  This is useful for example with Arm, where we want to switch between Arm & Thumb mode without having to create a new engine. This also happens with X86, where we might want to switch back and forth between protected-mode code & real-mode code. 

  Below sample code (in Python) proves how this new *CS_OPT_MODE* works (you dont see *CS_OPT_MODE* here since it is hidden behind Python setter):

```python
        md = Cs(CS_ARCH_ARM, CS_MODE_ARM)
        # from now on disasm Arm code ....
        md.mode = CS_MODE_THUMB
        # from now on disasm Thumb code ....
        md.mode = CS_MODE_ARM
        # switch back to Arm code again
```

  Sample C code will be like this:

```c
        cs_open(CS_ARCH_ARM, CS_MODE_ARM, &handle);
        // from now on disasm Arm code ....
        cs_option(handle, CS_OPT_MODE, CS_MODE_THUMB)
        // from now on disasm Thumb code ....
        cs_option(handle, CS_OPT_MODE, CS_MODE_ARM)
        // switch back to Arm code again
```

<br>
- Mips: support friendly register names

  Thanks to this, instead of output as `srl $2, $1, 0x1f`, now we have `srl $v0, $at, 0x1f`

<br>
- ARM: support friendly alias register names

  Thanks to this, instead of output as `sub r12, r11, 0x14`, now we have `sub ip, fp, 0x14`

----

## Checkout -next branch


To checkout **next** branch, simply do this:

```bash
    $ git pull
    $ git checkout next
```

Then make sure to compile and install new code:

```bash
    $ make clean
    $ make
    $ sudo make install
```

The *next* branch is frequently updated, so make sure to always get the latest code with:

```bash
    $ git pull origin next
```

Any time you want to get back to **master** branch, do:

```bash
    $ git checkout master
```