#Wubiuefi#

###Einleitung###

Wubiuefi ist ein Windows-Installationsprogramm für Ubuntu und eine Weiterentwicklung des [offiziellen Wubis](https://launchpad.net/wubi). Eine stetig wachsende Zahl an Anwendern konnte Ubuntu mit den offiziellen Wubi-Versionen nicht mehr installieren. Waren es anfangs nur Probleme auf neuen UEFI-Systemen, sind mittlerweile auch ältere Systeme mit traditionellen BIOS betroffen.

Das Ergebnis war, dass viele Anwender 
 * bei Windows als einzigem Betriebssystem blieben,  
 * alte Wubi-Versionen mit veralteten Ubuntu-Versionen verwendeten (auf älteren System, auf denen ältere Wubi-Versionen noch funktionierten)
 * oder andere Linux-Distros verwendeten (da nun aus ihrer persönlichen Sicht der Hauptvorteil von Ubuntu gegenüber anderen Distros wegfiel). 
  
Das wird natürlich alles von Ubuntu-Fans nicht empfohlen, aber es passieren auch Dinge, auf die Ubuntu-Fans keinen Einfluss haben. Deshalb war es an der Zeit Wubiuefi zum Leben zu erwecken.

###Versionen###

[Wubiversion](https://github.com/hakuna-m/wubiuefi/releases)|[Ubuntuversion](http://releases.ubuntu.com)|Zusätzliche Unterstützung für neue Windows-Versionen|Zusätzlich unterstützte Distros im Vergleich zur [offiziellen Entwicklung](http://bazaar.launchpad.net/~ubuntu-installer/wubi/trunk/view/head:/data/isolist.ini)
---|---|---|---
[14043r302](https://github.com/hakuna-m/wubiuefi/releases/tag/14043r302)|[14.04.3](http://old-releases.ubuntu.com/releases/14.04.3)|[UEFI](#uefi), [UEFI32](#uefi32), [Secure Boot](#secure-boot), [Schnellstart und Ruhezustand](#schnellstart-und-ruhezustand) | [Xubuntu](http://cdimage.ubuntu.com/xubuntu/releases/14.04.3/release), [Ubuntu GNOME](http://cdimage.ubuntu.com/ubuntu-gnome/releases/14.04.3/release), [Ubuntu MATE](https://ubuntu-mate.org/trusty), [Ubuntu Kylin](http://cdimage.ubuntu.com/ubuntukylin/releases/14.04.3/release)
[14044r304](https://github.com/hakuna-m/wubiuefi/releases/tag/14044r304)|[14.04.4](http://releases.ubuntu.com/14.04.4)|[UEFI](#uefi), [UEFI32](#uefi32), [Secure Boot](#secure-boot), [Schnellstart und Ruhezustand](#schnellstart-und-ruhezustand) | [Xubuntu](http://cdimage.ubuntu.com/xubuntu/releases/14.04.4/release), [Ubuntu GNOME](http://cdimage.ubuntu.com/ubuntu-gnome/releases/14.04.4/release), [Ubuntu MATE](https://ubuntu-mate.org/trusty), [Ubuntu Kylin](http://cdimage.ubuntu.com/ubuntukylin/releases/14.04.4/release)
[1510r302](https://github.com/hakuna-m/wubiuefi/releases/tag/1510r302)|[15.10](http://releases.ubuntu.com/15.10)|[UEFI](#uefi), [UEFI32](#uefi32), [Secure Boot](#secure-boot), [Schnellstart und Ruhezustand](#schnellstart-und-ruhezustand) | [Xubuntu](http://cdimage.ubuntu.com/xubuntu/releases/15.10/release), [Ubuntu GNOME](http://cdimage.ubuntu.com/ubuntu-gnome/releases/15.10/release), [Ubuntu MATE](http://cdimage.ubuntu.com/ubuntu-mate/releases/15.10/release), [Ubuntu Kylin](http://cdimage.ubuntu.com/ubuntukylin/releases/15.10/release)
[1510r303](https://github.com/hakuna-m/wubiuefi/releases/tag/1510r303)|[15.10](http://releases.ubuntu.com/15.10)|[UEFI](#uefi), [UEFI32](#uefi32), [Secure Boot](#secure-boot), [Schnellstart und Ruhezustand](#schnellstart-und-ruhezustand), [Parted 3.2](#parted-32) | [Xubuntu](http://cdimage.ubuntu.com/xubuntu/releases/15.10/release), [Ubuntu GNOME](http://cdimage.ubuntu.com/ubuntu-gnome/releases/15.10/release), [Ubuntu MATE](http://cdimage.ubuntu.com/ubuntu-mate/releases/15.10/release), [Ubuntu Kylin](http://cdimage.ubuntu.com/ubuntukylin/releases/15.10/release)
[1604r302](https://github.com/hakuna-m/wubiuefi/releases/tag/1604r302)|[16.04 Entwicklerversion](http://cdimage.ubuntu.com/daily-live/current)|[UEFI](#uefi), [UEFI32](#uefi32), [Secure Boot](#secure-boot), [Schnellstart und Ruhezustand](#schnellstart-und-ruhezustand) | [Xubuntu](http://cdimage.ubuntu.com/xubuntu/daily-live/current), [Ubuntu GNOME](http://cdimage.ubuntu.com/ubuntu-gnome/daily-live/current), [Ubuntu MATE](http://cdimage.ubuntu.com/ubuntu-mate/daily-live/current), [Ubuntu Kylin](http://cdimage.ubuntu.com/ubuntukylin/daily-live/current)      
[1604r304](https://github.com/hakuna-m/wubiuefi/releases/tag/1604r304)|[16.04 Entwicklerversion](http://cdimage.ubuntu.com/daily-live/current)|[UEFI](#uefi), [UEFI32](#uefi32), [Secure Boot](#secure-boot), [Schnellstart und Ruhezustand](#schnellstart-und-ruhezustand), [Parted 3.2](#parted-32) | [Xubuntu](http://cdimage.ubuntu.com/xubuntu/daily-live/current), [Ubuntu GNOME](http://cdimage.ubuntu.com/ubuntu-gnome/daily-live/current), [Ubuntu MATE](http://cdimage.ubuntu.com/ubuntu-mate/daily-live/current), [Ubuntu Kylin](http://cdimage.ubuntu.com/ubuntukylin/daily-live/current)
 
Bei Verwendung dieser Wubiversionen können bestehende deutschsprachige Anleitungen wie z.B.: bei [ubuntuusers.de](https://wiki.ubuntuusers.de/Wubi) oder [ubuntu-forum.de](http://wiki.ubuntu-forum.de/index.php?title=Installation/Wubi) verwendet werden. Aber es werden nun zusätzliche Funktionen unterstützt, die auch Änderungen mit sich bringen, die in den nächsten Abschnitten beschrieben werden. Mit "Wubiuefi" werden dort die neuen Versionen dieses Projekts bezeichnet.

###UEFI###

Neuere Windowssysteme sind standardmäßig im UEFI-Modus installiert. Leider hat Microsoft im UEFI-Modus einige Bootloader gesperrt, die aus dem Windowsmenü gestartet werden. Eine typische Fehlermeldung dafür ist:

    Datei: \ubuntu\winboot\wubildr.mbr
    Status: 0xc000007b

Wenn also Windows im UEFI-Modus installiert ist, verwendet Wubiuefi weder dieses Windowsmenü noch den alten Bootloader für ein traditionelles BIOS.

Der neue Ort für den Ubuntu-Eintrag ist das UEFI-Bootmenü. Dieses Menü ist Teil der UEFI Firmware - jener Firmware, die das traditionelle BIOS ersetzt. Der neue EFI Bootloader befindet sich im Ordner **EFI/ubuntu/wubildr** auf der EFI-Partition.

Wubiuefi verwendet wie eine Standardinstallation **shimx64.efi** und **grubx64.efi**. **shimx64.efi** ist jenes aus einer Ubuntu-Standardinstallation. Es lädt **grubx64.efi**, falls kein Secure Boot existiert. **grubx64.efi** ist ein angepasster GRUB2-Bootloader, der **\ubuntu\winboot\wubildr** aus dem alten Bootloader für das traditionelle BIOS entspricht.

###Secure Boot###

Ubuntu unterstützt Secure Boot und Wubiuefi verwendet **shimx64.efi**, welches von Microsoft signiert wurde und von Canonical signierte Dateien lädt. Leider ist es nicht möglich **grubx64.efi**, das von Canonical signiert wurde, zu verwenden, da es kein NTFS-Modul beinhaltet, welches für den Zugriff auf NTFS-formatierte Windows-Partitionen während des Hochfahrens benötigt wird. 

Deshalb signiert Wubiuefi ein angepasstes **grubx64.efi** mit einem MOK-Schlüssel. Wenn dieser MOK-Schlüssel, der sich in der .cer-Datei im Ordner **\EFI\ubuntu\wubildr** befindet, importiert wird, kann **grubx64.efi** mit Secure Boot verwendet werden.

Zum Importieren des MOK-Schlüssels, kann **MokManager.efi** verwendet werden, welches standardmäßig geladen werden sollte, wenn **shimx64.efi** zu **grubx64.efi** keinen passenden Schlüssel in der UEFI-Firmware findet. Wenn eine  blaue Bildschirmmaske des MokManagers erscheint, kann die folgende Anleitung verwendet werden. Ausgewählt, werden jeweils die fettmarkierten Optionen:
 
 * Error Verification failed(15) access Denied
   * **OK** 
 * Press any key to perform MOK Management
   * **(eine beliebige Taste drücken)**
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

Hinweis: In einigen UEFIs gibt es bereits eine mitgelieferte Funktion für das Importieren von MOK-Schlüssel. Dies ist eine alternative Methode, wenn die Deaktivierung von Secure Boot ebenfalls nicht funktioniert.
 
###UEFI32###

Einige Tablets und Notebooks verwenden ein 32-Bit-UEFI mit einem 64-Bit-Prozessor. Wubiuefi erkennt ein 32-Bit-UEFI und installiert einen 32-Bit-Bootloader, der die Bezeichnung **grubia32.efi** hat. Dieser ist ebenfalls signiert, aber derzeit installiert Wubiuefi keinen 32-Bit-MokManager, mit dem ein Importieren dieses Schlüssels möglich wäre. 

###Schnellstart und Ruhezustand###

Wubiuefi deaktiviert die Energieoptionen Schnellstart und Ruhezustand im UEFI-Modus unter Verwendung des folgenden Windowsbefehls:
   
    powercfg /h off

Während der Deinstallation wird dies mit 

    powercfg /h on

wieder aufgehoben.

###Parted 3.2###

Ubuntu verwendet Parted 3.2 seit Ubuntu 14.10. Parted 3.2 beinhaltet viele Fehlerkorrekturen und auch einige Änderungen im Programmverhalten. Leider hat eine dieser Änderungen im Programmverhalten auch Auswirkungen auf Wubi-Installationen.
Typische Fehlermeldungen für dieses Problem sind:

`Die gewählte Festplatte konnte nicht partitioniert werden.`

`Vermutlich haben Sie zu viele (primäre) Partitionen in Ihrer Partitionstabelle.`

`Es wurde kein Root-Dateisystem festgelegt.`

Wubiuefi hat zwei verschiedene Lösungen für dieses Problem. Die erste Lösung verwendet weiterhin die alte Version von Parted aus Ubuntu 14.04 (=Parted 2.3), während die zweite Lösung das neue Verhalten von Parted 3.2 berücksichtigt. Alle Versionen, die die zweite Lösung verwenden, sind mit [Parted 3.2](#parted-32) gekennzeichnet.

Hinweis: Parted ist kein Windowsprogramm und es verwendet auch keine Windowstreiber. Deshalb ist es immer noch möglich, dass sich die Windowssicht der Partitionen von der Sicht von Parted 3.2 unterscheidet und es deswegen weiterhin Probleme gibt.



