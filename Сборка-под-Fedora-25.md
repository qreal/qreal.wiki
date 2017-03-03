Можно посмотреть то, что написано в руководствах по сборке для Ubuntu. Лишним не будет.

`git clone`  

`git submodule update --init`

`dnf group install "C Development Tools and Libraries"`

`dnf install pulseaudio-libs-devel glib2-devel libubsan libusb-devel mesa-libGL-devel`  

`qmake -recursive`  

`make -j x`, где x = количеству логических ядер ЦП - 1


***

Если нужен чистый билд:

`make distclean`  

`git clean -dfx`  

qmake, make, после:
`qreal --clear-conf` скинуть конфигурацию, при новом билде могут подсасываться старые настройки