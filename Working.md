# Работа с SDK 830

## 1. Настройка окружения сборки
```
cd /opt/elecard/DSP/sdk830
. ./SDK_stb830_setup.sh
```
## 2. Сборка
```
prjmake firmware
```
либо
```
cd /opt/elecard/DSP/sdk830
make firmware
```
Также можно воспользоваться сборкой с ведением лога. Лог будет записан в /opt/elecard/DSP/sdk830/logs
```
prjlmake firmware
```
Прошивка с именем *.efp будет создана в директории /opt/elecard/DSP/sdk830/build_stb830_24/firmware.

### Переменные окружения сборки
```
$KDIR                            - путь до исходников ядра (/opt/STM/STLinux-2.4/devkit/sources/kernel/linux-sh4)
$BUILDROOT                       - путь до сборочной папки (/opt/elecard/DSP/sdk830/build_stb830_24). Эта переменная не связана с buildroot-ом!
$ROOTFS                          - путь до rootfs (/opt/elecard/DSP/sdk830/build_stb830_24/rootfs)
$STAGINGDIR                      - путь до staging для rootfs (/opt/elecard/DSP/sdk830/build_stb830_24/packages/buildroot/output_rootfs/staging)
$INITRAMFS                       - путь до initramfs (/opt/elecard/DSP/sdk830/build_stb830_24/initramfs)
```
### Тулчейн
```
/opt/STM/STLinux-2.4/devkit/sh4                                       - кросс-компиляторы и утилиты
/opt/STM/STLinux-2.4/devkit/sh4/target                                - бинарные rpm-пакеты под платформу sh4 устанавливаются сюда
```
### Расположение основных исходных текстов sdk
```
/opt/elecard/DSP/sdk830/bin                                           - скрипты системы сборки
/opt/elecard/DSP/sdk830/src/initramfs/overlays                        - патч-наложение на initramfs
/opt/elecard/DSP/sdk830/src/rootfs/overlays                           - патч-наложение на rootfs
```
### Расположение генерируемых sdk файлов
```
/opt/elecard/DSP/sdk830/build_stb830_24                               - папка для сборки образов initramfs, rootfs
/opt/elecard/DSP/sdk830/build_stb830_24/packages/buildroot            - buildroot устанавливается сюда
/opt/elecard/DSP/sdk830/build_stb830_24/comps/initramfs.cpio          - cpio образ initramfs-а (линкуется в ядро)
/opt/elecard/DSP/sdk830/build_stb830_24/comps/rootfs1                 - jffs2 образ rootfs-а
/opt/elecard/DSP/sdk830/build_stb830_24/comps/kernel1                 - kernel с встроенным initramfs
/opt/elecard/DSP/sdk830/build_stb830_24/rootfs                        - промежуточный rootfs (не предназначен для работы по nfs!)
/opt/elecard/DSP/sdk830/build_stb830_24/rootfs_nfs                    - rootfs for share via nfs
```
