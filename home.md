#Wubiuefi#

###Introduction###

Wubiuefi is a Windows Installer for Ubuntu and it is a fork of [official Wubi](https://launchpad.net/wubi). There has been a growing number of users who have not been able to install Ubuntu with official versions. In the past the issues of official versions only affected newer UEFI systems but meanwhile the issues affect older systems with legacy BIOS, too.

As a result, a lot of users use
 * Windows only, 
 * old Wubi versions with outdated Ubuntu versions (as a workaround for older systems where old Wubi versions work),
 * or other Linux distros (because of missing their personal main advantage of Ubuntu comparing it with other distros) 
  
All these workarounds are not recommended by Ubuntu fans but some things happen even Ubuntu fans do not want it. So, it was time to create Wubiuefi.

###Releases###

[Wubirelease](https://github.com/hakuna-m/wubiuefi/releases)|[Ubunturelease](http://releases.ubuntu.com)|Additional supported features for newer Windows versions|Additional supported distros in comparison with [offical development](http://bazaar.launchpad.net/~ubuntu-installer/wubi/trunk/view/head:/data/isolist.ini)
---|---|---|---
[14043r302](https://github.com/hakuna-m/wubiuefi/releases/tag/14043r302)|[14.04.3](http://old-releases.ubuntu.com/releases/14.04.3)|[UEFI](#uefi), [UEFI32](#uefi32), [Secure Boot](#secure-boot), [Fast Startup and Hibernate](#fast-startup-and-hibernate) | [Xubuntu](http://cdimage.ubuntu.com/xubuntu/releases/14.04.3/release), [Ubuntu GNOME](http://cdimage.ubuntu.com/ubuntu-gnome/releases/14.04.3/release), [Ubuntu MATE](https://ubuntu-mate.org/trusty), [Ubuntu Kylin](http://cdimage.ubuntu.com/ubuntukylin/releases/14.04.3/release)
[14044r304](https://github.com/hakuna-m/wubiuefi/releases/tag/14044r304)|[14.04.4](http://releases.ubuntu.com/14.04.4)|[UEFI](#uefi), [UEFI32](#uefi32), [Secure Boot](#secure-boot), [Fast Startup and Hibernate](#fast-startup-and-hibernate) | [Xubuntu](http://cdimage.ubuntu.com/xubuntu/releases/14.04.4/release), [Ubuntu GNOME](http://cdimage.ubuntu.com/ubuntu-gnome/releases/14.04.4/release), [Ubuntu MATE](https://ubuntu-mate.org/trusty), [Ubuntu Kylin](http://cdimage.ubuntu.com/ubuntukylin/releases/14.04.4/release)
[1510r302](https://github.com/hakuna-m/wubiuefi/releases/tag/1510r302)|[15.10](http://releases.ubuntu.com/15.10)|[UEFI](#uefi), [UEFI32](#uefi32), [Secure Boot](#secure-boot), [Fast Startup and Hibernate](#fast-startup-and-hibernate) | [Xubuntu](http://cdimage.ubuntu.com/xubuntu/releases/15.10/release), [Ubuntu GNOME](http://cdimage.ubuntu.com/ubuntu-gnome/releases/15.10/release), [Ubuntu MATE](http://cdimage.ubuntu.com/ubuntu-mate/releases/15.10/release), [Ubuntu Kylin](http://cdimage.ubuntu.com/ubuntukylin/releases/15.10/release)
[1510r304](https://github.com/hakuna-m/wubiuefi/releases/tag/1510r304)|[15.10](http://releases.ubuntu.com/15.10)|[UEFI](#uefi), [UEFI32](#uefi32), [Secure Boot](#secure-boot), [Fast Startup and Hibernate](#fast-startup-and-hibernate), [Parted 3.2](#parted-32) | [Xubuntu](http://cdimage.ubuntu.com/xubuntu/releases/15.10/release), [Ubuntu GNOME](http://cdimage.ubuntu.com/ubuntu-gnome/releases/15.10/release), [Ubuntu MATE](http://cdimage.ubuntu.com/ubuntu-mate/releases/15.10/release), [Ubuntu Kylin](http://cdimage.ubuntu.com/ubuntukylin/releases/15.10/release)
[1604r302](https://github.com/hakuna-m/wubiuefi/releases/tag/1604r302)|[16.04 development release](http://cdimage.ubuntu.com/daily-live/current)|[UEFI](#uefi), [UEFI32](#uefi32), [Secure Boot](#secure-boot), [Fast Startup and Hibernate](#fast-startup-and-hibernate) | [Xubuntu](http://cdimage.ubuntu.com/xubuntu/daily-live/current), [Ubuntu GNOME](http://cdimage.ubuntu.com/ubuntu-gnome/daily-live/current), [Ubuntu MATE](http://cdimage.ubuntu.com/ubuntu-mate/daily-live/current), [Ubuntu Kylin](http://cdimage.ubuntu.com/ubuntukylin/daily-live/current)
[1604r304](https://github.com/hakuna-m/wubiuefi/releases/tag/1604r304)|[16.04 development release](http://cdimage.ubuntu.com/daily-live/current)|[UEFI](#uefi), [UEFI32](#uefi32), [Secure Boot](#secure-boot), [Fast Startup and Hibernate](#fast-startup-and-hibernate), [Parted 3.2](#parted-32) | [Xubuntu](http://cdimage.ubuntu.com/xubuntu/daily-live/current), [Ubuntu GNOME](http://cdimage.ubuntu.com/ubuntu-gnome/daily-live/current), [Ubuntu MATE](http://cdimage.ubuntu.com/ubuntu-mate/daily-live/current), [Ubuntu Kylin](http://cdimage.ubuntu.com/ubuntukylin/daily-live/current)

If you use these new Wubi versions you can still follow [official Wubi Guide](https://wiki.ubuntu.com/WubiGuide) but there are some new features which are described in the following chapters. In these chapters we use Wubiuefi as a synonym for the new Wubi versions of this project.

###UEFI###

Newer Windows systems are installed in UEFI mode by default. Unfortunately, in UEFI mode Microsoft has blocked some boot loader running it from Windows boot menu. A typical Windows error for this issue is

    File: \ubuntu\winboot\wubildr.mbr
    Status: 0xc000007b

So if your Windows is installed in UEFI mode, Wubiuefi does not use this Windows boot menu and it does not use old boot loader for legacy BIOS. 

The new location for the Ubuntu entry is the UEFI boot menu. This menu is part of the UEFI firmware, a replacement for legacy BIOS. The new EFI boot loader files are located in **EFI/ubuntu/wubildr** on EFI partition.

Wubiuefi uses like a standard Ubuntu installation **shimx64.efi** and **grubx64.efi**. **shimx64.efi** is the one from a standard Ubuntu installation. It loads **grubx64.efi** if there is no Secure Boot problem. **grubx64.efi** is a customized GRUB 2 loader which is similar to **\ubuntu\winboot\wubildr** of the old boot loader for legacy BIOS. 

###Secure Boot###

Ubuntu supports Secure Boot and Wubiuefi uses **shimx64.efi** which is signed by Microsoft and allows loading of files signed by Canonical. Unfortunately, it is not possible to use **grubx64.efi** signed by Canonical because it does not contain NTFS module which is needed for access of a NTFS formatted Windows partition during boot. 

So Wubiuefi signs a customized **grubx64.efi** by a Mok key. If you import the MOK key located in **\EFI\ubuntu\wubildr** (.cer file) you can use **grubx64.efi** with Secure Boot.

For importing of a MOK key, you can use **MokManager.efi** which should be loaded by default, if **shimx64.efi** finds a **grubx64.efi** with no matching key in UEFI firmware. If you see a blue screen of the MokManager, you can use the following guide, selecting the bold items.

 * Error Verification failed(15) access Denied
   * **OK** 
 * Press any key to perform MOK Management
   * 
 * Perform MOK Management
   * Continue Boot 
   * **Enroll key from disk**
   * Enroll hash from disk
 * Select key
   * **Acpi (.......)** 
 * Select key
   * **EFI/**
 * Select key
   * **ubuntu/**
 * Select key
   * **wubildr/**
 * Select key
   * **hakunamatata_wubi.cer**
 * Enroll MOK
   * View Key 0
   * **Continue**
 * Enroll the key(s)?
   * No
   * **Yes** 
 * Perform MOK Management 
   * **Continue Boot**  
   * Enroll key from disk
   * Enroll hash from disk    

Note: Some UEFI firmware also provides a built-in function for importing a MOK Key. This is an alternate method if disabling of Secure Boot is not possible.
 
###UEFI32###

Some tablets and notebooks use a 32 bit UEFI with a 64 bit CPU. Wubiuefi detects a 32 bit UEFI and installs a 32 bit EFI boot loader named **grubia32.efi**. It is also signed by a MOK key but currently, Wubiuefi has no signed 32 bit MokManager for importing this key.

###Fast Startup and Hibernate###

Wubiuefi disables Fast Startup and Hibernate in UEFI mode by using the following Windows command:
   
    powercfg /h off

During uninstall it enables it with

    powercfg /h on

###Parted 3.2###

Ubuntu has used Parted 3.2 since Ubuntu 14.10. Parted 3.2 has lot of bug fixes and also some changes in behaviour. Unfortunately, one of these changes in behaviour affects Wubi installations. 
Typical error messages of this issue are:

`Failed to partition the selected disk`

`This probably happened because there are too many (primary) partitions in the partition table.`

`No root file system is defined`

Wubiuefi has two different solutions for this issue. The first solution is a workaround which uses an old version of Parted from Ubuntu 14.04 (=Parted 2.3). The second solution is to consider the new behaviour of Parted 3.2. All versions which use the second solution are marked with [Parted 3.2](#parted-32).

Note: Parted is not a Windows program and does not use Windows driver. So it is still possible that the view of Parted 3.2 differs from the Windows view of your partitions and this may cause problems.    
 



     
