1. keyutils -> cannot patch?    
`$ vi /compile/liuwl/agl-dab-4.0.0/meta-intel-iot-security/meta-security-framework/recipes- security/keyutils/keyutils_1.5.8.bb  `  
`SRC_URI_append_arm = " file://keyutils-arm-remove-m32-m64.patch"  `  

2. netkit-rpc & netkit-telnet   
`aarch64-agl-linux-gcc  -march=armv8-a --sysroot=/compile/liuwl/agl-dab-4.0.0/build/tmp/sysroots/m3ulcb -O2 -pipe -g -feliminate-unused-debug-types -fdebug-prefix-map=/compile/liuwl/agl-dab-4.0.0/build/tmp/work/aarch64-agl-linux/netkit-rpc/0.17-r0=/usr/src/debug/netkit-rpc/0.17-r0 -fdebug-prefix-map=/compile/liuwl/agl-dab-4.0.0/build/tmp/sysroots/x86_64-linux= -fdebug-prefix-map=/compile/liuwl/agl-dab-4.0.0/build/tmp/sysroots/m3ulcb=  -fstack-protector-strong -pie -fpie -D_FORTIFY_SOURCE=2 -Wformat -Wformat-security -Werror=format-security rpc_scan.c  `  
`"-Wformat-security -Werror=format-security" in file "./tmp/work/aarch64-agl-linux/netkit-rpc/0.17-r0/netkit-rpc-0.17/MCONFIG" `   

3. xfsprogs -> in blacklist?    
`$ bitbake xfsprogs  `  
`Loading cache: 100% |########################################################################################| Time: 0:00:00  `  
`Loaded 2973 entries from dependency cache.  `  
`WARNING: No bb files matched BBFILE_PATTERN_agl-distro '^/compile/liuwl/agl-dab-4.0.0/meta-agl/meta-agl-distro/'`
`ERROR: Nothing PROVIDES 'xfsprogs'  `  
`ERROR: xfsprogs was skipped: Recipe is blacklisted: BROKEN: Needs upgrade to 4.5.0 version to be compatible with Kernel uapi changes from 4.5  `  
`Summary: There was 1 WARNING message shown.  `  
`Summary: There was 1 ERROR message shown, returning a non-zero exit code.  `  

4. cannot do_rootfs -> netkit-rsh    
`ERROR: agl-demo-platform-qa-1.0-r0 do_rootfs: Unable to install packages. Command '/compile/liuwl/agl-dab-4.0.0/build/tmp/sysroots/x86_64-linux/usr/bin/smart --log-level=warning --data-dir=/compile/liuwl/agl-dab-4.0.0/build/tmp/work/m3ulcb-agl-linux/agl-demo-platform-qa/1.0-r0/rootfs/var/lib/smart install -y smartpm@aarch64 omx-user-module@m3ulcb run-postinsts@all packagegroup-core-tools-profile@m3ulcb kernel-module-pvrsrvkm@m3ulcb libqt5websockets-qmlplugins@aarch64 kernel-module-vspm-if@m3ulcb psplash@aarch64 weston-bin@aarch64 packagegroup-agl-devel@all rpm@aarch64 qtwebkit@aarch64 packagegroup-core-eclipse-debug@all packagegroup-ivi-common-test@all  packagegroup-core-ssh-openssh@all qtwebkit-examples-examples@aarch64 packagegroup-agl-demo-platform@all screen@aarch64 kernel-module-vsp2@m3ulcb packagegroup-core-tools-debug@all packagegroup-agl-demo-platform-qa@all  libqt5websockets5@aarch64 kernel-modules@m3ulcb' returned 1:  `  
`Loading cache...  `  
`Updating cache...               ######################################## [100%]  `  
`Computing transaction...error: Can't install packagegroup-ivi-common-test-ltp-1.0-r0@all: no package provides netkit-rsh  `  
`ERROR: agl-demo-platform-qa-1.0-r0 do_rootfs: Function failed: do_rootfs  `  
`ERROR: Logfile of failure stored in: /compile/liuwl/agl-dab-4.0.0/build/tmp/work/m3ulcb-agl-linux/agl-demo-platform-qa/1.0-r0/temp/log.do_rootfs.8776  `  
`ERROR: Task (/compile/liuwl/agl-dab-4.0.0/meta-agl-demo/recipes-platform/images/agl-demo-platform-qa.bb:do_rootfs) failed with exit code '1'  `  
`NOTE: Tasks Summary: Attempted 7528 tasks of which 7522 didn't need to be rerun and 1 failed.  `
`Summary: 1 task failed:  `  
  `/compile/liuwl/agl-dab-4.0.0/meta-agl-demo/recipes-platform/images/agl-demo-platform-qa.bb:do_rootfs`    


1. keyutils -> cannot patch?   
`$ vi /compile/liuwl/agl-dab-4.0.0/meta-intel-iot-security/meta-security-framework/recipes-security/keyutils/keyutils_1.5.8.bb  `  
`SRC_URI_append_arm = " file://keyutils-arm-remove-m32-m64.patch"  `  
`不了解Yocto的具体原理，所以`  
  `1) SRC_URI_append_arm这个只有arm变量有值的时候才会使用file://keyutils-arm-remove-m32-m64.patch这个patch吗？`  
    `〉如果你的arch使用的是arm的话，这个patch就是使能的状态。其他arch，不会使用这个patch。`  
  `2) arm这个变量需要我某个配置文件里面单独进行设置？`  
    `〉这个要看的你的machine文件，如果你是继承的arm的machine文件的配置的话，这个变量不需要额外进行声明。`  

2. netkit-rpc & netkit-telnet  
`aarch64-agl-linux-gcc  -march=armv8-a --sysroot=/compile/liuwl/agl-dab-4.0.0/build/tmp/sysroots/m3ulcb -O2 -pipe -g -feliminate-unused-debug-types -fdebug-prefix-map=/compile/liuwl/agl-dab-4.0.0/build/tmp/work/aarch64-agl-linux/netkit-rpc/0.17-r0=/usr/src/debug/netkit-rpc/0.17-r0 -fdebug-prefix-map=/compile/liuwl/agl-dab-4.0.0/build/tmp/sysroots/x86_64-linux= -fdebug-prefix-map=/compile/liuwl/agl-dab-4.0.0/build/tmp/sysroots/m3ulcb=  -fstack-protector-strong -pie -fpie -D_FORTIFY_SOURCE=2 -Wformat -Wformat-security -Werror=format-security rpc_scan.c  `  
`"-Wformat-security -Werror=format-security" in file "./tmp/work/aarch64-agl-linux/netkit-rpc/0.17-r0/netkit-rpc-0.17/MCONFIG"`  
`错误是因为"-Werror=format-security"，在configure的时候生成的MCONFIG就包含了"-Werror=format-security"，然后导致编译时遇到此类警告并终止编译。`  
`你们有遇到此类错误吗？有比较好的解决方法吗？`  
  `〉我没遇到过。但是你可以搜一下poky目录，有很多修正类似问题的patch,你可以参照着修正一下这个问题。`  

3. xfsprogs -> in blacklist?    
`$ bitbake xfsprogs  `  
`Loading cache: 100% |########################################################################################| Time: 0:00:00  `  
`Loaded 2973 entries from dependency cache.  `  
`WARNING: No bb files matched BBFILE_PATTERN_agl-distro '^/compile/liuwl/agl-dab-4.0.0/meta-agl/meta-agl-distro/'`
`ERROR: Nothing PROVIDES 'xfsprogs'  `  
`ERROR: xfsprogs was skipped: Recipe is blacklisted: BROKEN: Needs upgrade to 4.5.0 version to be compatible with Kernel uapi changes from 4.5  `  
`Summary: There was 1 WARNING message shown.  `  
`Summary: There was 1 ERROR message shown, returning a non-zero exit code.  `  
`这个就是报这个错误，能强制编译吗？`  
 
  `〉有出错信息怎么强制编译？ 看错误信息的话，应该是agl-distro依赖xfsprogs，但是你们又把xfsprogs拖到了blacklist里了，导致依赖错误。`  

4. cannot do_rootfs -> netkit-rsh   
`ERROR: agl-demo-platform-qa-1.0-r0 do_rootfs: Unable to install packages. Command '/compile/liuwl/agl-dab-4.0.0/build/tmp/sysroots/x86_64-linux/usr/bin/smart --log-level=warning --data-dir=/compile/liuwl/agl-dab-4.0.0/build/tmp/work/m3ulcb-agl-linux/agl-demo-platform-qa/1.0-r0/rootfs/var/lib/smart install -y smartpm@aarch64 omx-user-module@m3ulcb run-postinsts@all packagegroup-core-tools-profile@m3ulcb kernel-module-pvrsrvkm@m3ulcb libqt5websockets-qmlplugins@aarch64 kernel-module-vspm-if@m3ulcb psplash@aarch64 weston-bin@aarch64 packagegroup-agl-devel@all rpm@aarch64 qtwebkit@aarch64 packagegroup-core-eclipse-debug@all packagegroup-ivi-common-test@all  packagegroup-core-ssh-openssh@all qtwebkit-examples-examples@aarch64 packagegroup-agl-demo-platform@all screen@aarch64 kernel-module-vsp2@m3ulcb packagegroup-core-tools-debug@all packagegroup-agl-demo-platform-qa@all  libqt5websockets5@aarch64 kernel-modules@m3ulcb' returned 1:  `  
`Loading cache...  `  
`Updating cache...               ######################################## [100%]  `  
`Computing transaction...error: Can't install packagegroup-ivi-common-test-ltp-1.0-r0@all: no package provides netkit-rsh  `  
`ERROR: agl-demo-platform-qa-1.0-r0 do_rootfs: Function failed: do_rootfs  `  
`ERROR: Logfile of failure stored in: /compile/liuwl/agl-dab-4.0.0/build/tmp/work/m3ulcb-agl-linux/agl-demo-platform-qa/1.0-r0/temp/log.do_rootfs.8776  `  
`ERROR: Task (/compile/liuwl/agl-dab-4.0.0/meta-agl-demo/recipes-platform/images/agl-demo-platform-qa.bb:do_rootfs) failed with exit code '1'  `  
`NOTE: Tasks Summary: Attempted 7528 tasks of which 7522 didn't need to be rerun and 1 failed.  `  
`Summary: 1 task failed:  `  
  `/compile/liuwl/agl-dab-4.0.0/meta-agl-demo/recipes-platform/images/agl-demo-platform-qa.bb:do_rootfs  `  
`"netkit-rsh"这个包能编译过，但是做成rootfs的时候报上述的错误。`  
`不知道有没有什么好的解决方法？`  

  `〉 看错误信息的话，应该是netkit-rsh这个包没有做成。你再确认一下这个包真的做成了？或者做成了，但是是空包？导致它不会被安装？`  

5. 包依赖内核config的问题  
`现在知道A包依赖B包是怎么处理的，但是现在有个依赖就是：`  
`A包依赖内核的B配置项(如：CONFIG_IPV6)， `   
`在根文件系统不含A包（或者是A packagegroup）时，不想要此配置项；而此包放进rootfs时，想重编内核添加此配置项。`  
`这个不知道有没有什么好的做法？要根据什么变量来判断吗？`  
 
  `〉 这个问题没看懂？ 到底要不要把A放进去？你的目的是什么？`  

6. 关于编译meta-toolchain  
`如果想要交叉编译器使用的sysroot和编译出的rootfs保持一致。`  
`如：rootfs里面放入了libcap一些动态库和头文件，想在编译出的交叉工具链也含有这个，需要额外做什么配置吗？ `  
   `〉可以在使用编译器的时候将rootfs的目录通过参数传递给编译器。例如：`  
      `${CC} --sysroot=${rootfs_dir}`  


`RDEPENDS_packagegroup-ivi-common-test-ltp += " \`  
    `initscripts-functions bind-utils binutils \`  
    `cronie dnsmasq expect inetutils-ftp inetutils-rsh \`   
    `iptables logrotate net-tools sysstat tcpdump vsftpd \`  
    `lighttpd audit autoconf automake bind btrfs-tools \`  
    `cmake cpio cronie dosfstools e2fsprogs exfat-utils \`  
    `expect fuse-exfat gcc glibc grep gzip hdparm \`  
    `inetutils iproute2 iputils libaio libcap \`  
    `libevent libmpc libnfsidmap libpam libtirpc lvm2 \`  
    `lzo m4 make mpfr net-tools nfs-utils ntfs-3g-ntfsprogs \`  
    `ossp-uuid parted perl quota rpcbind sudo tar tcl tcpdump \`  
    `tcp-wrappers traceroute unzip util-linux which  \`  
    `xinetd zip zlib netkit-ftp auditd \`  
    `netkit-rusers-server netkit-rusers-client \`  
    `netkit-rsh-server netkit-rsh-client \`  
    `netkit-rwho-server netkit-rwho-client \`  
    `"`

`CONFIG_QFMT_V1=m  `  
`CONFIG_QFMT_V2=m  `  
`CONFIG_ISO9660_FS=m  `  
`CONFIG_CGROUP_NET_PRIO=y  `  
`CONFIG_CGROUP_NET_CLASSID=y  `  
`CONFIG_VXLAN  `  
`CONFIG_INET_UDP_DIAG  `  
`CONFIG_NET_SCHED  `  
`CONFIG_DUMMY=m  `  

tracing:    
`CONFIG_FUNCTION_TRACER=y  `  
`CONFIG_STACK_TRACER  `  

veth:(ipv6 ... tcp)    
`NETFILTER_NETLINK=m  `  
`CONFIG_NETLINK_DIAG=y `   

isec_icmp:    
`CONFIG_INET_AH=m  `  
`CONFIG_INET_ESP=m  `  

`CONFIG_ZRAM=m  `  
`CONFIG_ZRAM_LZ4_COMPRESS=y `   
  
isec_tcp:    
`CONFIG_CRYPTO_SHA512=m  `  
`CONFIG_CRYPTO_RMD160=m  `  
`CONFIG_CRYPTO_BLOWFISH=m  `  
`CONFIG_CRYPTO_BLOWFISH_COMMON=m  `  
`CONFIG_CRYPTO_TWOFISH=m  `  
`CONFIG_CRYPTO_TWOFISH_COMMON=m  `  

isec_udp:     
`CONFIG_CRYPTO_CAMELLIA=m  `  
`CONFIG_CRYPTO_CAST_COMMON=m  `  
`CONFIG_CRYPTO_CAST5=m  `  
`CONFIG_CRYPTO_SERPENT=m  `  

LTP built with modules:  
`cd ./testcases/kernel/module/delete_module/`    
`make -C ${STAGING_KERNEL_BUILDDIR} M=$PWD modules`    
`cd -`  
`make -C ${STAGING_KERNEL_BUILDDIR} M=$(pwd)/testcases/kernel/module/delete_module/ modules`  
`make -C ${STAGING_KERNEL_BUILDDIR} M=$(pwd)/testcases/kernel/firmware/fw_load_kernel/ modules`  
`make -C ${STAGING_KERNEL_BUILDDIR} M=$(pwd)/testcases/kernel/device-drivers/acpi/ modules`  
`make -C ${STAGING_KERNEL_BUILDDIR} M=$(pwd)/testcases/kernel/device-drivers/block/block_dev_kernel/ modules`  
`make -C ${STAGING_KERNEL_BUILDDIR} M=$(pwd)/testcases/kernel/device-drivers/uaccess/ modules`   
`#make -C ${STAGING_KERNEL_BUILDDIR} M=$(pwd)/testcases/commands/insmod/ modules`   
./testcases/kernel/device-drivers/tbio/tbio_kernel/   
./testcases/kernel/device-drivers/pci/tpci_kernel/  

Copy modules to "/tmp/jta.LTP/target_bin/testcases/bin" from "/opt/ltp/"  
`cp $(find /opt/ltp/ -name *.ko) /tmp/jta.LTP/target_bin/testcases/bin`  

Net_stress.appl：  
`mkdir /root`  
`mkdir /var/lib/ftp`  
`chmod 755 /var/ftp`  
`code: vsftpd.conf & -> /etc/vsftpd.conf &; or "anon_root=/var/ftp" >> vaftpd.conf`  
`echo "server.use-ipv6=\"enable\"" >> /etc/lighttpd.conf`    

net_stress.multicast:(run the command below on test-server)  
`echo 21299200 > /proc/sys/net/core/wmem_default`  

controllers:  
`About the umount-script, cannot umount cpu,cpuacct if it cannot umounted clearly?`    

admin_tools:  
`rmdir /var/spool/cron/`  
`mkdir /var/spool/cron/`  
`chmod -R 777 /var/spool/cron/`  

`1000-2000; error kernel config`  
`-> 1. test delete 1000-1500; building~ (build error not occurred)`  
`-> 2. test delete 1000-1200; building~ (build error occurred)`  
`-> 3. test delete 1200-1300; building~ (build error not occurred)`  
`-> 4. test delete 1200-1250; building~ (build error occurred)`  
`-> 5. test delete 1250-1270; building~ (build error not occurred)`  


while read dir; do	
	dir_bak=${dir%=*}
	grep $dir_bak config_db >> /dev/null
	if [ $? -eq 0 ]; then
		echo $dir >> ./config_common
		echo $dir
	fi		
done < config_m3_yes