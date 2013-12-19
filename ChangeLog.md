This page details all the change in the **next** branch against the **master** branch.

The **next** branch will become _next version_. Gradually, we will merge it to the **master** branch when it is stable enough.

NOTE: changes are listed in order: newer changes are at the top, older changes are at the bottom.

<br>
- Mips: now we support friendly register names

  Thanks to this, instead of output as `srl $2, $1, 0x1f`, now we have `srl $v0, $at, 0x1f`

- ARM: now we support friendly alias register names

  Thanks to this, instead of output as `sub r12, r11, 0x14`, now we have `sub ip, fp, 20`

----
To checkout **next** branch, simply do this:

_$ git pull_

_$ git checkout next_

Then make sure to compile and install new code:

_$ make clean; make; sudo make install_

If you want to get back to **master** branch, do:

_$ git checkout master_
