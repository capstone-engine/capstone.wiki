This page details all the changes in the **next** branch, against the **master** branch.

The **next** branch will become _next version_. Gradually, we will merge changes to the **master** branch when they are stable enough.

NOTE: changes are listed in order: newer changes are at the top, older changes are at the bottom.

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

- Added a new API: **cs_version_ex()**, which is similar to *cs_version()*, but also returns combined version which encodes both major & minor versions. Thanks to this, now we can check if current API version is at least from **1.1** or newer, like below (C code):

```c
        // check if this version is not older than 1.1
        if (cs_version_ex(&major, &minor) >= 0x0101) {
            // do something
        }
```

 In case all you need is the returned combined version, set both arguments of *cs_version_ex()* to NULL:

```c
        // check if this version is not older than 1.1
        if (cs_version_ex(NULL, NULL) >= 0x0101) {
            // do something
        }
```

 Since *cs_version_ex()* provides all functionality of *cs_version()*, so it is recommended. *cs_version()* is kept for compatibility only.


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