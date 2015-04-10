Для установки toolchain-а есть несколько способов:

1. Из архива (предпочтительный вариант),

2. С помощью установщика stmyum.


## 1. Из архива.

Необходим архив: ftp://ftp.elecard.com/pub/stb830/toolchain//STLinux-2.4_120327.tgz 
```
sudo mkdir -p /opt/STM
user=`whoami` && group=`id -g` && sudo chown -R $user:$group /opt/STM
cd /opt/STM
tar -xzf STLinux-2.4_120327.tgz
```

## 2. С помощью установщика stmyum.
Проще всего установить тулчейн используя утилиту stmyum. Для этого нам понадобятся следующие пакеты:

[stlinux24-host-deltarpm-3.4-5.i386.rpm](ftp://ftp.stlinux.com/pub/stlinux/2.4/updates/RPMS/host/stlinux24-host-deltarpm-3.4-5.i386.rpm)

[stlinux24-host-yum-3.2.24-29.i386.rpm](ftp://ftp.stlinux.com/pub/stlinux/2.4/updates/RPMS/host/stlinux24-host-yum-3.2.24-29.i386.rpm)

[stlinux24-host-filesystem-1.0-7.noarch.rpm](ftp://ftp.stlinux.com/pub/stlinux/2.4/STLinux/host/stlinux24-host-filesystem-1.0-7.noarch.rpm)

Кроме того, для установки yum необходим пакет `libxml2-python`

### 2.1. Устанавливаем stmyum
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

### 2.2. Устанавливаем тулчейн
```
sudo /opt/STM/STLinux-2.4/host/bin/stmyum install stlinux24-sh4-glibc-dev stlinux24-cross-sh4-gcc stlinux24-cross-sh4-g++ stlinux24-sh4-libgcc stlinux24-sh4-libstdc++ stlinux24-sh4-libstdc++-dev stlinux24-host-u-boot-tools
```
(опционально) Устанавливаем пакеты для отладки:
```
sudo /opt/STM/STLinux-2.4/host/bin/stmyum install stlinux24-cross-sh4-gdb stlinux24-cross-sh4-st40load_gdb
```