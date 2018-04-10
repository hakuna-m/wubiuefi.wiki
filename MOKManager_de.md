# MOKManager

## Was ist ein MOK ?

Ein MOK (Machine Owner Key) ist ein Schlüssel, der zum Signieren von UEFI-Bootloader verwendet werden kann, um sie Secure Boot fähig zu machen.       

## Importieren eines MOKs

* Ein Fehler tritt dann auf, wenn Secure Boot aktiviert ist und der Bootloader eine unbekannte Signatur besitzt.

![](https://raw.githubusercontent.com/wiki/hakuna-m/wubiuefi/images/MOK-Error.png)

`OK` mit `Eingabe`-Taste bestätigen.

Hinweis: Die Fehlermeldung neuerer Version ist **Verfication failed: (0x1A) Security Violation** 

* Die "MOK-Verwaltung" ausführen
 
![](https://raw.githubusercontent.com/wiki/hakuna-m/wubiuefi/images/MOK-Shim-UEFI.png)

Irgendeine Taste drücken, um die "MOK-Verwaltung" auszuführen.
 
![](https://raw.githubusercontent.com/wiki/hakuna-m/wubiuefi/images/MOK-Perform-Enroll.png)

* MOK auswählen

![](https://raw.githubusercontent.com/wiki/hakuna-m/wubiuefi/images/Mok-Select-Partition.png)
![](https://raw.githubusercontent.com/wiki/hakuna-m/wubiuefi/images/MOK-Select-EFI.png)
![](https://raw.githubusercontent.com/wiki/hakuna-m/wubiuefi/images/MOK-Select-ubuntu.png)
![](https://raw.githubusercontent.com/wiki/hakuna-m/wubiuefi/images/MOK-Select-wubildr.png)
![](https://raw.githubusercontent.com/wiki/hakuna-m/wubiuefi/images/MOK-Select-cer.png)

Hinweis: `../` dient zum Rücksprung zum vorherigen Bildschirm.

* MOK aufnehmen

![](https://raw.githubusercontent.com/wiki/hakuna-m/wubiuefi/images/MOK-Enroll-Continue.png)
![](https://raw.githubusercontent.com/wiki/hakuna-m/wubiuefi/images/MOK-Enroll-Yes.png)

* Mit dem Booten fortsetzen

![](https://raw.githubusercontent.com/wiki/hakuna-m/wubiuefi/images/MOK-Perform-Continue.png)

Hinweis: In neueren Versionen wurde **Continue boot** durch **Reboot** ersetzt.