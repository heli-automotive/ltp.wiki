## Introduction of each testset 
There are 79 testsets in LTP which exist under folder named "runtest".  
Now, each testset was introduced in this page about the kernel configuration and necessary packages.

* can  
`CONFIG_CAN_VCAN=m`  
* dma_thread_diotest  
`just skip this testset. Refer to URL:"https://github.com/linux-test-project/ltp/issues/63"`  
* containers  
`CONFIG_VETH=m`  
* cpuhotplug   
* admin_tools  
`CONFIG_EXT3_FS_POSIX_ACL=y`  
`at`  
`cron`  
* cap_bounds  
`libcap`[jenkins](www.baidu.com)
* commands  
`gcc`  
`cron`  
`gzip`  
`e2fsprogs`  
`dosfstools`  
`ntfs`  
`btrfs-tools`  
`LTP`  
* controllers  
`CONFIG_CGROUPS=y  `  
`CONFIG_CGROUP_DEBUG=y `  
`CONFIG_CGROUP_CPUACCT=y  `  
`CONFIG_CGROUP_FREEZER=y  `  
`CONFIG_CGROUP_DEVICE=y  `  
`CONFIG_CGROUP_NET_CLASSID=y  `  
`CONFIG_BLK_CGROUP=y  `  
`CONFIG_CGROUP_PERF=y  `  
`CONFIG_CGROUP_NS=y  `  
`CONFIG_CPUSETS=y  `  
`CONFIG_GROUP_SCHED=y  `  
`CONFIG_CGROUP_SCHED=y  `  
`CONFIG_CGROUP_MEM_RES_CTLR=y  `  
`CONFIG_LOCKDEP=y`   
* connectors  
* crashme  
* cve  
* dio  
`dio04 cannot PASS`[ Reason](www.baidu.com)  
`dio10 cannot PASS`[ Reason](www.baidu.com)    
* fcntl-locktests  
* filecaps  
`libcap`  
* fs  
`CONFIG_QFMT_V1=m`  
`CONFIG_QFMT_V2=m`  
`CONFIG_ISO9660_FS=m`  
`e2fsprogs`   
`mkisofs`  
* fs_bind  
* fs_ext4  
`e2fsprogs`  
* fs_perms_simple  
* fs_readonly  
`e2fsprogs`  
* fsx  
* hugetlb  
`hugeshmat04 cannot PASS`  
* hyperthreading  
`ht_interrupt cannot PASS`  
* ima  
`CONFIG_IMA=y`  
`auditd`  
* input  
`CONFIG_INPUT_UINPUT=y`  
* io  
* io_cd  
* io_floppy  
* ipc  
* kernel_misc  
`CONFIG_ZRAM=m`  
`CONFIG_LOCK_TORTURE_TEST=m`  
`CONFIG_TORTURE_TEST=m`  
`LTP`  
* ltp-aio-stress.part1  
* ltp-aio-stress.part2  
* ltp-aiodio.part1  
* ltp-aiodio.part2  
* ltp-aiodio.part3  
* ltp-aiodio.part4  
* ltplite  
`e2fsprogs`  
`libattr1-dev`  
`libkeyutils-dev`  
* lvm.part1  
* lvm.part2  
* math  
* mm  
`After set overcommit_ratio=0, the CommitLimit changes to 0.`  
`CommitLimit = SWAP + MemTotal*overcommit_ratio/100 (but it should works only when overcommit_ratio=2)`  
`CommitLimit = physical-mem * overcommit_ratio(default: 50%, this case:0% ) + swap;`  
`$ dd if=/dev/zero  of=./swapfile bs=1M count=2048`  
`$ mkswap ./swapfile`  
`$ swapon ./swapfile`  
* modules  
`LTP`  
* net.features
`CONFIG_NET_SCHED=y`
`CONFIG_NET_SCH_NETEM=m  `
`tcp_dctcp              16384  5`  
`sch_netem              20480  1`  
`ip6_gre                28672  0`  
`ip6_tunnel             32768  1 ip6_gre`  
`tunnel6                16384  1 ip6_tunnel`  
`8021q                  32768  0`  
`garp                   16384  1 8021q`  
`mrp                    20480  1 8021q`  
`tcp_diag               16384  0`  
`udp_diag               16384  0`  
`inet_diag              20480  2 tcp_diag,udp_diag`  
`vxlan                  49152  0`  
`ip6_udp_tunnel         16384  1 vxlan`  
`udp_tunnel             16384  1 vxlan`  
`veth                   16384  0`  
* net.ipv6  
`tcpdump`  
`tracepath`  
`dhcpd`  
* net.ipv6_lib  
`CONFIG_IPV6*=y`  
`CONFIG_INET6*=m`  
* net.multicast  
`test server`  
* net.nfs  
`nfsd`  
`rpc`  
`test server`  
* net.rpc  
`rup`  
`rpc`  
`test server`  
* net.rpc_tests 
`rpc`  
`test server`   
* net.sctp  
* net.tcp_cmds  
* net.tirpc_tests  
`rpc`  
`test server`   
* net_stress.appl  
`lighttpd`  
`vsftpd`  
* net_stress.broken_ip  
* net_stress.interface  
* net_stress.ipsec_icmp  
* net_stress.ipsec_tcp  
* net_stress.ipsec_udp  
* net_stress.multicast  
`test server`   
* net_stress.route  
`test server`   
* network_commands  
`vsftpd`  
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
