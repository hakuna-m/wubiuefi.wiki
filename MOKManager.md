# MOKManager

## What is a MOK ?

A MOK (Machine Owner Key) is a key which can be used for signing UEFI boot loaders to get them ready for Secure Boot.       

## Import a MOK

* An error occurs if Secure Boot is enabled and your boot loader has an unknown signature.

![](https://raw.githubusercontent.com/wiki/hakuna-m/wubiuefi/images/MOK-Error.png)

Confirm `OK` with `Enter` key.

Note: The error message of newer versions is **Verfication failed: (0x1A) Security Violation** 

* Perform MOK Management  
 
![](https://raw.githubusercontent.com/wiki/hakuna-m/wubiuefi/images/MOK-Shim-UEFI.png)

Press any key.
 
![](https://raw.githubusercontent.com/wiki/hakuna-m/wubiuefi/images/MOK-Perform-Enroll.png)

* Select MOK

![](https://raw.githubusercontent.com/wiki/hakuna-m/wubiuefi/images/Mok-Select-Partition.png)
![](https://raw.githubusercontent.com/wiki/hakuna-m/wubiuefi/images/MOK-Select-EFI.png)
![](https://raw.githubusercontent.com/wiki/hakuna-m/wubiuefi/images/MOK-Select-ubuntu.png)
![](https://raw.githubusercontent.com/wiki/hakuna-m/wubiuefi/images/MOK-Select-wubildr.png)
![](https://raw.githubusercontent.com/wiki/hakuna-m/wubiuefi/images/MOK-Select-cer.png)

Note: Select `../` to go back to previous screen if needed.

* Enroll MOK

![](https://raw.githubusercontent.com/wiki/hakuna-m/wubiuefi/images/MOK-Enroll-Continue.png)
![](https://raw.githubusercontent.com/wiki/hakuna-m/wubiuefi/images/MOK-Enroll-Yes.png)

* Continue boot 

![](https://raw.githubusercontent.com/wiki/hakuna-m/wubiuefi/images/MOK-Perform-Continue.png)

Note: Newer versions provide **Reboot** instead.