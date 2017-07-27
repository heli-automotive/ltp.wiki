If you have seen the page named "Introduction of Tests", you will know which kernel config should be set. 
 
We use test "can" as the example in this chapter. In other words, suppose we want to do the test named "can".  
According to page named "Introduction of Tests", we can know that "CONFIG_CAN_VCAN=m" should be set.  
Now, we can rebuild the kernel image in which CONFIG_CAN_VCAN=m.  

There are 2 ways to rebuild the kernel image.  

### 1.　build with cross-compile.  
> If you want to build the kernel with cross-compile, the following things will be necessary.  
> 　　`1. BSP  `  
> 　　`2. Cross-compile tools  `  

1.1.　Modify the kernel config file.  
　There are 2 ways to modify the kernel config.  
　1)　Modify the .config file directly.  
　　　`$ cd KERNEL_ROOT_PATH  `  
　　　`$ source TOOL_CHAIN_ENV  `  
　　　`$ vi ./.config  `  
　　　`# add CONFIG_CAN_VCAN=m in file".config"  `  
　　　`$ make  `  
　　　`$ make modules`  
　　　`$ make modules_install INSTALL_MOD_PATH=$PWD/release`  
	
　2)　Use "make menuconfig"  
　　　`cd KERNEL_ROOT_PATH`  
　　　`make menuconfig`  
　　　`# set "CONFIG_CAN_VCAN=m"`  
　　　`make`  
　　　`make modules`  
　　　`make modules_install INSTALL_MOD_PATH=$PWD/release`  
		
1.2　Replace the kernel image and modules in Rootfs.   
　　`$ cp /arch/arm64/boot/Image root@TARGET_BOARD_IP:/boot/  `  
　　`$ rsync -rl $PWD/release/lib/modules/$(uname -r)/* root@TARGET_BOARD_IP:/lib/modules/`    

### 2.　Build with yocto.  
> If you want to build the kernel with yocto, the following things will be necessary.  
> 　　`1. yocto build env`  
  
1.1　add "CONFIG_CAN_VCAN=m" to file  
　　`$ echo "CONFIG_CAN_VCAN=m" > LTP_config`  
	
1.2　copy file to the correct place  
　　`$ mv ./LTP_config $(YOCTO_ROOT)/$BSP_PATH/`  
　　`# E.G. mv ./LTP_config $(YOCTO_ROOT)/meta-rcar/meta-rcar-gen3/recipes-kernel/linux/linux-renesas/m3ulcb`  
	
1.3　modify the .bb file  
　　`$ vi $(YOCTO_ROOT)/meta-rcar/meta-rcar-gen3/recipes-kernel/linux/linux-renesas_4.6.bb`  
　　`# add "file:LTP_config" to variable SRC_URI_append`  
	
1.4　rebuild the kernel and rootfs  
　　`$ bitbake agl-demo-platform`  
	
### 3.　Flash the new kernel image and rootfs to target board. 
　　Refer to [AGL Doc](http://docs.automotivelinux.org/docs/getting_started/en/dev/)
    

