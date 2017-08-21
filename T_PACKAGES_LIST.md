Now 2017/08/21:  
`tc(iprout2) / mkfs.xfs / mkfs.exfat / mkfs.ntfs / mkfs.btrfs ` 
`mkfs.minix / insmod01.ko / keyctl / rdist / finger ` 
`CONFIG_ARCH_HAS_DMA_SET_COHERENT_MASK=y
CONFIG_TASK_XACCT=y
CONFIG_TASK_IO_ACCOUNTING=y
CONFIG_PERF_USE_VMALLOC=y
CONFIG_ZONE_DMA_FLAG=1
CONFIG_NFT_RBTREE=m
CONFIG_NFT_HASH=m
CONFIG_NF_CONNTRACK_PROC_COMPAT=y
CONFIG_NETLINK_DIAG=m
CONFIG_CAN=y
CONFIG_CAN_RAW=y
# CONFIG_CAN_BCM is not set
# CONFIG_CAN_GW is not set
# CONFIG_CAN_SLCAN is not set
CONFIG_CAN_DEV=y
CONFIG_CAN_RCAR=y
CONFIG_CANFD_RCAR=y
# CONFIG_CAN_MCP251X is not set
# CONFIG_CAN_ESD_USB2 is not set
# CONFIG_CAN_GS_USB is not set
# CONFIG_CAN_KVASER_USB is not set
# CONFIG_CAN_PEAK_USB is not set
# CONFIG_CAN_8DEV_USB is not set
CONFIG_MTD_RPC_HYPERFLASH=m
CONFIG_OF_MTD=y
CONFIG_ZRAM_LZ4_COMPRESS=y
# CONFIG_SENSORS_BH1780 is not set
# CONFIG_BMP085_I2C is not set
# CONFIG_BMP085_SPI is not set
# CONFIG_CXL_KERNEL_API is not set
# CONFIG_CXL_EEH is not set
CONFIG_IPVLAN=m
# CONFIG_VHOST_NET is not set
# CONFIG_VHOST_CROSS_ENDIAN_LEGACY is not set
# CONFIG_AMD_PHY is not set
# CONFIG_MARVELL_PHY is not set
# CONFIG_DAVICOM_PHY is not set
# CONFIG_QSEMI_PHY is not set
# CONFIG_LXT_PHY is not set
# CONFIG_CICADA_PHY is not set
# CONFIG_VITESSE_PHY is not set
# CONFIG_TERANETICS_PHY is not set
# CONFIG_SMSC_PHY is not set
# CONFIG_BROADCOM_PHY is not set
# CONFIG_REALTEK_PHY is not set
# CONFIG_NATIONAL_PHY is not set
# CONFIG_STE10XP is not set
# CONFIG_DP83848_PHY is not set
# CONFIG_DP83867_PHY is not set
CONFIG_FIXED_PHY=y
CONFIG_MDIO_BITBANG=y
# CONFIG_MDIO_GPIO is not set
# CONFIG_MDIO_OCTEON is not set
# CONFIG_MDIO_THUNDER is not set
# CONFIG_MDIO_BUS_MUX_GPIO is not set
# CONFIG_MDIO_BUS_MUX_MMIOREG is not set
# CONFIG_MDIO_BCM_UNIMAC is not set
# CONFIG_DEVPTS_MULTIPLE_INSTANCES is not set
# CONFIG_NTP_PPS is not set
CONFIG_ARCH_WANT_OPTIONAL_GPIOLIB=y
CONFIG_GPIO_DEVRES=y
CONFIG_POWER_RESET=y
# CONFIG_POWER_RESET_GPIO is not set
# CONFIG_POWER_RESET_GPIO_RESTART is not set
# CONFIG_POWER_RESET_LTC2952 is not set
# CONFIG_POWER_RESET_RESTART is not set
CONFIG_POWER_RESET_VEXPRESS=y
CONFIG_POWER_RESET_XGENE=y
CONFIG_POWER_RESET_SYSCON=y
# CONFIG_POWER_RESET_SYSCON_POWEROFF is not set
CONFIG_POWER_AVS=y
# CONFIG_IMX_THERMAL is not set
CONFIG_V4L2_MEM2MEM_DEV=y
CONFIG_SOC_CAMERA_SCALE_CROP=y
CONFIG_VIDEO_RCAR_VIN=y
# CONFIG_VIDEO_RCAR_VIN_DEBUG is not set
CONFIG_VIDEO_RCAR_CSI2=y
# CONFIG_VIDEO_SH_MOBILE_CSI2 is not set
# CONFIG_VIDEO_SAMSUNG_S5P_TV is not set
CONFIG_VIDEO_RENESAS_IMR=y
CONFIG_SOC_CAMERA_MAX9286_MAX9271=y
CONFIG_SOC_CAMERA_MAX9271_OV106XX=y
# CONFIG_SOC_CAMERA_TI964_TI913 is not set
# CONFIG_DRM_I2C_ADV7511 is not set
# CONFIG_DRM_TDFX is not set
# CONFIG_DRM_R128 is not set
# CONFIG_DRM_AMD_ACP is not set
# CONFIG_DRM_MGA is not set
# CONFIG_DRM_VIA is not set
# CONFIG_DRM_SAVAGE is not set
# CONFIG_EXYNOS_VIDEO is not set
# CONFIG_BACKLIGHT_LCD_SUPPORT is not set
# CONFIG_SND_SOC_RSRC_CARD is not set
# CONFIG_SND_SUN4I_CODEC is not set
# CONFIG_SND_SUN4I_SPDIF is not set
# CONFIG_USB_ULPI_BUS is not set
# CONFIG_USB_LED is not set
CONFIG_MMC_SDHI_PRE_REQ=y
CONFIG_MMC_SDHI_SEQ=y
# CONFIG_LEDS_INTEL_SS4200 is not set
CONFIG_RTC_DRV_ISL12057=m
CONFIG_RTC_DRV_RV3029C2=m
CONFIG_RTC_DRV_RV3029_HWMON=y
# CONFIG_XILINX_VDMA is not set
# CONFIG_R8723AU is not set
# CONFIG_CHROME_PLATFORMS is not set
CONFIG_COMMON_CLK_5P49V5923A=y
# CONFIG_COMMON_CLK_OXNAS is not set
CONFIG_RCAR_DDR_BACKUP=y
# CONFIG_PWM_SAMSUNG is not set
CONFIG_KVM_ARM_VGIC_V3=y
CONFIG_DEBUG_RODATA=y
# CONFIG_CRYPTO_LZO is not set
# CONFIG_SYSTEM_TRUSTED_KEYRING is not set
# CONFIG_CRC_CCITT is not set
CONFIG_LZ4_COMPRESS=m
CONFIG_ARCH_HAS_ATOMIC64_DEC_IF_POSITIVE=y` 

before:  
`uuid-runtime(uuidgen) / keyutils(keyctl) / libc-bin(getconf)    `    
`curl / finger / rdist / gcc / mail / mkfs.ntfs / mkfs.minix     `  
`lock_torture(dmesg modify error) / ltp_tbio.ko / ltp_tpci.ko    `  
`swapping01(commands: Not enough swap) / sendfile01(net.ipv6: syntax error)`  
`traceroute01(net.ipv6: ethx modify error) / dhcpd(dhclient failed) `  
`dnsmasq(port53 in use) / mc_commo(not know error)`  
`tcp_cmds(xinet.d config?) / tpc&udp(???)`  
`cpuhotplug / ltplite / net.nfs / net.rpc / net.rpc_tests / net.tirpc_tests`  
`net_stress.multicast / net_stress.route / ethtool`    

net_stress.appl: (make directory first and install "curl" will be okay)  
`mkdir /root`  
`mkdir /var/ftp`  
`mkdir /var/ftp/pub`  

`CONFIG_ARCH_HAS_DMA_SET_COHERENT_MASK=y`  
`CONFIG_TASK_XACCT=y`  
`CONFIG_TASK_IO_ACCOUNTING=y`  
`CONFIG_PERF_USE_VMALLOC=y`  
`CONFIG_ZONE_DMA_FLAG=1`  
`CONFIG_NFT_RBTREE=m`  
`CONFIG_NFT_HASH=m`  
`CONFIG_NF_CONNTRACK_PROC_COMPAT=y`  
`CONFIG_NETLINK_DIAG=m`  
`CONFIG_CAN=y`  
`CONFIG_CAN_RAW=y`  
`CONFIG_CAN_DEV=y`  
`CONFIG_CAN_RCAR=y`  
`CONFIG_CANFD_RCAR=y`  
`CONFIG_EXTRA_FIRMWARE="r8a779x_usb3_v2.dlmem"`  
`CONFIG_EXTRA_FIRMWARE_DIR="firmware"`  
`CONFIG_MTD_RPC_HYPERFLASH=m`  
`CONFIG_OF_MTD=y`  
`CONFIG_ZRAM_LZ4_COMPRESS=y`  
`CONFIG_IPVLAN=m`  
`CONFIG_FIXED_PHY=y`  
`CONFIG_MDIO_BITBANG=y`  
`CONFIG_ARCH_WANT_OPTIONAL_GPIOLIB=y`  
`CONFIG_GPIO_DEVRES=y`  
`CONFIG_POWER_RESET=y`  
`CONFIG_POWER_RESET_VEXPRESS=y`  
`CONFIG_POWER_RESET_XGENE=y`  
`CONFIG_POWER_RESET_SYSCON=y`  
`CONFIG_POWER_AVS=y`  
`CONFIG_V4L2_MEM2MEM_DEV=y`  
`CONFIG_SOC_CAMERA_SCALE_CROP=y`  
`CONFIG_VIDEO_RENESAS_IMR=y`  
`CONFIG_SOC_CAMERA_MAX9286_MAX9271=y`  
`CONFIG_SOC_CAMERA_MAX9271_OV106XX=y`  
`CONFIG_MMC_SDHI_PRE_REQ=y`  
`CONFIG_MMC_SDHI_SEQ=y`  
`CONFIG_RTC_DRV_ISL12057=m`  
`CONFIG_RTC_DRV_RV3029C2=m`  
`CONFIG_RTC_DRV_RV3029_HWMON=y`  
`CONFIG_COMMON_CLK_5P49V5923A=y`  
`CONFIG_RCAR_THERMAL_EMS_ENABLED=y`  
`CONFIG_KVM_ARM_VGIC_V3=y`  
`CONFIG_STACK_TRACER=y`  
`CONFIG_DEBUG_RODATA=y`  
`CONFIG_LZ4_COMPRESS=m`  
`CONFIG_ARCH_HAS_ATOMIC64_DEC_IF_POSITIVE=y`  

`01. audit                      `   
`02. autoconf                   `   
`03. automake                   `   
`04. bind                       `   
`05. btrfs-tools                `   
`06. cmake                      `   
`07. cpio                       `   
`08. cronie                     `   
`09. dnsmasq                    `   
`10. dosfstools                 `   
`11. e2fsprogs                  `   
`12. exfat-utils                `   
`13. expect                     `   
`14. finger                     `   
`15. fuse-exfat                 `   
`16. gcc                               `   
`17. glibc                             `   
`18. grep                              `   
`19. gzip                              `   
`20. hdparm                            `   
`21. inetutils                         `   
`22. iproute2                          `   
`23. iputils                           `   
`24. keyutils*                          `   
`25. libaio                            `   
`26. libcap                            `   
`27. libevent                          `   
`28. libmpc                            `   
`29. libnfsidmap                       `   
`30. libpam                            `   
`31. libtirpc                          `   
`32. lighttpd                          `   
`33. logrotate                         `   
`34. lvm2                              `   
`35. lzo                               `   
`36. m4                                `   
`37. make                              `   
`38. mpfr                              `   
`39. netkit-ftp                       `   
`40. netkit-rpc*                        `   
`41. netkit-rsh(-server -client)      `   
`42. netkit-rusers(-server -client)      `   
`43. netkit-rwho(-server -client)      `   
`44. netkit-telnet*                     `   
`45. net-tools                         `   
`46. nfs-utils                         `   
`47. ntfs-3g-ntfsprogs                 `   
`48. ossp-uuid                         `   
`49. parted                            `   
`50. perl                              `   
`51. quota                             `   
`52. rdist(not exist)                 `   
`53. rpcbind                           `   
`54. schily(not exist)                 `   
`55. sudo                              `   
`56. tar                               `   
`57. tcl                               `   
`58. tcpdump                           `   
`59. tcp-wrappers                      `   
`60. traceroute                        `   
`61. unzip                             `   
`62. util-linux                        `   
`63. vsftpd                            `   
`64. which                             `   
`65. xfsprogs*(blacklist, upgrade what?)`   
`66. xinetd                            `   
`67. zip                               `   
`68. zlib                              `   