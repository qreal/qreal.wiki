Для этого требуется:
* Исходники QReal и nxt-tools (репозитории https://github.com/qreal/qreal и https://github.com/qreal/tools)
* BitRock InstallBuilder (http://installbuilder.bitrock.com/download-installbuilder-for-qt-step-2.html, качать BitRock InstallBuilder 8 for Qt - Professional)
* Лицензия для BitRock InstallBuilder, которую нам любезно предоставили его разработчики (попросить у Знающих Людей)
* Интерпретатор F# (если установлена Visual Studio 2010 и выше, то он и так есть, где-нибудь вроде "C:\Program Files (x86)\Microsoft SDKs\F#\3.0\Framework\v4.0"), если нет, http://research.microsoft.com/en-us/projects/fsharp/
* Исполняемые файлы BitRock InstallBuilder и интерпретатора F# должны быть в путях (например, папки "C:\Program Files (x86)\BitRock InstallBuilder for Qt 8.5.1\bin" и "C:\Program Files (x86)\Microsoft SDKs\F#\3.0\Framework\v4.0"

Порядок действий:
* Пишем список изменений текущего релиза в https://github.com/qreal/qreal/blob/master/plugins/robots/editor/doc/changelog.txt
* Продвигаем версию в документации (<https://github.com/qreal/qreal/blob/master/plugins/robots/editor/doc/html/version.js>), в коде (<https://github.com/qreal/qreal/blob/master/plugins/robots/interpreters/interpreterCore/src/customizer.cpp#L27>) и в метамодели
(<https://github.com/qreal/qreal/blob/master/plugins/robots/editor/generated/robotsMetamodel.xml>)
* Если новая версия нарушает обратную совместимость, не забываем написать автоматический конвертатор qrs-проектов, созданных на старой версии. Для этого нужно добавить в (<https://github.com/qreal/qreal/blob/master/plugins/robots/interpreters/interpreterCore/src/managers/saveConvertionManager.cpp>) новый конвертатор, анналогичный уже написанным там, а также не забыть включить его в список в методе _converters()_ там же.
* Собираем версию в конфигурации release (qmake CONFIG-=debug CONFIG+=release qrealRobots.pro && mingw32-make -j8)
* Копируем nxt-tools из https://github.com/qreal/tools/tree/master/nxt-tools-windows в папку bin/nxt-tools
* Убеждаемся, что концы строк во всех файлах там в линуксовом стиле (\n), правим при необходимости (например, notepad++, search and replace \r\n на \n)
* Запускаем сборку инсталлятора (https://github.com/qreal/qreal/blob/master/installer/build-trik-studio.sh и https://github.com/qreal/qreal/blob/master/installer/build-trik-studio-without-nxt-tools.sh), указывая скрипту как параметры путь до Qt (до директории, содержащей bin и lib) и путь до Qt Installer Framework (его папки bin), например, sh build-trik-studio.sh C:/tools/Qt/5.3/mingw482_32 C:/tools/QtIFW-1.5.0/bin. При этом sh (например, из поставки git) должен быть в PATH.
* Если всё хорошо, в папке installer должны появиться 3 собранных инсталлятора, из них нужны только offline-версии.
* Проверяем один из инсталляторов на чистой виртуалке: что TRIKStudio запускается и не содержит лишних кнопок на тулбаре.
* Выкладываем собранные инсталляторы куда-нибудь в общедоступное место (Google Drive, например, только не забываем расшарить)
* Правим https://github.com/qreal/tools/blob/master/siteScripts/downloadCounter.html, добавляя в массив linksMap ссылки на новые инсталляторы, по аналогии с уже существующими
* Меняем ссылку linksMap["latest"] или linksMap["experimental"] там же
* Заливаем поправленный downloadCounter.html на хостинг neon.locum.ru с именем пользователя hosting_jzuken и паролем, который можно спросить у Знающих Людей, в папку ~/projects/qreal/htdocs. Для заливания можно пользоваться тулом http://winscp.net/eng/docs/lang:ru
* Идём на сайт http://robots.qreal.ru/, логинимся там (ссылка "Войти" снизу, на которую иногда надо нажать несколько раз, чтобы что-то произошло), убеждаемся, что есть права на редактирование, которые можно получить у Знающих Людей.
* Правим штуку с кнопкой "Скачать" слева. Саму кнопку трогать не надо, а вот текст под ней подправляем. Сделать это можно, нажав Shift-L или More -> Edit Site Layout.
* Идём в https://sites.google.com/site/qrealrobots/file-cabinet, тыкаем на Add link, в качестве ссылки указываем http://qreal.ru/downloadCounter.html?target=<то, что мы указали в downloadCounter.html в качестве ключа таблицы ссылок>, например, http://qreal.ru/downloadCounter.html?target=QRealRobots-2.4.0-windows-installer, в качестве Text to display пишем QReal:Robots <номер версии>, в качестве описания что-нибудь вроде "Автоматический инсталлятор для Windows", по аналогии с существующими ссылками. И так 4 раза
* Идём в https://sites.google.com/site/qrealrobots/project-updates, тыкаем на New post, пишем новость с названием QReal:Robots <номер версии> и содержанием, близким к содержимому чейнджлога. Добавляем туда ссылку на скачивание, не /latest, а http://qreal.ru/downloadCounter.html?target=QRealRobots-<номер версии>-windows-installer.
* Идём в https://plus.google.com/u/0/communities/116542272855481502925, добавляем анонс новой версии, в свободной форме, но со ссылкой на новость (и, желательно, со ссылкой на скачивание, тоже, на конкретную версию, а не latest)
* Ставим в основном репозитории тэг вида robots-<номер релиза>, например, robots-2.4.0.
* Коммитим изменения в оба репозитория (не забываем, что в qreal можно коммитить только в отдельную ветку, и потом делать пуллреквест). Не забываем закоммитить тэг.