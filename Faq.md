
## Как заменить обои на новые, нескушные?

Существует несколько типов скучных обоев, подчеркивающих нашу индивидуальность.

 1. Красочный логотип Элекарда (video coding guru ©) 


 Этот логотип является частью приложения fb_logo. На данный момент используется формат bmp 32bpp, но с помощью напильника и кросс-компилятора легко превращается в любой нужный.
 Для того, чтобы новое лого попало в прошивку, нужно вручную запустить 
```
prjmake initramfs
```
 На данный момент лого загрузки рисуется четко посредине экрана.
 2. Скукоживающаяся заставка перед появлением значков главного меню 


 Это [source:elecard-apps/StbMainApp/images/splash.jpg splash.jpg из StbMainApp]. Картинка может иметь любой формат, поддерживаемый сеттопом (JPG, PNG). Имя файла задается дефайном `INTERFACE_SPLASH_IMAGE`, который может быть переопределен в окружении разработки, например:
```
export INTERFACE_SPLASH_IMAGE="mysplash.png"
make -C $PRJROOT/src/apps/StbMainApp clean all install
```
 Файл заставки следует разместить в `$PRJROOT/src/apps/StbMainApp/images/`, тогда он будет установлен вместе с остальными автоматически. 


 Сплэш растягивается на весь экран без сохранения пропорций (interface_showSplash() в [source:elecard-apps/StbMainApp/src/interface.c interface.c])
 3. Скучная черная обоина. 


 На ее месте должна была быть красочная [source:elecard-apps/StbMainApp/images/wallpaper.jpg wallpaper.jpg], но на STi7105 настолько медленно рисуются картинки, что пришлось отказаться от этой затеи. Если вы считаете, что пользователи никуда не торопятся, то смело открывайте [source:elecard-apps/StbMainApp/src/interface.c interface.c] и правьте `interface_displayBackground()`. Файл заставки можно поменять на любой другой, с той разницей, что дефайн `INTERFACE_WALLPAPER_IMAGE` должен определять полный путь до картинки на сеттопе:
```
cp mywallpaper.jpg $ROOTFS/usr/share/images/
export INTERFACE_WALLPAPER_IMAGE=/usr/share/images/mywallpaper.jpg
make -C $PRJROOT/src/apps/StbMainApp clean all install
```
 Обои рисуются в оригинальном размере в центре экрана.

## Как изменить размер значков в главном/любом меню?

Размер значков забит константой в исходниках. Поэтому любые значки будут скалироваться к указанному размеру.
Эти (и другие, отвечающие за работу интерфейса) константы расположены в [source:elecard-apps/StbMainApp/src/interface.h StbMainApp/src/interface.h] и доступны для изменения из SDK 830. 


За размер значков главного меню отвечает константа `INTERFACE_BIG_THUMBNAIL_SIZE`, за остальные значки `INTERFACE_THUMBNAIL_SIZE`.

## Как собрать прошивку, подписанную на обновление по HTTP?

Настройка обновления хранится в hwconfig, и может быть изменена скриптом обновления:
```
hwconfigManager l 0 UPURL 'http://smithy.elecard.net.ru/stb830_st/firmware/STB830_last.efp'
# форсирует поиск сетевого обновления при первом запуске после выполнения скрипта:
hwconfigManager s 0 UPFOUND 1
# Если необходимо, чтобы сеттоп проверял сетевые обновления каждый раз во время загрузки, раскоментируйте следующую строчку
# hwconfigManager s 0 UPNET 1
```

## Как собрать прошивку, подписанную на обновление по мультикасту?

С помощью скрипта обновления:
```
# в примере используется адрес 234.4.4.4, обратите внимание на обратный порядок байт!
hwconfigManager s 0 UPADDR 0x040404EA
hwconfigManager s 0 UPPORT 4323
```
[wiki:Updater/Manual#%D0%9F%D0%B5%D1%80%D0%B5%D0%BC%D0%B5%D0%BD%D0%BD%D1%8B%D0%B5%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D1%8B%D0%BE%D0%B1%D0%BD%D0%BE%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D1%8F. Подробнее о переменных, использующихся в Updater]

## Как собрать прошивку, в которой по умолчанию будут прописаны URL плейлиста IPTV и URL электронного ТВ-гида EPG?

Эти настройки хранятся в настройках приложения (файл `/var/etc/elecard/StbMainApp/settings.conf` на сеттопе). 


Для того, чтобы назначить настройки по-умолчанию, в прошивку следует добавить файл `/etc/defaults/elecard/StbMainApp/settings.conf` с предустановленными параметрами:
```
# /etc/defaults/elecard/StbMainApp/settings.conf
RTPPLAYLIST=http://elecard.tv/playlist/telebreeze.xspf
# использовать URL плейлиста:
RTPUSEPLAYLIST=1
RTPEPG=http://elecard.tv/playlist/epg.php
```
Таким образом, после сброса настроек сеттопа из меню Настройки, этот файл будет использоваться в качестве первоначальных параметров. 


В SDK этот файл следует положить в overlay корневой файловой системы ($PRJROOT/src/rootfs/overlay):
` /opt/elecard/DSP/sdk830/src/rootfs/overlay/etc/defaults/elecard/StbMainApp/settings.conf `

Для того, чтобы назначить данные настройки сразу во время обновления, следует использовать в скрипте обновления утилиту edcfg:
```
# update
edcfg /var/etc/elecard/StbMainApp/settings.conf set RTPPLAYLIST 'http://elecard.tv/playlist/telebreeze.xspf'
edcfg /var/etc/elecard/StbMainApp/settings.conf set RTPUSEPLAYLIST 1
edcfg /var/etc/elecard/StbMainApp/settings.conf set RTPEPG 'http://elecard.tv/playlist/epg.php'
```
Таким образом нужные настройки будут применены с сохранением всех остальных предустановленных пользователем параметров.

## Как посмотреть/переписать/очистить proxy?

Настройки прокси хранятся в файле `/var/etc/proxy` и читаются системой во время загрузки. Любые изменения этого файла после загрузки не повлияют на работу уже запущенных на сеттопе приложений.
Поэтому после изменения/удаления файла рекомендуется перезагрузить приставку.
Пример настройки прокси с помощью удаленной telnet-сессии:
```
[root@buildroot /]# cat /var/etc/proxy
cat: can't open '/var/etc/proxy': No such file or directory
[root@buildroot /]# echo 'http://192.168.1.2:3128' > /var/etc/proxy
[root@buildroot /]# reboot
```

## Как посмотреть/переписать и включить/выключить адреса прошивки по http/udp?

Настройки обновления прошивки хранятся в hwconfig, для управления которой используется приложение `hwconfigManager` на сеттопе.
Запустив `hwconfigManager` без параметров можно посмотреть краткую инструкцию по использованию.
Описание используемым программой обновления настроек можно найти в [wiki:Updater/Manual#%D0%9F%D0%B5%D1%80%D0%B5%D0%BC%D0%B5%D0%BD%D0%BD%D1%8B%D0%B5%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D1%8B%D0%BE%D0%B1%D0%BD%D0%BE%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D1%8F. руководстве].
Пример чтения настроек:
```
# прочитать порт UDP-обновления
[root@buildroot /]# hwconfigManager h 0 UPPORT
VALUE: FFFF10E3
# 10E3 - порт обновления 4323 в шестнадцатеричной форме

# прочитать IP-адрес UDP-обновления
[root@buildroot /]# hwconfigManager i 0 UPADDR
VALUE: 234.4.4.4

# прочитать адрес HTTP-обновления
[root@buildroot /]# hwconfigManager a 0 UPURL
VALUE: http://smithy.elecard.net.ru/stb830_st/firmware/STB830_last.efp
```

## Куда девается кнопка Выкл из главного меню?

Кнопка Выкл добавляется или удаляется, чтобы поддерживать равным количество элементов в строчках, иначе расположение значков становится неровным, а навигация - неочевидной.


Чтобы кнопка Выкл появлялась всегда, стоит изменить функцию `void menu_buildMainMenu()` в [source:elecard-apps/StbMainApp/src/menu_app.c StbMainApp/src/menu_app.c]. Вот эти строчки:
```
	switch( interface_getMenuEntryCount( _M &interfaceMainMenu ))
	{
		case 4:case 6:case 9: break;
		default:
			str = _T("SHUTDOWN");
			interface_addMenuEntry(_M &interfaceMainMenu, str, power_callback, NULL, thumbnail_power);
	}
```

## Как в скрипте установить параметр меню Видео и Аудио -> Размер элементов интерфейса -> Большой? 

```
	edcfg /var/etc/elecard/StbMainApp/settings.conf set GRAPHICS_MODE 720x480

```

Всего вариантов три:
720x480
1280x720
1920x1080

произвольные сочетания не допускаются 

## Как в скрипте прописать адрес ntp сервера?

```
NTP_SERVER=192.168.1.1

cat << NTPD_EOF > /var/etc/ntpd 
NTPSERVERS="$NTP_SERVER"
NTPD=yes
NTPDATE=yes
NTPDATE_OPTS="-t 5"
NTPD_EOF 

```

## Как в скрипте прописать нужный часовой пояс?

```
Пример:

tz=Omsk
rm -f /var/etc/localtime
ln -s /usr/share/zoneinfo/Russia/$tz /var/etc/localtime

echo "Timezone set to $tz" > /dev/console 

```

## Приставка зависает на заставке

После обновления с github прошивка собирается успешно, но
при запуске приставки на последней картинке при загрузке приставка зависает (на
этой картинке написано Elecard iTelec). Зависание происходит на том месте, когда должна быть анимаци (картинка
уменьшается квадратами).

С такими симптомами нужно сделать 
```
make -C $PRJROOT/src/apps/StbMainApp clean 
```
и пересобрать прошивку. 

