Проще всего установить тулчейн используя утилиту stmyum. Для этого нам понадобятся следующие пакеты:

[stlinux24-host-deltarpm-3.4-5.i386.rpm](ftp://ftp.stlinux.com/pub/stlinux/2.4/updates/RPMS/host/stlinux24-host-deltarpm-3.4-5.i386.rpm)

[stlinux24-host-yum-3.2.24-29.i386.rpm](ftp://ftp.stlinux.com/pub/stlinux/2.4/updates/RPMS/host/stlinux24-host-yum-3.2.24-29.i386.rpm)

[stlinux24-host-filesystem-1.0-7.noarch.rpm](ftp://ftp.stlinux.com/pub/stlinux/2.4/STLinux/host/stlinux24-host-filesystem-1.0-7.noarch.rpm)

## 1. Устанавливаем stmyum
```
sudo rpm -i stlinux24-host-deltarpm-3.4-5.i386.rpm stlinux24-host-yum-3.2.24-29.i386.rpm stlinux24-host-filesystem-1.0-7.noarch.rpm
```
Опционально можно обновить только что установленный stmyum до последней версии:
```
sudo /opt/STM/STLinux-2.4/host/bin/stmyum update
```
Теперь нужно запретить stmyum самостоятельно устанавливать и обновлять STLinux. Для этого правим `/opt/STM/STLinux-2.4/host/etc/yum/yum.conf`, в секцию `[main]` добавляем строчку
```
exclude=stlinux24-STAPI-kernel-sh4
```
Также в `exlude` следует добавить набор кросс-компиляторов gcc версии 4.6.
```
stlinux24-cross-sh4-cpp-4.6.* stlinux24-cross-sh4-gcc-4.6.* stlinux24-cross-sh4-g++-4.6.* stlinux24-sh4-libgcc-4.6.* stlinux24-sh4-libstdc++-4.6.* stlinux24-sh4-libstdc++-dev-4.6.*
```
Их использование при компилировании ядра приводит к неработоспособности USB-хаба на STB830.

## 2. Устанавливаем тулчейн
```
sudo /opt/STM/STLinux-2.4/host/bin/stmyum install stlinux24-sh4-glibc-dev stlinux24-cross-sh4-gcc-4.5.\* stlinux24-cross-sh4-g++-4.5.\* stlinux24-sh4-libgcc-4.5.\* stlinux24-sh4-libstdc++-dev-4.5.\* stlinux24-host-u-boot-tools
```
(опционально) Устанавливаем пакеты для отладки:
```
sudo /opt/STM/STLinux-2.4/host/bin/stmyum install stlinux24-cross-sh4-gdb stlinux24-cross-sh4-st40load_gdb
```