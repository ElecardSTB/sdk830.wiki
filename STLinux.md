На данный момент sdk830 поддерживает только следующую версию STLinux:

[stlinux24-STAPI-kernel-sh4-2.6.32.42_stm24_V4.0](ftp://ftp.stlinux.com/pub/stlinux/2.4/stapi/RPMS/stlinux24-STAPI-kernel-sh4-2.6.32.42_stm24_V4.0-208.noarch.rpm)

## 1. Установка исходных текстов STLinux
```
sudo rpm -i stlinux24-STAPI-kernel-sh4-2.6.32.42_stm24_V4.0-208.noarch.rpm
```

## 2. Установка драйвера stmfb
```
sudo /opt/STM/STLinux-2.4/host/bin/stmyum install stlinux24-host-stmfb-source
```
## 3. Доступ на запись в директорию с исходными текстами
```
user=`whoami` && group=`id -g` && sudo chown -R $user:$group /opt/STM/STLinux-2.4/devkit/sources
```
