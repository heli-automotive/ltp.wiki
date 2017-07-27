There are 79 testsets in LTP which exist under folder named "runtest".  
Now, each testset was introduced in this page about the kernel configuration and necessary packages.

* can  
`CONFIG_CAN_VCAN=m`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)  
* dma_thread_diotest  
`just skip this testset.`[Reason](https://github.com/linux-test-project/ltp/issues/63)  
* containers  
`CONFIG_VETH=m`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
* admin_tools  
`CONFIG_EXT3_FS_POSIX_ACL=y`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`at`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)  
`crond`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
* cap_bounds  
`libcap`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)  
* commands  
`gcc`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`cron`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`gzip`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`e2fsprogs`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`dosfstools`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`ntfs`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`btrfs-tools`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`LTP`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
* controllers  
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
* dio  
`dio04 cannot PASS`[ Reason](xxx)  
`dio10 cannot PASS`[ Reason](xxx)    
* filecaps  
`libcap`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
* fs  
`CONFIG_QFMT_V1=m`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_QFMT_V2=m`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_ISO9660_FS=m`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`e2fsprogs`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)     
`mkisofs`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
* fs_ext4  
`e2fsprogs`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)   
* fs_readonly  
`e2fsprogs`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
* hugetlb  
`hugeshmat04 cannot PASS`  
* hyperthreading  
`ht_interrupt cannot PASS`  
* ima  
`CONFIG_IMA=y`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`auditd`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
* input  
`CONFIG_INPUT_UINPUT=y`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
* kernel_misc  
`CONFIG_ZRAM=m`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_LOCK_TORTURE_TEST=m`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_TORTURE_TEST=m`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`LTP`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
* ltplite  
`e2fsprogs`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`libattr1-dev`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`libkeyutils-dev`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
* mm  
`After set overcommit_ratio=0, the CommitLimit changes to 0.`  
`CommitLimit = SWAP + MemTotal*overcommit_ratio/100 (but it should works only when overcommit_ratio=2)`  
`CommitLimit = physical-mem * overcommit_ratio(default: 50%, this case:0% ) + swap;`  
`$ dd if=/dev/zero  of=./swapfile bs=1M count=2048`  
`$ mkswap ./swapfile`  
`$ swapon ./swapfile`  
* modules  
`LTP`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
* net.features  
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
* net.ipv6  
`tcpdump`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`tracepath`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`dhcpd`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
* net.ipv6_lib  
`CONFIG_IPV6*=y`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
`CONFIG_INET6*=m`[ Kernel](https://github.com/liuwaylong/ltp/wiki/Reference:-Configure-the-kernel)    
* net.multicast  
`test server`[ Server](https://github.com/liuwaylong/ltp/wiki/Reference:-Setup-test-server)     
* net.nfs  
`nfsd`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`rpc`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`test server`[ Server](https://github.com/liuwaylong/ltp/wiki/Reference:-Setup-test-server)     
* net.rpc  
`rup`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`rpc`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`test server`[ Server](https://github.com/liuwaylong/ltp/wiki/Reference:-Setup-test-server)     
* net.rpc_tests  
`rpc`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`test server`[ Server](https://github.com/liuwaylong/ltp/wiki/Reference:-Setup-test-server)      
* net.sctp  
* net.tcp_cmds  
* net.tirpc_tests  
`rpc`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`test server`[ Server](https://github.com/liuwaylong/ltp/wiki/Reference:-Setup-test-server)      
* net_stress.appl  
`lighttpd`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
`vsftpd`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
* net_stress.multicast  
`test server`[ Server](https://github.com/liuwaylong/ltp/wiki/Reference:-Setup-test-server)      
* net_stress.route  
`test server`[ Server](https://github.com/liuwaylong/ltp/wiki/Reference:-Setup-test-server)   
* network_commands  
`vsftpd`[ Package](https://github.com/liuwaylong/ltp/wiki/Reference:-Install-packages)    
* nptl  
* numa  
* pipes  
* power_management_tests  
* power_management_tests_exclusive  
* pty  
* quickhit  
* sched  
* scsi_debug.part1  
* securebits  
* smack  
* stress.part1  
* stress.part2  
* stress.part3  
* syscalls  
* syscalls-ipc  
* timers  
* tpm_tools  
* tracing  
* cpuhotplug   
* connectors  
* crashme  
* cve  
* fcntl-locktests   
* fs_perms_simple  
* fs_bind  
* fsx  
* io  
* io_cd  
* io_floppy  
* ipc  
* ltp-aio-stress.part1  
* ltp-aio-stress.part2  
* ltp-aiodio.part1  
* ltp-aiodio.part2  
* ltp-aiodio.part3  
* ltp-aiodio.part4  
* lvm.part1  
* lvm.part2  
* math  
* net_stress.broken_ip  
* net_stress.interface  
* net_stress.ipsec_icmp  
* net_stress.ipsec_tcp  
* net_stress.ipsec_udp  

Refer to page: M3_CONFIG_SETTING fot more detail.
