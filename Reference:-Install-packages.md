If you have seen the page named "Introduction of Tests", you will know which kernel config should be set.  
We use test "cap_bounds" as the example in this chapter. In other words, suppose we want to do the test named "cap_bounds".  
According to page named "Introduction of Tests", we can know that "libcap" should be installed on the target.  

Now, we can rebuild the rootfs in which libcap installed.  
There are 3 ways to rebuild the target package.  

### 1. build with cross-compile  
>   If you want to build the kernel with cross-compile, the following things will be necessary.  
>   `1. Cross-compile environment`  

1.1 download the source code  
　　`$ wget https://www.kernel.org/pub/linux/libs/security/linux-privs/libcap2/libcap-2.25.tar.xz`  
　　or,  
　　`$ apt source libcap-dev`  
  
1.2 build the libs/tools  
　　`$ source TOOL_CHAIN_ENV`  
　　`$ ./configure --prefix=$PWD/release`  
　　`$ sudo make`  
　　`$ sudo make install`  
	
1.3 Copy the tools/libs to target.  
　　`$ rsync -rl $PWD/release/* root@TARGET_BOARD_IP:/`  

1.4 copy libs/tools to jenkins cross-compile sysroot  
　　`$ rsync -rl ./tmp/work/aarch64-agl-linux/libcap/2.24-r0/image/* USER_NAME@JENKINS_IP:/POKY_SYSROOT_PATH` 

### 2. build with yocto.  
>   If you want to build the kernel with yocto, the following things will be necessary.  
>   `1. yocto build env`  
  
1.1 build the target package directly  
　　`$ cd $(YOCTO_ROOT)`  
　　`$ source poky/oe-init-build-env`  
　　`$ bitbake -s | grep -i libcap`  
　　`# libcap			:2.24-r0`  
　　`# libcap-native 	:2.24-r0`  
　　`# libcap-ng			:0.7.3-r0`  
　　`# libcap-ng-native	:0.7.3-r0`  
　　`# nativesdk-libcap	:2.24-r0`  
　　`$ bitbake libcap`  
	
1.2 copy libs/tools to the rootfs  
　　`$ pwd`  
　　`# $(YOCTO_ROOT)/build`  
　　`$ rsync -rl ./tmp/work/aarch64-agl-linux/libcap/2.24-r0/image/* root@TARGET_BOARD_IP:/`  
	
1.3 copy libs/tools to jenkins cross-compile sysroot  
　　`$ rsync -rl ./tmp/work/aarch64-agl-linux/libcap/2.24-r0/image/* USER_NAME@JENKINS_IP:/POKY_SYSROOT_PATH`  
	
### 3. rebuild the rootfs with agl-demo-platform-qa  
　　# add your package name to variable $RDEPENDS_packagegroup-ivi-common-test-ltp in  
　　# file named $(YOCTO_ROOT)/meta-agl/meta-ivi-common/recipes-test/packagegroups/packagegroup-ivi-common-test.bb  
　　`$ bitbake agl-demo-platform-qa(To be verified)`  