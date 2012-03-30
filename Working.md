# Работа с SDK 830

## 1. Настройка окружения сборки

    cd /opt/elecard/DSP/sdk830
    . ./SDK_stb830_setup.sh

## 2. Сборка

    prjmake firmware

либо

    cd /opt/elecard/DSP/sdk830
    make firmware

Также можно воспользоваться сборкой с ведением лога. Лог будет записан в `/opt/elecard/DSP/sdk830/logs`

    prjlmake firmware

Прошивка с именем *.efp будет создана в директории `/opt/elecard/DSP/sdk830/build_stb830_24/firmware`.

## 3. Сборка отдельных компонент

Сборка компонент осуществляется следующим правилом: `prjmake <ИМЯ_ЦЕЛИ> sub=<ИМЯ_ПОДЦЕЛИ>`

    prjmake kernel sub=menuconfig                        - конфигурация ядра.
    prjmake kernel sub=uImage                            - сборка ядра.

initramfs, идентичные цели buildroot_i, br_i

    prjmake initramfs sub=menuconfig                     - конфигурация buildroot для initramfs.
    prjmake initramfs sub=busybox-menuconfig             - конфигурация busybox для initramfs.

rootfs, идентичные цели buildroot, br

    prjmake rootfs sub=menuconfig                        - конфигурация buildroot для rootfs.
    prjmake rootfs sub=busybox-menuconfig                - конфигурация busybox для rootfs.
    prjmake rootfs sub=<ИМЯ_ПАКЕТА>                      - сборка пакета для rootfs.
    prjmake rootfs sub=<ИМЯ_ПАКЕТА>-dirclean             - удаление распакованного и/или собранного пакета для rootfs.

## 4. Загрузка по NFS

1. Для работы с STB 830 по nfs необходимо установить nfs-сервер. Этот пакет называется `nfs-kernel-server` в opensuse и `nfs-utils` в RHEL и Fedora.
Также для создания и обновления экспортируемой файловой системы необходима утилита `sudo`
2. Необходимо включить nfs в локальной конфигурации сборки в файле `/opt/elecard/DSP/sdk830/build_stb830_24/.prjconfig`:
```
CONFIG_UNTAR_ROOTFS_FOR_NFS=y
```
3. Теперь нужно первый раз собрать экспортируемую файловую систему:
```
prjmake rootfs untar_rootfs
```
При последующих сборках прошивки rootfs_nfs будет обновляться автоматически.
4. Добавить путь экспортируемой файловой системы в `/etc/exports`
```
/opt/elecard/DSP/sdk830/build_stb830_24/rootfs_nfs *(rw,no_root_squash,no_all_squash,sync,nohide,subtree_check,crossmnt)
```
После чего перезапустить nfs-сервер.
5. В меню u-boot сет-топ-бокса задать переменные загрузки по сети:
```
setenv server_ip 192.168.200.3
setenv nfs_envs 'setenv nfs_path /opt/elecard/DSP/sdk830/build_stb830_24/rootfs_nfs; setenv eth_num 0'
setenv bootmode_nfs 'run setargs; run nfs_envs; run addnfs; run adddhcp; run addmac; run bootk2'
```
Опционально: установить загрузку по сети по-умолчанию:
```
setenv bootchoice _nfs
```
С этого момента загрузка по сети осуществляется командой u-boot
```
run bootmode_nfs
```
Чтобы установить по-умолчанию загрузку со встроенной флеш-памяти нужно воспользоваться командой u-boot
```
setenv bootchoice 3
```
Для того, чтобы сохранить установленные настройки u-boot, воспользуйтесь командой
```
saveenv
```

### Переменные окружения сборки

    $KDIR       - путь до исходников ядра (/opt/STM/STLinux-2.4/devkit/sources/kernel/linux-sh4)
    $BUILDROOT  - путь до сборочной папки (/opt/elecard/DSP/sdk830/build_stb830_24). Эта переменная не связана с buildroot-ом!
    $ROOTFS     - путь до rootfs (/opt/elecard/DSP/sdk830/build_stb830_24/rootfs)
    $STAGINGDIR - путь до staging для rootfs (/opt/elecard/DSP/sdk830/build_stb830_24/packages/buildroot/output_rootfs/staging)
    $INITRAMFS  - путь до initramfs (/opt/elecard/DSP/sdk830/build_stb830_24/initramfs)

### Тулчейн

    /opt/STM/STLinux-2.4/devkit/sh4         - кросс-компиляторы и утилиты
    /opt/STM/STLinux-2.4/devkit/sh4/target  - бинарные rpm-пакеты под платформу sh4 устанавливаются сюда

### Расположение основных исходных текстов sdk

    /opt/elecard/DSP/sdk830
     ├ bin                   - скрипты системы сборки
     ├ etc                   - правила системы сборки
     ├ setups                - переменные окружения сборки
     └ src
       ├ apps                - приложения с исходным кодом (elecard-apps)
       ├ buildroot           - патчи и настройки buildroot
       ├ initamfs            - файлы наложения initramfs (init-скрипты, настройки, и т.д.)
       ├ linux               - патчи и настройки stlinux
       ├ modules             - модули stlinux с открытым исходным кодом
       ├ rootfs              - файлы наложения rootfs
       └ update              - host-скрипты сборки прошивки и target-скрипты

### Расположение генерируемых sdk файлов

    /opt/elecard/DSP/sdk830/build_stb830_24 - директория для сборки образов initramfs, rootfs
     ├ comps
     │ ├ initramfs.cpio      - cpio образ initramfs-а (линкуется в ядро)
     │ ├ rootfs1             - jffs2 образ rootfs-а
     │ └ kernel1             - kernel с встроенным initramfs
     ├ firmware              - собранные прошивки
     ├ initramfs             - файловая система initramfs
     ├ packages
     │ └ buildroot           - buildroot устанавливается сюда
     ├ rootfs                - файловая система rootfs
     ├ rootfs_nfs            - экспортируемая файловая система для работы по nfs
     └ timestamps            - метки процесса сборки
