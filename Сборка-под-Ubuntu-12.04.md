# Сборка под Ubuntu 12.04 x86
Что требуется сделать, чтобы настроить рабочее окружение, получить и собрать QReal с чистой Ubuntu 12.04 из консоли. Проще скачать и поставить Qt SDK с qt-project.org, но не всегда возможно (например, на билд-сервере).
## Установка необходимых пакетов
* Устанавливаем gcc 4.8, по умолчанию в 12.04 4.6, которым QReal не компилится.
  * sudo add-apt-repository ppa:ubuntu-toolchain-r/test -y
  * sudo apt-get update -qq
  * sudo apt-get install g++-4.8
  * sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.8 50
  * sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-4.8 50
* Устанавливаем свежую Qt 5, по умолчанию в 12.04 4.8, с которой QReal не соберётся
  * sudo add-apt-repository "deb http://archive.ubuntu.com/ubuntu trusty universe"
  * sudo add-apt-repository "deb http://archive.ubuntu.com/ubuntu trusty main"
  * sudo add-apt-repository ppa:canonical-qt5-edgers/qt5-beta2 -y
  * sudo apt-get update
  * sudo apt-get install qdbus qmlscene qt5-default qt5-qmake qtbase5-dev-tools qtchooser qtdeclarative5-dev xbitmaps xterm libqt5svg5-dev qttools5-dev qtscript5-dev libqt5gui5 libqt5quick5 libqt5widgets5 qtbase5-dev libqt5quick5 libqt5quickparticles5 libqt5quicktest5 libqt5scripttools5 libqt5designer5 libqt5designercomponents5 libqt5help5 libgl1-mesa-dev libgbm1 libgles2-mesa-dev libgl1-mesa-glx libglapi-mesa -y


## Получение и сборка проекта
* git clone https://github.com/qreal/qreal.git --- эта команда склонит git-репозиторий QReal в подпапку qreal текущей папки.
* cd qreal --- перейти в только что полученную рабочую папку
* qmake CONFIG+=debug qrealRobots.pro --- подготовить сборку в отладочной конфигурации проект QReal:Robots. Можно собирать с опцией CONFIG+=release, тогда нельзя будет отлаживаться, зато бинарники будут поменьше и работать будет побыстрее. Можно собирать вместо QReal:Robots любой другой проект, .pro-шник которого есть в этой папке.
* make -j7 --- запустить сборку в 7 параллельных потоков. Число потоков рекомендуется выставлять на 1 меньше количества логических ядер процессора.
