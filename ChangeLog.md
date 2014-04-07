(Look [here](https://github.com/aquynh/capstone/wiki/ChangeLog-2.1.1) for the detailed changelog of v2.1.1)

This page details all the changes in the **next** branch, against the **master** branch. This *next* branch will become _next version_, and will be merged into the *master* branch when next version is released.

The latest *next* code can be directly retrieved from [https://github.com/aquynh/capstone/archive/next.zip](https://github.com/aquynh/capstone/archive/next.zip), or via git - see instructions at the bottom of this page.

NOTE: changes are listed in time order: newer changes are at the top, older changes are at the bottom.

- Support cross-compile for **Android devices** - this requires [Android NDK](http://developer.android.com/tools/sdk/ndk/index.html) installed.

    ```
    $ ./make.sh cross-android
    ```

- Support cross-compile for **iOS devices** from *OSX machine*.

    - To compile for **ArmV7** (*iPod 4, iPad 1/2/3, iPhone4, iPhone4S*), run:

    ```
    $ ./make.sh ios_armv7
    ```

    - To compile for **ArmV7s** (*iPad 4, iPhone 5C, iPad mini*), run:

    ```
    $ ./make.sh ios_armv7s
    ```

    - To compile for **Arm64** (*iPhone 5S, iPad mini Retina, iPad Air*), run:

    ```
    $ ./make.sh ios_arm64
    ```

    - To compile for **all iDevices** (*armv7 + armv7s + arm64*), run:

    ```
    $ ./make.sh ios
    ```


- **X86**: do not print memory offset in *negative* form. Also do not use *negative form* for immediate constants.

- New compile time option **CAPSTONE_X86_REDUCE**: [http://capstone-engine.org/x86reduce.html](http://capstone-engine.org/x86reduce.html)

  Also added new *cs_support option* named **CS_SUPPORT_X86_REDUCE** to check for this *reduce* status.

- Set **library versioning** for *dylib* of OSX (also added *libcapstone.2.dylib* for this)

- **SystemZ** architecture support was added. 

  For *sample C code*, see tests/test\*.c.

  For *sample Python code*, see bindings/python/test\*.py

  For *sample Java code*, see bindings/java/test\*.py

- Fix a bug in *X86* when Capstone cannot handle short instruction (with SIB byte present)

- Print -9 rather than -0x9 (arm64, mips, x86)

- Fix SONAME setup for dynamic libraries on Linux

- **ARM**: support assembly syntax **CS_OPT_SYNTAX_NOREGNAME** printing out registers with numbers (ex: rather than register name `fp` (default), printing out `r11` instead)

- **API version** bumped to **2.2** due to the addition of Sparc.

- **Sparc**: add Sparc architecture support, including *SparcV9*. So now Capstone supports 6 archs: Arm, Arm64, Mips, PPC, Sparc & X86.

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