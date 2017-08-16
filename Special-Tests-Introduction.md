There are some codes exist in LTP which need to be built modules and some testcases need the modules to test.  
The modules cannot be built in jenkins cross-compile env which need the kernel build env. 

### Need big block devices > 5GB
`1. insert a SD-card more 5GB`  
`2. find the device node(For example, "/dev/sda1" here)`  
`3. modify your target board config, change variable $LTP_BLOCK_DEVICE_5GB=/dev/sda1`  
`# ./runltp -f xxx -z /dev/sda1` 

### Need big block devices > 500MB
`1. insert a SD-card more 500MB`  
`2. find the device node(For example, "/dev/sda1" here)`  
`3. modify your target board config, change variable $LTP_BLOCK_DEVICE_500MB=/dev/sda1`  
`# ./runltp -f xxx -z /dev/sda1` 

### Need extra space > 1.5GB  
`TESTSET:  scsi_debug.part1`  
`TESTCASE: gf*15`  
`if "-d $ext4_fs" > 1.5GB?`  
`if "-d $ext2_fs" > 0.3GB?`  

### SMACK setup
`1. $ mkdir /smack`  
`2. $ echo "smackfs    /smack    smackfs    defaults    0    0" > /etc/fstab`  
`3. $ mount -a`  
`# step1-3 were written to the script named "script_smack.sh"`

### IMA setup
`$ su -c 'mount -o remount,rw,iversion /home'`

`Description: `  
`　　echo the following policy to file"/sys/kernel/security/ima/policy" if the test still failed.`  
`　　measure func=FILE_CHECK mask=MAY_READ   `  
`　　measure func=FILE_CHECK mask=MAY_WRITE  `  

`　　The first element in the runtime measurement list, shown above, is the boot_aggregate. `  
`　　The boot_aggregate is a SHA1 hash over tpm registers 0-7, assuming a TPM chip exists, `  
`　　and zeroes, if the TPM chip does not exist. `   

`IMA re-measuring files:   `  
`　　Part of the TCG requirement is that all Trusted Computing Base (TCB) files be measured,. `   
`　　and re-measured if the file has changed, before reading/executing the file. `  
`　　IMA detects file changes based on i_version. To re-measure a file after it has changed, `  
`　　the filesystem must be mounted with i_version support.`  

### SWAP related
`Before Test Start`  
`1. $ dd if=/dev/zero  of=./swapfile bs=1M count=2048`  
`2. $ mkswap ./swapfile`  
`3. $ swapon ./swapfile`  

`Test End`  
`1. $ swapoff ./swapfile`  

### LTP installed on the target
`Description: `  
`　　Some test need modules which were built with LTP source code.`  
`　　Those modules cannot be built in jenkins(cross-compile environment)`  
`　　because they need kernel build environment.`    
`　　So, the LTP should be installed on the target first with modules pre-built`    
`　　and just use the modules directly during testing those cases.`    

`How to build the LTP related modules:(2 ways)`  
`　　1. Build the modules manually and copy to the target.`  
`　　2. Build the LTP within yocto which should be installed to the rootfs.`   
`　　　# About the second way, LTP cannot be built with modules`   
`　　　# within yocto which need to be fixed.`   

### TESTSET: network_commands
`Description: `  
`　　1. apply my patch(ssh_setup).`  
`　　2. run the script named "script_network_commands.sh"`  
`　　　2.1 the script: used to add a file "/etc/ftpusers"`  
`　　　2.2 the script: write "root" into the configuration file "/etc/ftpusers"`  

1. CGROUP

2. NUMA

3. TIRPC

4. PM

5. Syscalls

6. DMA

tmp:(need introduced one by one)
01. syscalls
02. mm
03. admin_tools
04. commands
05. controllers
06. cpuhotplug
07. ima
08. kernel_misc
09. ltplite
10. modules
11. net.features
12. net.ipv6
13. net.nfs
14. net.rpc
15. net.tcp_cmds
16. net_stress.multicast
17. net_stress.route
18. network_commands
19. rpc_tests
20. stress.part3
21. tirpc_tests
