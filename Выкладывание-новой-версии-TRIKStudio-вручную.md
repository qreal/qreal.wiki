## Для этого требуются
* Исходники QReal (репозиторий https://github.com/qreal/qreal) и trikRuntime (репозиторий https://github.com/trikset/trikRuntime).
* Возможность собрать QReal под Windows, а trikRuntime --- под Linux с установленным TRIK-SDK (подробности [здесь](https://github.com/trikset/trikRuntime/wiki/%D0%A1%D0%B1%D0%BE%D1%80%D0%BA%D0%B0-trikRuntime)), для сборки trikRuntime подойдёт девелоперская виртуалка, которую можно взять [отсюда](http://195.19.241.150/packages/updates/vm-sdk/)
* Доступ к гитхабовским репозиториям [trik-runtime-builds](https://github.com/qreal/trik-runtime-builds) и [nxt-tools](https://github.com/qreal/nxt-tools) (убедитесь, что доступ не заблокирован Роскомнадзором)
* Дистрибутив Qt Installer Framework >= 2.0.

## Порядок действий
### Версии и сборка
* Продвигаем версию trikRuntime в <https://github.com/trikset/trikRuntime/blob/master/trikKernel/include/trikKernel/version.h>
* Собираем trikRuntime под архитектуру ARM в релизной конфигурации [по инструкции](https://github.com/trikset/trikRuntime/wiki/%D0%A1%D0%B1%D0%BE%D1%80%D0%BA%D0%B0-trikRuntime)
* Запаковываем результат сборки в .tar.gz-архив, выполнив команду `tar cvfzh trikRuntime.tar.gz *` из папки с результатами сборки (`bin/arm-release/`)
* Коммитим и пушим получившийся архив в репозиторий [trik-runtime-builds](https://github.com/qreal/trik-runtime-builds) с комментарием вида, например, v3.0.0-rc2.
* Пишем список изменений текущего релиза в https://github.com/qreal/qreal/blob/master/plugins/robots/editor/doc/changelog.txt
* Продвигаем версию TRIKStudio в документации (<https://github.com/qreal/qreal/blob/master/plugins/robots/editor/doc/html/version.js>), в коде (<https://github.com/qreal/qreal/blob/master/plugins/robots/interpreters/interpreterCore/src/customizer.cpp#L27>), в метамодели
(<https://github.com/qreal/qreal/blob/master/plugins/robots/editor/generated/robotsMetamodel.xml>) и в инсталляторе (во всех релевантных файлах из <https://github.com/qreal/qreal/tree/master/installer/config>, должно быть три штуки)
* Продвигаем требуемую версию TRIKRuntime в (<https://github.com/qreal/qreal/blob/master/plugins/robots/utils/include/utils/requiredVersion.h>)
* Продвигаем версию в файлах конфигурации (например, <https://github.com/qreal/qreal/blob/master/installer/packages/trik-studio/ru.qreal.root.trik.core/meta/package.xml>, *-N, где N: 1 - альфа, 2 - бета, 3 - релиз кандидат, 4 - релиз)
* Если новая версия нарушает обратную совместимость, не забываем написать автоматический конвертатор qrs-проектов, созданных на старой версии. Для этого нужно добавить в (<https://github.com/qreal/qreal/blob/master/plugins/robots/interpreters/interpreterCore/src/managers/saveConvertionManager.cpp>) новый конвертатор, аналогичный уже написанным там, а также не забыть включить его в список в методе _converters()_ там же.
* Собираем версию в конфигурации release (qmake CONFIG-=debug CONFIG+=release qrealRobots.pro && mingw32-make -j8)
* Запускаем сборку инсталлятора (https://github.com/qreal/qreal/blob/master/installer/build-trik-studio.sh), указывая скрипту как параметры путь до Qt (до директории bin) и путь до Qt Installer Framework (также директории bin), например, sh build-trik-studio.sh C:/tools/Qt/5.3/mingw482_32/bin C:/tools/QtIFW-1.6.0/bin. При этом sh (например, из поставки git) должен быть в PATH.
* В конце работы скрипта будет предложено залить изменения на downloads.trikset.com. Для тестовых билдов сообщение можно проигнорировать, нажав Ctrl-C. Обратите внимание, что как только пакеты дойдут до сервера, всем пользователям будет предложено обновить версию, поэтому допускать это следует только в случае 100% рабочей версии. Пароль к ssh можно спросить у Знающих Людей.
* Если все хорошо, в результате работы скрипта должны появиться онлайн- и оффлайн-версии инсталлятора. Каждый следует переименовать в стиле TRIKStudio-<версия>-[online | offline]-[windows | linux]-installer.
* Проверяем один из инсталляторов на чистой виртуалке: что TRIKStudio запускается и не содержит лишних кнопок на тулбаре.
* Заливаем TRIKRuntime на ТРИК из TRIKStudio, перезагружаем робот, убеждаемся, что новый рантайм работает (пробуем тестировать моторы и датчики в меню "Настройки").
* Проверяем на реальных роботах один из примеров в папке examples установленной TRIKStudio: ТРИК, NXT, EV3, проверяем работоспособность всех примеров из поставки на двумерной модели.

### Выкладывание
* Выкладываем собранные инсталляторы куда-нибудь в общедоступное место (Google Drive, например, только не забываем расшарить)
* Правим https://github.com/qreal/tools/blob/master/siteScripts/downloadCounter.html, добавляя в массив linksMap ссылки на новые инсталляторы, по аналогии с уже существующими
* Меняем ссылку linksMap["latest"] или linksMap["experimental"] там же
* Заливаем поправленный downloadCounter.html на хостинг neon.locum.ru с именем пользователя hosting_jzuken и паролем, который можно спросить у Знающих Людей, в папку ~/projects/qreal/htdocs. Для заливания можно пользоваться тулом http://winscp.net/eng/docs/lang:ru
* Идём на сайт http://robots.qreal.ru/, логинимся там (ссылка "Войти" снизу, на которую иногда надо нажать несколько раз, чтобы что-то произошло), убеждаемся, что есть права на редактирование, которые можно получить у Знающих Людей.
* Правим штуку с кнопкой "Скачать" слева. Саму кнопку трогать не надо, а вот текст под ней подправляем. Сделать это можно, нажав Shift-L или More -> Edit Site Layout.
* Идём в https://sites.google.com/site/qrealrobots/file-cabinet, тыкаем на Add link, в качестве ссылки указываем http://qreal.ru/downloadCounter.html?target=<то, что мы указали в downloadCounter.html в качестве ключа таблицы ссылок>, например, http://qreal.ru/downloadCounter.html?target=TRIKStudio-3.0.0-windows-installer, в качестве Text to display пишем TRIKStudio <номер версии>, в качестве описания что-нибудь вроде "Инсталлятор для Windows", по аналогии с существующими ссылками. И так столько раз, сколько собрано инсталляторов.
* Идём в https://sites.google.com/site/qrealrobots/project-updates, тыкаем на New post, пишем новость с названием TRIKStudio <номер версии> и содержанием, близким к содержимому чейнджлога. Добавляем туда ссылку на скачивание, не /latest, а http://qreal.ru/downloadCounter.html?target=TRIKStudio-<номер версии>-windows-installer.
* Идём в https://plus.google.com/u/0/communities/116542272855481502925, добавляем анонс новой версии, в свободной форме, но со ссылкой на новость (и, желательно, со ссылкой на скачивание, тоже, на конкретную версию, а не latest)

### Финализация
* Коммитим изменения в репозиторий QReal (не забываем, что в qreal можно коммитить только в отдельную ветку, и потом делать пуллреквест)
* Ставим в репозитории QReal тэг вида trikStudio-<номер релиза>, например, trikStudio-3.0.0
* Коммитим изменения в репозиторий tools (downloadCounter.html)
* Коммитим изменения в репозиторий trikRuntime
* Ставим в репозитории trikRuntime аннотированный тэг с номером версии, например, командой `git tag -a -m"v3.0.0-rc2" v3.0.0-rc2`
* Пушим все коммиты (вместе с тэгами, `git push --tags`)
* Пишем письмо в рассылку команды ТРИК с сообщением о новом релизе и ссылкой на скачивание. Оно служит системщикам сигналом о том, что можно собрать новую прошивку с trikRuntime, автоматически получаемым по последнему аннотированному тэгу.