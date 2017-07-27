There are some codes exist in LTP which need to be built modules and some testcases need the modules to test.  
The modules cannot be built in jenkins cross-compile env which need the kernel build env. 

### Need big block devices > 5GB
1. insert a SD-card more 5GB
2. find the device node(For example, "/dev/sda1" here)
3. modify your target board config, change variable $LTP_BLOCK_DEVICE_5GB=/dev/sda1

### Need big block devices > 500MB
1. insert a SD-card more 500MB
2. find the device node(For example, "/dev/sda1" here)
3. modify your target board config, change variable $LTP_BLOCK_DEVICE_500MB=/dev/sda1

### SMACK setup
1. $ mkdir /smack
2. $ echo "smackfs    /smack    smackfs    defaults    0    0" > /etc/fstab
3. $ mount -a

1. CGROUP

2. NUMA

3. TIRPC

4. PM

5. Syscalls

6. DMA