-------------------------------------------------------------------
*JIDU6801 - OFFICIAL METHOD (in 2 part video)*
-------------------------------------------------------------------
___________________________________________

**OFFICIAL METHOD, YOU WILL BE ABLE TO FLASH FUTURE UPDATES JUST LIKE ANY 6101/6J01 ROUTER**

**PART- 1 VIDEO: (Flash Firmware and Test-run)**

**Download Official 6J01 Firmware: https://firmware-selector.openwrt.org/**

**Official DIY DADDY guide: https://the-diy-daddy.github.io/**

**Official Video: https://youtu.be/bskzAIh7oPs**

___________________________________________
___________________________________________

**# Get U-Boot Password (important)**
---
**#run these commands in ssh one-by-one:**

strings /dev/mtd7 | grep -i pass

/usr/bin/mfg_data get bootpass

strings /dev/mtd7

/usr/sbin/gm_factory_rw get uboot_passwd


---

**# First set of commands**

setenv bootargs

setenv bootm_size

setenv ipaddr 192.168.1.1

setenv serverip 192.168.1.254

fdt addr ${fdtcontroladdr}

fdt rm /signature

tftpboot 0x46000000 openwrt-25.12.6-mediatek-filogic-jiorouter_ax6000-jidu6j01-initramfs-kernel.bin

bootm 0x46000000

---

------------------------------------------------------------
**# login to LUCI at 192.168.1.1 and Flash sysupgrade.bin from luci**
------------------------------------------------------------

---


**# Second set of commands**

setenv bootcmd mtkboardboot

setenv bootdelay 2

setenv bootargs

setenv bootm_size

setenv dual_boot.current_slot 0

setenv dual_boot.slot_0_invalid 0

setenv dual_boot.slot_1_invalid 0

setenv ipaddr

saveenv

reset

---

**# Third set of commands**

setenv bootargs

setenv bootm_size

fdt addr ${fdtcontroladdr}

fdt rm /signature

ubi part ubi

ubi read 0x46000000 kernel

bootm 0x46000000

---

------------------------------------------------------------
------------------------------------------------------------
Part 2 Video (coming soon)- (STM32 firmware build + Wiring) 
------------------------------------------------------------
------------------------------------------------------------
1. contact me for personalized firmware (Discord / Telegram)

2. flash STM32 code

3. We'll do final wiring (very easy)

**OFFICIAL METHOD, YOU WILL BE ABLE TO FLASH FUTURE UPDATES JUST LIKE ANY 6101/6J01 ROUTER**
