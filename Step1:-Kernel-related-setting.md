This page refer to [Kernel Config](https://github.com/linux-test-project/ltp/blob/master/README.kernel_config).

### Details about how to configure the kernel  
1 Enabling Kernel Configuration to test Containers/Namespaces  
`CONFIG_NAMESPACES=y`  
`CONFIG_UTS_NS=y`  
`CONFIG_IPC_NS=y`  
`CONFIG_USER_NS=y`  
`CONFIG_PID_NS=y`  
`CONFIG_NET_NS=y`  
`CONFIG_VETH=y`  
`CONFIG_MACVLAN=y`  

2 The IPC namespaces do not automatically enable IPC, so you may also want to have:  
`CONFIG_SYSVIPC=y`  
`CONFIG_SYSVIPC_SYSCTL=y`  
`CONFIG_POSIX_MQUEUE=y`  

3 Enabling Kernel Configuration to test Controllers  
`CONFIG_CGROUPS=y  `  
`CONFIG_CGROUP_DEBUG=y  `  
`CONFIG_CGROUP_NS=y  `  
`CONFIG_GROUP_SCHED=y  `  
`CONFIG_FAIR_GROUP_SCHED=y  `  
`CONFIG_RT_GROUP_SCHED=y  `  
`CONFIG_CGROUP_SCHED=y  `  
`CONFIG_CGROUP_MEM_RES_CTLR=y  `  
`CONFIG_LOCKDEP=y `   

4 Enabling Kernel Configuration to test Power Management features  
　(TBD: Power Management features related tests not support arm/arm64/etc)

5 Enabling Kernel Configuration to test filecaps security feature  
`CONFIG_SECURITY_FILE_CAPABILITIES=y`  

6 Enabling Kernel Configuration to test SELinux security feature. 
Your Kernel should have been built with the following options to test SELinux:  
`CONFIG_SECURITY=y  `  
`CONFIG_SECURITY_NETWORK=y  `  
`CONFIG_SECURITY_NETWORK_XFRM=y  `  
This has to be set to a positive value if you want to test this check.  
`CONFIG_SECURITY_DEFAULT_MMAP_MIN_ADDR=0 `   
On anything newer, it will cause unnecessary policy expansion.  
`CONFIG_SECURITY_SMACK=y  `  
`CONFIG_SECURITY_SELINUX=y  `  

7 Enabling Kernel Configuration to test SMACK security feature  
`CONFIG_NETLABEL=y  `  
`CONFIG_SECURITY=y  `  
`CONFIG_SECURITY_NETWORK=y  `  
`CONFIG_SECURITY_SMACK=y  `  
`CONFIG_SECURITY_SELINUX should not be set `   
For more information to build/install/run these tests, look through: ltp/testcases/kernel/security/smack/README  

8 The tests also require CUnit Framework to be installed before compiling the tests. Download & Install the same from:  
http://sourceforge.net/projects/cunit/  
Native language support (nls) testsuite requirements  
`CONFIG_NLS=m  `  
`CONFIG_BLOCK=y  `  

9 Enabling Controller area network (CAN) protocol support for your Kernels  
`CONFIG_NET=y  `  
`CONFIG_CAN=m  `  
`CONFIG_CAN_RAW=m  `  
`CONFIG_CAN_BCM=m  `  
`# CAN Device Drivers  `  
`CONFIG_CAN_VCAN=m  `  

### External TODOs:  
Add or modify testcases when relevant kernel functionality changes.  
Enabling Kernel Configuration to test ext4 new features  
`CONFIG_EXT4_FS=y`  
`CONFIG_EXT4DEV_COMPAT=y`  
`CONFIG_EXT4_FS_XATTR=y`  
`CONFIG_EXT4_FS_POSIX_ACL=y`  
`CONFIG_EXT4_FS_SECURITY=y`  
Beside that, the following packages are necessary.  
`e2fsprogs`  
`e2fsprogs-devel`  
`e2fsprogs-libs`  
And the version of packages must be 1.41.4 or above.  
For more information to build/install/run these tests, look through:  
ltp/testcases/kernel/fs/ext4-new-features/README  