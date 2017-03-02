# Сборка под Ubuntu 14.04
Что требуется сделать, чтобы настроить рабочее окружение, получить и собрать QReal с чистой Ubuntu 14.04.
## Установка необходимых пакетов
* Ставим g++ 4.9.2, потому как в репозитории Ubuntu 14.04 лежит g++ 4.8.2, с которым QReal не соберётся.
  * sudo add-apt-repository ppa:ubuntu-toolchain-r/test
  * sudo apt-get update
  * sudo apt-get install g++-4.9
  * sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.9 50
  * sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-4.9 50
* качаем и устанавливаем версию Qt с www.qt.io/download-open-source/. В установщике надо отметить последнюю версию Qt и модули Qt Script и Qt Multimedia.
* sudo apt-get install libgl1-mesa-dev --- реализация OpenGL, нужна самой Qt, но может не поставиться автоматом.

## Получение и сборка проекта
* git clone https://github.com/qreal/qreal.git --- эта команда склонит git-репозиторий QReal в подпапку qreal текущей папки.
* cd qreal --- перейти в только что полученную рабочую папку
* Получить подмодули командами git submodule init и git submodule update
* qmake CONFIG+=debug qrealRobots.pro --- подготовить сборку в отладочной конфигурации проект QReal:Robots. Можно собирать с опцией CONFIG+=release, тогда нельзя будет отлаживаться, зато бинарники будут поменьше и работать будет побыстрее. Можно собирать вместо QReal:Robots любой другой проект, .pro-шник которого есть в этой папке.
* make -j7 --- запустить сборку в 7 параллельных потоков. Число потоков рекомендуется выставлять на 1 меньше количества логических ядер процессора.