* Be able to turn on/off decomposer with cs_option(), because not everybody needs this. We would speed up the performance by few times.

* Be able to skip data in input buffer and automatically find the next legit code. This was proposed by Joxean, and looks useful to have.

* Alex suggested to toggle the scale/index register in mem reference in x86. This sounds interesting, but not sure there is enough demand.

* Pancake wanted to split up the code into architecture modules, so those only need a particular arch can get Capstone with much smaller code. Ralf submitted a patch for this, but still needs to perfect it.

* Alex & Isaac wanted to port the code over to Visual Studio, but it seems there are some problems with C89. Need more details on the issue, and how to fix this.

* Pancake suggests to use alias registers for Mips & Arm.
