# Работа с SDK 830

## 1. Настройка окружения SDK
```
    cd /opt/elecard/DSP/sdk830
    source ./SDK_stb830_setup.sh
```
## 2. Сборка прошивки
```
    prjmake firmware
```
Также можно воспользоваться сборкой с ведением лога. Лог будет записан в `/opt/elecard/DSP/sdk830/logs`
```
    prjlmake firmware
```
Прошивка с именем *.efp будет создана в директории `/opt/elecard/DSP/sdk830/build_stb830_24/firmware`.

## 3. Сборка отдельных компонент

Сборка компонент осуществляется следующим правилом: `prjmake <ИМЯ_ЦЕЛИ> sub=<ИМЯ_ПОДЦЕЛИ>`:

    prjmake kernel sub=menuconfig                        - конфигурация ядра.
    prjmake kernel sub=uImage                            - сборка ядра.

initramfs, идентичные цели buildroot_i, br_i:

    prjmake initramfs sub=menuconfig                     - конфигурация buildroot для initramfs.
    prjmake initramfs sub=busybox-menuconfig             - конфигурация busybox для initramfs.

rootfs, идентичные цели buildroot, br:

    prjmake rootfs sub=menuconfig                        - конфигурация buildroot для rootfs.
    prjmake rootfs sub=busybox-menuconfig                - конфигурация busybox для rootfs.
    prjmake rootfs sub=<ИМЯ_ПАКЕТА>                      - сборка пакета для rootfs.
    prjmake rootfs sub=<ИМЯ_ПАКЕТА>-dirclean             - удаление распакованного и/или собранного пакета для rootfs.

Сборка всех компонент (без генерации прошивки):

    prjmake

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
5. В терминале загрузчика u-boot сет-топ-бокса, задать переменные загрузки по сети:

Для работы по DHCP:
```
setenv server_ip 192.168.200.3
setenv nfs_path '/opt/elecard/DSP/sdk830/build_stb830_24/rootfs_nfs'
setenv bootmode_nfs 'run setargs; run addnfs; run adddhcp; run addmac; run bootk2'
```
Для работы со статическим ip:
```
setenv my_ip 192.168.200.2
setenv server_ip 192.168.200.3
setenv eth_num 0
setenv bootmode_nfs 'run setargs; run addnfs; run addip; run addmac; run bootk2'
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
setenv bootchoice _main
```
Для того, чтобы сохранить установленные настройки u-boot, воспользуйтесь командой
```
saveenv
```

## 5. Обновление SDK
Для обновления репозитариев, в терминале с настроенным окружением SDK, нужно выполнить команду:
```
gitup
```