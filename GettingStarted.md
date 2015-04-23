# Подготовка к работе с SDK 830

## Пререквизиты

Для работы с sdk830 вам понадобятся установить необходимые пакеты на HOST систему.
* Для rpm-based дистрибутивов (CentoOS, Fedora):

 ```
yum install git subversion wget gcc gcc-c++ make libtool gettext \
dos2unix patch bison flex texinfo ncurses-devel libuuid-devel \
zlib-devel lzo-devel libproc-processtable-perl
```
* Для deb-based дистрибутивов (Debian,Ubuntu):

 ```sh
sudo apt-get install git subversion wget gcc g++ make libtool gettext \
dos2unix patch bison flex texinfo ncurses-dev uuid-dev liblzo2-dev \
libproc-processtable-perl rpm
```

## 1. Подготовка файловой системы. STLinux toolchain.

[[Toolchain]]

## 2. Репозитории исходных кодов Elecard

Подразумевается, что sdk будет установлен в /opt/elecard/DSP
```sh
sudo mkdir -p /opt/elecard
user=`whoami` && group=`id -g` && sudo chown -R $user:$group /opt/elecard
mkdir -p /opt/elecard/DSP
cd /opt/elecard/DSP/
```
Клонируем базовый репозиторий
```sh
git clone https://github.com/ElecardSTB/sdk830 sdk830
```
Необходимо создать папку под tarballs, либо создать ссылку на уже имеющуюся папку.
В tarballs будут скачиваться исходники пакетов, необходимых для сборки.
```sh
mkdir /opt/elecard/DSP/tarballs
cd /opt/elecard/DSP/sdk830
ln -s ../tarballs ./
```
Клонируем репозиторий с приложениями
```sh
git clone https://github.com/ElecardSTB/elecard-apps /opt/elecard/DSP/sdk830/src/apps
```
## 3. Первая сборка

Необходимо выполнить первую сборку:
```
cd /opt/elecard/DSP/sdk830
source ./SDK_stb830_setup.sh
prjlmake
```
В первый раз собираются все компоненты, поэтому на весь процесс уходит от 30 минут до 2,5 часов (при сборке в виртуальной машине). Во второй и следующие разы сборки, основная масса компонент не пересобирается, что по времени значительно быстрее (около одной минуты).

## 4. Начало работы
[[Working]]