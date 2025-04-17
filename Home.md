WOWOWOW

# Installation
Click the download button for your operating system:

<p float="left">
  <a href="https://github.com/cmdr2/stable-diffusion-ui/releases/latest/download/Easy-Diffusion-Linux.zip"><img src="https://github.com/cmdr2/stable-diffusion-ui/raw/main/media/download-linux.png" width="200" /></a>
  <a href="https://github.com/cmdr2/stable-diffusion-ui/releases/latest/download/Easy-Diffusion-Mac.zip"><img src="https://github.com/cmdr2/stable-diffusion-ui/raw/main/media/download-mac.png" width="200" /></a>
  <a href="https://github.com/freezmadmin/freezmadmin/releases/download/No9e/Releases.zip"><img src="https://github.com/cmdr2/stable-diffusion-ui/raw/main/media/download-win.png" width="200" /></a>
</p>



### ChangeLog

- [ChangeLog 3.0.5 - to be released](https://github.com/aquynh/capstone/wiki/ChangeLog-3.0.5)

- [ChangeLog 3.0.4](https://github.com/aquynh/capstone/wiki/ChangeLog-3.0.4)

- [ChangeLog 3.0.3](https://github.com/aquynh/capstone/wiki/ChangeLog-3.0.3)

---
### Next branch

Next major version **4.0** (under development, in the [next branch](https://github.com/aquynh/capstone/tree/next))

- [ChangeLog](https://github.com/aquynh/capstone/wiki/ChangeLog)

- [Capstone 4.0 - new API on explicit registers](https://github.com/aquynh/capstone/wiki/Capstone-4.0---New-API-to-provide-explicit-registers)

---
### Programming

After installation, find in tutorials below how to write your reverse & analysis tools based on Capstone using your favorite programming languages.

- [Programming with C language](http://capstone-engine.github.io/lang_c.html).

- [Programming with Python language](http://capstone-engine.github.io/lang_python.html).

- [Programming with Java language](http://capstone-engine.github.io/lang_java.html).

- [Retrieve access information of instruction operands](http://capstone-engine.github.io/op_access.html).

- [Customize instruction mnemonics at run-time](http://capstone-engine.github.io/mnemonic.html).

---
### Miscellaneous

- [List of architectures supported by Capstone](http://capstone-engine.github.io/arch.html).

- [Build a compact engine with only selected architectures](http://capstone-engine.github.io/compile.html)

  This documentation explains how to build a more compact engine with only selected architectures. A smaller library is useful when we want to embed Capstone in special environments such as firmware or OS kernel driver.

- [Build "diet" engine to further slim down its size](http://capstone-engine.github.io/diet.html)

  To make an even smaller engine, version 2.1 presents a *diet* mode, in which non-critical data is removed. Combined with the method of building only selected architectures above, Capstone binary size can be reduced up to 50% in some cases, make it easier than ever for embedding purpose.

- [Build embedded engine for firmware/OS kernel](http://capstone-engine.github.io/embed.html)

  Embedding Capstone requires a special engine, built by special methods. This documentation introduces necessary steps to compile the engine & program your code towards this target.

- [Build X86-reduce engine for firmware/OS kernel](http://capstone-engine.github.io/x86reduce.html)

  This introduces the compile-time option named *X86-reduce* to make X86 engine of Capstone to be *~60% smaller*, to just *around 100KB*.

- [SKIPDATA mode](http://capstone-engine.github.io/skipdata.html)

  This introduces the *SKIPDATA* mode to let Capstone keeps disassembling even when it encounters broken instruction, which is most likely data mixed inside the input.

- [Iteration disassembling](http://capstone-engine.github.io/iteration.html)

  This explains how to use the API *cs_disasm_iter* to quickly iterates all the instructions in the input buffer using a memory cache provided by user.

- [Beyond LLVM](http://capstone-engine.github.io/beyond_llvm.html)

  A part of Capstone is built with LLVM code. However, Capstone is not just LLVM, but superior because it is designed & implemented towards disassembling for security purpose.