# Установка
1. Заходим в конфиг buildroot для rootfs    

2. Включаем Qt
`Package Selection for the target  --->
Graphic libraries and applications (graphic/text)  --->
[*] Qt  --->`
3. Настраиваем необходимые опции

freetype2 support (System freetype2)
JPEG support (System libjpeg)
PNG support (System libpng)
TIFF support (System libtiff)
zlib support (System zlib)
(sh4)  The embedded platform we are making Qt for
Graphics drivers  --->
  [ ] Linux Framebuffer # опционально, нет аппаратного ускорения графики
  [*] directFB
Mouse drivers --->
  [*] pc
Keyboard drivers  --->
  [*] tty
  [ ] linux input # опционально, не используется
[*]   XML Module
[*]     XML Patterns Module # Необходим для работы QtQuick XmlListModel
[ ]   JavaScriptCore JIT compiler # должен быть выключен, не поддерживается на sh
[*]   Script Module # Необходим для QtQuick
4. Остальные опции настраиваем по своему усмотрению
5. Собираем Qt
prjmake rootfs sub=qt
Настраиваем параметры directfb на STB для работы прозрачности:
# В файл /etc/directfbrc добавить следующие параметры
pixelformat=ARGB
bg-color=00000000
# bg-none должен быть выключен
Настраивем вывод в directfb по-умолчанию для Qt-приложений
# В окружение на сеттопе добавляем
export QWS_DISPLAY=directfb
Как запускать Qt-приложения
cd /usr/share/qt-4.8.0/examples/animation/appchooser
./appchooser -qws
Как сделать приложение прозрачным
Установить нужному виджету (обычно, основному) прозрачный background:

#include <QApplication>
#include <QDeclarativeView>
int main(int argc, char * argv[])
{
    QApplication app(argc, argv);
    
    QDeclarativeView view;
    view.setStyleSheet("background:transparent;"); // [1] Makes widget transparent
    view.show();

    return app.exec();
}
Как вариант, вместо использования строчки [1] можно создать файл стиля подобного содержания:

// stylesheet.qss
QDeclarativeView { background:transparent; }
и запускать приложение с этим стилем:

./myqtapp -qws -stylesheet stylesheet.qss