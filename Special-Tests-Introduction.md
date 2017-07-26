There are some codes exist in LTP which need to be built modules and some testcases need the modules to test.  
The modules cannot be built in jenkins cross-compile env which need the kernel build env. 

So there are 2 ways to test this kind cases.
1. Install the LTP in the ROOTFS.

2. 