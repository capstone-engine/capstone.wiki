This page details all the change in the **next** branch against the **master** branch.

The **next** branch will be merged to the **master** branch when it is stable enough, and enters next version.

- Mips: now we support friendly register names

- ARM: now we support friendly alias register names

----
To checkout **next** branch, simply do this:

$ git pull
$ git checkout next

Then make sure to compile and install new code:

$ make clean; make; sudo make install

If you want to get back to **master** branch, do:

$ git checkout master
