1. keyutils -> cannot patch?  
$ vi /compile/liuwl/agl-dab-4.0.0/meta-intel-iot-security/meta-security-framework/recipes-security/keyutils/keyutils_1.5.8.bb  
SRC_URI_append_arm = " file://keyutils-arm-remove-m32-m64.patch"  

2. netkit-rpc & netkit-telnet 
aarch64-agl-linux-gcc  -march=armv8-a --sysroot=/compile/liuwl/agl-dab-4.0.0/build/tmp/sysroots/m3ulcb -O2 -pipe -g -feliminate-unused-debug-types -fdebug-prefix-map=/compile/liuwl/agl-dab-4.0.0/build/tmp/work/aarch64-agl-linux/netkit-rpc/0.17-r0=/usr/src/debug/netkit-rpc/0.17-r0 -fdebug-prefix-map=/compile/liuwl/agl-dab-4.0.0/build/tmp/sysroots/x86_64-linux= -fdebug-prefix-map=/compile/liuwl/agl-dab-4.0.0/build/tmp/sysroots/m3ulcb=  -fstack-protector-strong -pie -fpie -D_FORTIFY_SOURCE=2 -Wformat -Wformat-security -Werror=format-security rpc_scan.c  
"-Wformat-security -Werror=format-security" in file "./tmp/work/aarch64-agl-linux/netkit-rpc/0.17-r0/netkit-rpc-0.17/MCONFIG"  

3. xfsprogs -> in blacklist?   
$ bitbake xfsprogs  
Loading cache: 100% |########################################################################################| Time: 0:00:00  
Loaded 2973 entries from dependency cache.  
WARNING: No bb files matched BBFILE_PATTERN_agl-distro '^/compile/liuwl/agl-dab-4.0.0/meta-agl/meta-agl-distro/'
ERROR: Nothing PROVIDES 'xfsprogs'  
ERROR: xfsprogs was skipped: Recipe is blacklisted: BROKEN: Needs upgrade to 4.5.0 version to be compatible with Kernel uapi changes from 4.5  
Summary: There was 1 WARNING message shown.  
Summary: There was 1 ERROR message shown, returning a non-zero exit code.  

4. cannot do_rootfs -> netkit-rsh  
ERROR: agl-demo-platform-qa-1.0-r0 do_rootfs: Unable to install packages. Command '/compile/liuwl/agl-dab-4.0.0/build/tmp/sysroots/x86_64-linux/usr/bin/smart --log-level=warning --data-dir=/compile/liuwl/agl-dab-4.0.0/build/tmp/work/m3ulcb-agl-linux/agl-demo-platform-qa/1.0-r0/rootfs/var/lib/smart install -y smartpm@aarch64 omx-user-module@m3ulcb run-postinsts@all packagegroup-core-tools-profile@m3ulcb kernel-module-pvrsrvkm@m3ulcb libqt5websockets-qmlplugins@aarch64 kernel-module-vspm-if@m3ulcb psplash@aarch64 weston-bin@aarch64 packagegroup-agl-devel@all rpm@aarch64 qtwebkit@aarch64 packagegroup-core-eclipse-debug@all packagegroup-ivi-common-test@all  packagegroup-core-ssh-openssh@all qtwebkit-examples-examples@aarch64 packagegroup-agl-demo-platform@all screen@aarch64 kernel-module-vsp2@m3ulcb packagegroup-core-tools-debug@all packagegroup-agl-demo-platform-qa@all  libqt5websockets5@aarch64 kernel-modules@m3ulcb' returned 1:  
Loading cache...  
Updating cache...               ######################################## [100%]  
Computing transaction...error: Can't install packagegroup-ivi-common-test-ltp-1.0-r0@all: no package provides netkit-rsh  
ERROR: agl-demo-platform-qa-1.0-r0 do_rootfs: Function failed: do_rootfs  
ERROR: Logfile of failure stored in: /compile/liuwl/agl-dab-4.0.0/build/tmp/work/m3ulcb-agl-linux/agl-demo-platform-qa/1.0-r0/temp/log.do_rootfs.8776  
ERROR: Task (/compile/liuwl/agl-dab-4.0.0/meta-agl-demo/recipes-platform/images/agl-demo-platform-qa.bb:do_rootfs) failed with exit code '1'  
NOTE: Tasks Summary: Attempted 7528 tasks of which 7522 didn't need to be rerun and 1 failed.  
Summary: 1 task failed:  
  /compile/liuwl/agl-dab-4.0.0/meta-agl-demo/recipes-platform/images/agl-demo-platform-qa.bb:do_rootfs  