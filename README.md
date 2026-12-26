<div align="center">

<sub>Click a language to open it. The other language closes.<br>Haz clic en un idioma para abrirlo. El otro idioma se cierra.</sub>

</div>

<details name="lang">
<summary><strong>Español</strong></summary>

# Hackintosh Write-Up

- **PC:** Lenovo V15 G3 IAP
- **CPU:** i5-1235U
- **RAM:** 16 GB
- **SSD:** 512 GB
- **Gráficas integradas:** Iris Xe (sin soporte oficial para Hackintosh; aceleración con WhateverXe)

Instalé macOS Tahoe usando OpenCore; hoy el sistema está en la versión 26.7.5 (la actualización del 22 de diciembre). El instalador no me dejaba continuar ni seleccionar ningún disco porque pedía una actualización de firmware. Intenté saltarme esa verificación editando el `config.plist` de OpenCore desde la Terminal de macOS, y OpenCore dejó de arrancar. Hasta la fecha solo tengo una PC, lo cual es arriesgado, así que para recuperar el arranque conecté el USB a mi Smart TV, saqué el `config.plist` dañado y lo reemplacé por uno corregido dentro de `EFI/OC`.

*La EFI, los archivos y los kexts que usé durante el proyecto están en los archivos del repo.*

## ¿Qué es un Hackintosh?

Un Hackintosh es un PC normal (no Mac) que ejecuta macOS. macOS está hecho para el hardware de Apple, así que en un PC hay que "engañar" al sistema para que crea que corre en una Mac. Para eso se usa OpenCore, un gestor de arranque (bootloader) que carga los kexts (drivers de terceros) y los parches que adaptan el hardware.

## ¿Por qué mi caso es diferente?

- Solo tenía una PC. Borrar el SSD para instalar macOS borraba Windows 11. Si algo salía mal, me quedaba sin equipo.
- La Iris Xe (gráficas integradas del i5-1235U) no tiene soporte oficial en macOS. Se acelera con kexts no oficiales (WhateverXe), que son frágiles y cambian entre versiones.
- El instalador pedía una "actualización de firmware" que bloqueaba el disco. El problema real era el kext RestrictEvents (versión 1.0.9) que no aplicaba `sbvmm`.
- OpenCore se rompió por un error de tipo en el `config.plist` (campos `Find`, `Mask`, `Replace` y `ReplaceMask` como texto en vez de `data`). Sin otra PC, recuperé el arranque con una Smart TV Android y un iPhone.
- Al final funciona macOS Tahoe 26.7.5 con aceleración de la Iris Xe (1536 MB).

## Preguntas frecuentes

**¿Puedo copiar esta EFI tal cual?** No. Cada Hackintosh necesita su propia EFI (SMBIOS, serial, mapa USB, ACPI). Esta EFI es para mi equipo. Úsala como referencia.

**¿Qué es OpenCore?** Un gestor de arranque que prepara el hardware para que macOS arranque en un PC.

**¿Qué son los kexts?** Drivers de terceros que macOS no trae, para audio, red, batería, gráficos, etc.

**¿Por qué el `config.plist` tiene placeholders?** El original llevaba mi serial, MLB y UUID de SMBIOS. Los reemplacé por placeholders para no publicar datos personales. Rellénalos con los tuyos con GenSMBIOS.

**¿Qué pasa si rompo el `config.plist`?** Guarda siempre una copia. Si no tienes otra PC, puedes recuperar con un dispositivo que lea USB (TV, otro móvil) como hice yo.

## Configuración de la BIOS

Para que la Iris Xe funcione bien y sin problemas en esta PC, desactivé en la BIOS lo que ya está desactivado en las capturas. La configuración que uso:

![Menú Boot de la BIOS](assets/bios-boot.jpg)

![Menú Security de la BIOS](assets/bios-security.jpg)

![Menú Configuration de la BIOS](assets/bios-configuration.jpg)

- **Boot:** Fast Boot desactivado; USB Boot activado.
- **Security:** Secure Boot desactivado; Intel Platform Trust Technology desactivado; Device Guard desactivado.
- **Configuration:** SATA en modo AHCI; virtualización, VT-d e Hyper-Threading desactivados.

## Inicio

El 21 de diciembre de 2026, luego de 4 días, pude crear una EFI funcional específicamente para mi equipo, así que preparé el entorno de OpenCore. OpenCore funcionó correctamente y reconoció macOS Tahoe Recovery junto con la EFI y los kexts, por lo que procedí a instalar macOS en mi SSD desde el USB.

Como solo tengo una PC y el disco tenía Windows 11, para instalar en el SSD debía borrarlo por completo: macOS no se puede instalar sobre NTFS, el formato que dejó Windows, así que lo formateé en APFS (esquema GUID). El borrado fue exitoso y el instalador reconoció el disco, pero no me dejaba escogerlo porque pedía una "actualización de firmware". Al inicio sospeché del SMBIOS, así que intenté cambiar parámetros del `config.plist` desde la Terminal.

![Instalador pidiendo actualización de firmware](assets/installer-firmware-error.jpg)

## Primeros cambios

> El número del disco (`disk3s1`, `disk4s1`) cambia entre reinicios. Revísalo con `diskutil list` antes de copiar cualquier comando.

1. Listé los discos:
```bash
diskutil list
```
2. Monté mi USB y entré a la carpeta de OpenCore:
```bash
diskutil mount /dev/disk4s1
cd /Volumes/EFI/EFI/OC
```
3. Hice una copia de seguridad (más adelante el comando largo la repite, así que era redundante):
```bash
cp config.plist config.plist.bak
```
4. Antes de cambiar nada, revisé los valores actuales:
```bash
echo "--- SMBIOS ---"
plutil -p config.plist | grep -E '"(SystemProductName|BoardProduct|UpdateSMBIOSMode)"'
echo "--- SEGURIDAD ---"
plutil -p config.plist | grep -E '"(SecureBootModel|Vault)"'
echo "--- BOOT-ARGS ---"
plutil -p config.plist | grep -A2 '"boot-args"'
echo "--- APFS ---"
plutil -p config.plist | grep -E '"(MinDate|MinVersion)"'
echo "--- KEXTS ---"
ls Kexts
```

![Terminal comprobando SMBIOS y kexts](assets/terminal-smbios-check.jpg)

5. Salieron algunos parámetros raros, así que sobrescribí valores en el `config.plist` del USB:
```bash
diskutil mount /dev/disk3s1 ; cd /Volumes/OPENCORE/EFI/OC && cp config.plist config.plist.bak && plutil -replace PlatformInfo.Generic.SystemProductName -string "iMac20,1" config.plist && plutil -replace PlatformInfo.Generic.BoardProduct -string "Mac-CFF7D910A743CAAF" config.plist && plutil -replace "NVRAM.Add.7C436110-AB2A-4BBB-A880-FE41995C9F82.boot-args" -string "-v keepsyms=1 panic=5 TSC_sync_margin=0 -no_compat_check -allow3d -disablegfxwakeup -igfxdvmt -wex-edp -keep revpatch=sbvmm -ctrsmt -nvme=aspm -vi2c-force-polling alcdelay=1000 shda-lang=en -btlfxboardid alcid=100" config.plist && plutil -replace Misc.Security.SecureBootModel -string "Disabled" config.plist && plutil -replace UEFI.APFS.MinDate -integer -1 config.plist && plutil -replace UEFI.APFS.MinVersion -integer -1 config.plist && plutil -lint config.plist && sync && echo
```
![Terminal con el comando plutil](assets/terminal-plutil-replace.jpg)

> En este comando `-wex-edp -keep` quedó partido en dos. Lo correcto es `-wex-edp-keep`; lo corregí después (y luego lo quité).

## El fallo

6. Reinicié con `reboot`, pero el error de firmware seguía igual. Después de investigar, probé añadir un parche "Skip Board ID check":
```bash
diskutil mount /dev/disk3s1 ; cd /Volumes/OPENCORE/EFI/OC && cp config.plist config.plist.bak2 && plutil -replace "Booter.Patch" -json '[{"Arch":"Any","Comment":"Skip Board ID check","Count":1,"Enabled":true,"Find":"<data>","Identifier":"Apple","Limit":0,"Mask":"<data>","Replace":"<data>","ReplaceMask":"<data>","Skip":0}]' config.plist && plutil -lint config.plist && sync && echo
```

![Error de arranque de OpenCore](assets/opencore-boot-error.jpg)

Al reiniciar, OpenCore se detuvo por completo (`Booter patch 0 is borked` / `Halting on critical error`). Los campos `Find`, `Mask`, `Replace` y `ReplaceMask` debían ser de tipo `data`, pero quedaron con el texto literal `"<data>"`. El log lo reporta como un error de tipo en esos campos, y eso rompió la carga.

## Recuperación con la Smart TV

Técnicamente me quedé sin PC: el SSD estaba vacío y OpenCore no arrancaba. Se me ocurrió conectar el USB a mi Smart TV con Android 12, que sí lo reconoció.

1. Extraje el `config.plist` dañado y lo subí a MediaFire desde Chrome en la TV.
2. Lo descargué en mi iPhone 13 mini y le pedí a Claude que lo corrigiera.
3. Subí el archivo corregido a MediaFire desde el iPhone y lo descargué en la TV.
4. Borré el `config.plist` dañado, puse el nuevo y volví a conectar el USB a la PC.

La PC reconoció el USB y OpenCore volvió a arrancar.

![Carpeta EFI/OC](assets/efi-oc-folder.jpg)

## La solución al error de firmware

El problema de fondo era el kext **RestrictEvents**: la versión 1.0.9 cargaba, pero no aplicaba `sbvmm` en el instalador. Estos fueron los cambios:

- RestrictEvents actualizado de 1.0.9 a **1.1.6**, con `MaxKernel` vacío.
- Boot-arg `revpatch=sbvmm`.
- SMBIOS cambiado de `iMac20,1` a `MacBookPro16,2` (mismo serial).
- Eliminé `BoardProduct` de `PlatformInfo > Generic`.
- Añadí `-disablegfxfirmware` y `-wex-edp`; luego quité `-wex-edp`.

## Resultado

macOS Tahoe 26.7.5 funcionando en el Lenovo V15 G3 IAP, con la Iris Xe acelerada (1536 MB).

![About This Mac](assets/about-this-mac.jpg)

![Instalador con disco seleccionado](assets/installer-disk-selected.jpg)

</details>

<details name="lang" open>
<summary><strong>English</strong></summary>

# Hackintosh Write-Up

- **PC:** Lenovo V15 G3 IAP
- **CPU:** i5-1235U
- **RAM:** 16 GB
- **SSD:** 512 GB
- **Integrated graphics:** Iris Xe (no official Hackintosh support; acceleration with WhateverXe)

I installed macOS Tahoe with OpenCore. Today the system runs version 26.7.5 (the December 22 update). The installer did not let me continue or select any disk because it asked for a firmware update. I tried to skip that check by editing OpenCore's `config.plist` from the macOS Terminal, and OpenCore stopped booting. So far I only have one PC, which is risky, so to recover the boot I connected the USB to my Smart TV, took out the damaged `config.plist`, and replaced it with a fixed one inside `EFI/OC`.

*The EFI, files and kexts I used during the project are in the repo files.*

## What is a Hackintosh?

A Hackintosh is a normal PC (not a Mac) that runs macOS. macOS is built for Apple hardware, so on a PC you have to "trick" the system into thinking it runs on a Mac. For that you use OpenCore, a bootloader that loads kexts (third-party drivers) and the patches that adapt the hardware.

## Why my case is different

- I only had one PC. Erasing the SSD to install macOS erased Windows 11. If something went wrong, I was left with no computer.
- The Iris Xe (integrated graphics of the i5-1235U) has no official macOS support. It is accelerated with unofficial kexts (WhateverXe), which are fragile and change between versions.
- The installer asked for a "firmware update" that blocked the disk. The real problem was the RestrictEvents kext (version 1.0.9) that did not apply `sbvmm`.
- OpenCore broke because of a type error in `config.plist` (the `Find`, `Mask`, `Replace` and `ReplaceMask` fields were text instead of `data`). With no other PC, I recovered the boot with an Android Smart TV and an iPhone.
- In the end macOS Tahoe 26.7.5 runs with Iris Xe acceleration (1536 MB).

## Frequently asked questions

**Can I copy this EFI as-is?** No. Every Hackintosh needs its own EFI (SMBIOS, serial, USB map, ACPI). This EFI is for my machine. Use it as a reference.

**What is OpenCore?** A bootloader that prepares the hardware so macOS boots on a PC.

**What are kexts?** Third-party drivers that macOS does not ship, for audio, network, battery, graphics, and so on.

**Why does `config.plist` have placeholders?** The original had my serial, MLB and SMBIOS UUID. I replaced them with placeholders so I do not publish personal data. Fill them in with your own values using GenSMBIOS.

**What if I break `config.plist`?** Always keep a copy. If you have no other PC, you can recover with a device that reads USB (TV, another phone) as I did.

## BIOS configuration

For the Iris Xe to work well and without problems on this PC, I disabled in the BIOS what is already disabled in the screenshots. The configuration I use:

![BIOS Boot menu](assets/bios-boot.jpg)

![BIOS Security menu](assets/bios-security.jpg)

![BIOS Configuration menu](assets/bios-configuration.jpg)

- **Boot:** Fast Boot disabled; USB Boot enabled.
- **Security:** Secure Boot disabled; Intel Platform Trust Technology disabled; Device Guard disabled.
- **Configuration:** SATA set to AHCI; virtualization, VT-d and Hyper-Threading disabled.

## Start

On December 21, 2026, after 4 days, I made a working EFI for my machine, so I prepared the OpenCore setup. OpenCore worked correctly and recognized macOS Tahoe Recovery with the EFI and kexts, so I installed macOS on my SSD from the USB.

I only have one PC, and the disk had Windows 11. To install on the SSD I had to erase it fully: macOS cannot be installed on NTFS, the format Windows left, so I formatted it as APFS (GUID scheme). The erase worked and the installer recognized the disk, but it did not let me choose it because it asked for a "firmware update". At first I suspected the SMBIOS, so I tried to change `config.plist` parameters from Terminal.

![Installer asking for a firmware update](assets/installer-firmware-error.jpg)

## First changes

> The disk number (`disk3s1`, `disk4s1`) changes between reboots. Check it with `diskutil list` before you copy any command.

1. I listed the disks:
```bash
diskutil list
```
2. I mounted my USB and entered the OpenCore folder:
```bash
diskutil mount /dev/disk4s1
cd /Volumes/EFI/EFI/OC
```
3. I made a backup (the long command below repeats it later, so it was redundant):
```bash
cp config.plist config.plist.bak
```
4. Before changing anything, I checked the current values:
```bash
echo "--- SMBIOS ---"
plutil -p config.plist | grep -E '"(SystemProductName|BoardProduct|UpdateSMBIOSMode)"'
echo "--- SECURITY ---"
plutil -p config.plist | grep -E '"(SecureBootModel|Vault)"'
echo "--- BOOT-ARGS ---"
plutil -p config.plist | grep -A2 '"boot-args"'
echo "--- APFS ---"
plutil -p config.plist | grep -E '"(MinDate|MinVersion)"'
echo "--- KEXTS ---"
ls Kexts
```

![Terminal checking SMBIOS and kexts](assets/terminal-smbios-check.jpg)

5. Some odd parameters showed up, so I overwrote values in the USB `config.plist`:
```bash
diskutil mount /dev/disk3s1 ; cd /Volumes/OPENCORE/EFI/OC && cp config.plist config.plist.bak && plutil -replace PlatformInfo.Generic.SystemProductName -string "iMac20,1" config.plist && plutil -replace PlatformInfo.Generic.BoardProduct -string "Mac-CFF7D910A743CAAF" config.plist && plutil -replace "NVRAM.Add.7C436110-AB2A-4BBB-A880-FE41995C9F82.boot-args" -string "-v keepsyms=1 panic=5 TSC_sync_margin=0 -no_compat_check -allow3d -disablegfxwakeup -igfxdvmt -wex-edp -keep revpatch=sbvmm -ctrsmt -nvme=aspm -vi2c-force-polling alcdelay=1000 shda-lang=en -btlfxboardid alcid=100" config.plist && plutil -replace Misc.Security.SecureBootModel -string "Disabled" config.plist && plutil -replace UEFI.APFS.MinDate -integer -1 config.plist && plutil -replace UEFI.APFS.MinVersion -integer -1 config.plist && plutil -lint config.plist && sync && echo
```
![Terminal with the plutil command](assets/terminal-plutil-replace.jpg)

> In this command `-wex-edp -keep` got split in two. The correct form is `-wex-edp-keep`; I fixed it later (then removed it).

## The failure

6. I rebooted with `reboot`, but the firmware error stayed the same. After researching, I tried to add a "Skip Board ID check" patch:
```bash
diskutil mount /dev/disk3s1 ; cd /Volumes/OPENCORE/EFI/OC && cp config.plist config.plist.bak2 && plutil -replace "Booter.Patch" -json '[{"Arch":"Any","Comment":"Skip Board ID check","Count":1,"Enabled":true,"Find":"<data>","Identifier":"Apple","Limit":0,"Mask":"<data>","Replace":"<data>","ReplaceMask":"<data>","Skip":0}]' config.plist && plutil -lint config.plist && sync && echo
```

![OpenCore boot error](assets/opencore-boot-error.jpg)

On reboot, OpenCore stopped fully (`Booter patch 0 is borked` / `Halting on critical error`). The fields `Find`, `Mask`, `Replace` and `ReplaceMask` had to be type `data`, but they were left with the literal text `"<data>"`. The log reports a type error in those fields, and that broke the boot.

## Recovery with the Smart TV

Technically I had no PC left: the SSD was empty and OpenCore did not boot. I thought of connecting the USB to my Smart TV with Android 12, which did recognize it.

1. I took out the damaged `config.plist` and uploaded it to MediaFire from Chrome on the TV.
2. I downloaded it on my iPhone 13 mini and asked Claude to fix it.
3. I uploaded the fixed file to MediaFire from the iPhone and downloaded it on the TV.
4. I deleted the damaged `config.plist`, put the new one in, and connected the USB to the PC again.

The PC recognized the USB and OpenCore booted again.

![EFI/OC folder](assets/efi-oc-folder.jpg)

## The solution to the firmware error

The root problem was the **RestrictEvents** kext: version 1.0.9 loaded, but it did not apply `sbvmm` in the installer. These were the changes:

- RestrictEvents updated from 1.0.9 to **1.1.6**, with `MaxKernel` empty.
- Boot-arg `revpatch=sbvmm`.
- SMBIOS changed from `iMac20,1` to `MacBookPro16,2` (same serial).
- I removed `BoardProduct` from `PlatformInfo > Generic`.
- Added `-disablegfxfirmware` and `-wex-edp`; then removed `-wex-edp`.

## Result

macOS Tahoe 26.7.5 working on the Lenovo V15 G3 IAP, with the Iris Xe accelerated (1536 MB).

![About This Mac](assets/about-this-mac.jpg)

![Installer with disk selected](assets/installer-disk-selected.jpg)

</details>
