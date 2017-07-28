The tools/kernel-config will be built into agl-platform-demo-qa(still try now...), so, it's no need for you to read this page if you're using agl-platform-demo-qa.  
This page only for people who using other distribution except agl-platform-demo-qa.

There are 79 testsets in LTP which exist under folder named "runtest".  
Now, each testset was introduced in this page about the kernel configuration and necessary packages.
  
If you want more, please refer to: [[PACKAGES_LIST](https://github.com/liuwaylong/ltp/wiki/T_PACKAGES_LIST)]
 [[KERNEL_CONFIG_ALL](https://github.com/liuwaylong/ltp/wiki/T_KERNEL_CONFIG_DB)]

1. can  
`CONFIG_CAN_VCAN=m`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)  
1. dma_thread_diotest  
`just skip this testset.`[Reason](https://github.com/linux-test-project/ltp/issues/63)  
1. containers  
`CONFIG_VETH=m`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_IPV6*=y`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)   
1. filecaps  
`libcap`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
1. cap_bounds  
`libcap`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)  
1. dio  
`dio04 cannot PASS`[ Reason](xxx)  
`dio10 cannot PASS`[ Reason](xxx)    
1. fs  
`CONFIG_QFMT_V1=m`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_QFMT_V2=m`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_ISO9660_FS=m`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`e2fsprogs`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)     
`mkisofs`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
1. fs_ext4  
`e2fsprogs`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)   
[Target setup](https://github.com/liuwaylong/ltp/wiki/Special-Tests-Introduction#need-big-block-devices--5gb)   
1. fs_readonly  
`e2fsprogs`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
1. hugetlb  
`hugeshmat04 cannot PASS`  
1. hyperthreading  
`ht_interrupt cannot PASS`  
1. ima  
`CONFIG_IMA=y`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`auditd`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)   
[Target setup](https://github.com/liuwaylong/ltp/wiki/Special-Tests-Introduction/_edit#ima-setup) 
1. input  
`CONFIG_INPUT_UINPUT=y`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
1. admin_tools  
`CONFIG_EXT3_FS_POSIX_ACL=y`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`at`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)  
`crond`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`expect`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)   
1. commands  
`CONFIG_XFS_FS=m`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_NTFS_FS=m`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)   
`CONFIG_MINIX_FS=m`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)      
`gcc`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`cron`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`gzip`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`e2fsprogs`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`dosfstools`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`ntfs`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`btrfs-tools`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`LTP`[Description](https://github.com/liuwaylong/ltp/wiki/Special-Tests-Introduction/_edit#ltp-installed-on-target)        
`logrotate`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`libpopt-dev`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`cpio`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)     
`unzip`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`which`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`xfsprogs`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`exfat-utils`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`fuse-exfat`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`ntfs-3g-ntfsprogs`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
1. controllers  
`CONFIG_CGROUPS=y  `[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_CGROUP_DEBUG=y `[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_CGROUP_CPUACCT=y  `[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_CGROUP_FREEZER=y  `[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_CGROUP_DEVICE=y  `[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_CGROUP_NET_CLASSID=y  `[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_BLK_CGROUP=y  `[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_CGROUP_PERF=y  `[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_CGROUP_NS=y  `[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_CPUSETS=y  `[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_GROUP_SCHED=y  `[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_CGROUP_SCHED=y  `[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_CGROUP_MEM_RES_CTLR=y  `[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_LOCKDEP=y`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)     
1. kernel_misc  
`CONFIG_ZRAM=m`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_LOCK_TORTURE_TEST=m`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_TORTURE_TEST=m`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`LTP`[Description](https://github.com/liuwaylong/ltp/wiki/Special-Tests-Introduction/_edit#ltp-installed-on-target)        
1. ltplite  
`e2fsprogs`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`libattr1-dev`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`libkeyutils-dev`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
[Target setup](https://github.com/liuwaylong/ltp/wiki/Special-Tests-Introduction#need-big-block-devices--500mb)  
1. mm  
[Target setup](https://github.com/liuwaylong/ltp/wiki/Special-Tests-Introduction/_edit#swap-related)
1. modules  
`LTP`[Description](https://github.com/liuwaylong/ltp/wiki/Special-Tests-Introduction/_edit#ltp-installed-on-target)    
1. net.features  
`CONFIG_NET_SCHED=y`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_NET_SCH_NETEM=m  `[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_TCP_CONG_DCTCP=m  `[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_IPV6_GRE=m  `[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_IPV6_TUNNEL=m  `[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)     
`CONFIG_INET_TUNNEL=y  `[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)     
`CONFIG_NET_IP_TUNNEL=y  `[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)     
`CONFIG_NET_UDP_TUNNEL=y  `[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)      
`CONFIG_VLAN_8021Q=m  `[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)   
`CONFIG_GARP=m  `[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)   
`CONFIG_MRP=m  `[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_INET_TCP_DIAG=m  `[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_INET_UDP_DIAG=m  `[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_INET_DIAG=y  `[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_VXLAN=y  `[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_VETH=m  `[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
1. net.ipv6  
`tcpdump`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`tracepath`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`dhcpd`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
1. net.ipv6_lib  
`CONFIG_IPV6*=y`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_INET6*=m`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
1. net.multicast  
`test server`[ Server](https://github.com/liuwaylong/ltp/wiki/Reference:-Setup-test-server)     
1. net.nfs  
`nfsd`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`rpc`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`test server`[ Server](https://github.com/liuwaylong/ltp/wiki/Reference:-Setup-test-server)     
1. net.rpc  
`rup`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`rpc`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`test server`[ Server](https://github.com/liuwaylong/ltp/wiki/Reference:-Setup-test-server)     
1. net.rpc_tests  
`rpc`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`test server`[ Server](https://github.com/liuwaylong/ltp/wiki/Reference:-Setup-test-server)      
1. net.sctp  
1. net.tcp_cmds  
``
1. net.tirpc_tests  
`rpc`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`test server`[ Server](https://github.com/liuwaylong/ltp/wiki/Reference:-Setup-test-server)      
1. net_stress.appl  
`lighttpd`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`vsftpd`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
1. net_stress.multicast  
`test server`[ Server](https://github.com/liuwaylong/ltp/wiki/Reference:-Setup-test-server)      
1. net_stress.route  
`test server`[ Server](https://github.com/liuwaylong/ltp/wiki/Reference:-Setup-test-server)   
1. network_commands  
`vsftpd`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
1. syscalls  
`e2fsprogs`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`libattr1-dev`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`libkeyutils-dev`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
[Target setup](https://github.com/liuwaylong/ltp/wiki/Special-Tests-Introduction#need-big-block-devices--500mb)  
1. tracing  
`CONFIG_FTRACE*=y`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
1. nptl  
1. pipes  
1. pty  
1. quickhit  
1. sched  
1. scsi_debug.part1  
1. securebits  
1. smack  
`CONFIG_SECURITY_SMACK=y`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_DEFAULT_SECURITY_SMACK=y`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_DEFAULT_SECURITY="smack"`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)   
[Target setup](https://github.com/liuwaylong/ltp/wiki/Special-Tests-Introduction#smack-setup)  
1. stress.part1  
`nfsd`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`rpc`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`test server`[ Server](https://github.com/liuwaylong/ltp/wiki/Reference:-Setup-test-server)    
1. stress.part3  
`e2fsprogs`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`libattr1-dev`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`libkeyutils-dev`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
[Target setup](https://github.com/liuwaylong/ltp/wiki/Special-Tests-Introduction#need-big-block-devices--500mb)  
1. stress.part2  
1. syscalls-ipc  
1. timers  
1. cpuhotplug   
1. connectors  
1. crashme  
1. cve  
1. fcntl-locktests   
1. fs_perms_simple  
1. fs_bind  
1. fsx  
1. io  
1. ipc  
1. ltp-aio-stress.part1  
1. ltp-aio-stress.part2  
1. ltp-aiodio.part1  
1. ltp-aiodio.part2  
1. ltp-aiodio.part3  
1. ltp-aiodio.part4  
1. lvm.part1  
1. lvm.part2  
1. math  
1. net_stress.broken_ip  
`CONFIG_VETH=m`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_IPV6*=y`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)   
1. net_stress.interface  
`CONFIG_VETH=m`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_IPV6*=y`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)   
1. net_stress.ipsec_icmp  
`CONFIG_VETH=m`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_IPV6*=y`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)   
1. net_stress.ipsec_tcp  
`CONFIG_VETH=m`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_IPV6*=y`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)   
1. net_stress.ipsec_udp  
`CONFIG_VETH=m`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_IPV6*=y`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)   
1. io_cd  
`Need CD` 
1. io_floppy  
`Need Floppy` 
1. numa  
`Need NUMA Architecture`  
1. tpm_tools  
`Need TPM Chip`  
1. power_management_tests  
`Not support arm/arm64`  
1. power_management_tests_exclusive  
`Not support arm/arm64`  
