# Настройка сборки QReal в [Qt Creator](https://www.qt.io/ru/download/)

 1. Откройте pro-файл проекта в Qt Creator
 2. Создайте сборки по одной для самой свежей установленной у вас версии SDK (не младше 5.5) для debug- и release-режимов
 3. Откройте в главном окне закладку Project (Ctrl+5)
 4. Выберите debug-конфигурацию сборки
 5. Там же в графе Make запишите в Make arguments __-jn__, где n = <число ядер вашего процессора> - 1
 6. В пункте Clean Steps удалите (нажав крестик) текущую строку.
 7. Там же добавьте свою: Add clean Step -> Custom process step, запишите в Command __git__,
    а в Command arguments __clean -xdf [-e file1 -e file2 ...]__, где в [] необязательная часть, а file1, file2... -
    файлы, нужные вам в каталоге проекта (например, удобные скрипты). Они не будут удалены.
 8. Вернитесь к п. 4, выберите вверху окна release-конфигурацию сборки и повторите шаги 5-9

Также пользуйтесь [ccache](http://ru.wikipedia.org/wiki/Ccache) для ускорения сборки.


# Настройка редактора Qt Creator в соответствии со стайлгайдом QReal.

1. Откройте окно настроек (Tools -> Options...)
2. Во вкладке _Text Editor_ -> _Behaviour_ в поле _Tab Policy_ выберите в списке _Tabs Only_, размер таба установите равным 4. В поле _Align continuation lines_ выберите _With Spaces_.
3. Во вкладке _C++_ -> _Code Style_ скопируйте конфигурацию Qt [built-in], дайте ей имя типа _Qt-with-tabs_. Выберите эту конфигурацию. Нажмите _Edit..._. В открывшемся окне повторите действия предыдущего шага.
4. Во вкладке _C++_ -> _File Naming_ снимите галочку с пункта _Lower case file names_.
5. Там же в поле _License template_ выберите файл _installer/licenses/license_template.txt_ от корня проекта.
6. Нажмите OK.