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
