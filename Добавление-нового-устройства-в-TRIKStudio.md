Положим, в некотором конструкторе есть новое устройство (датчик, мотор, что-то ещё), которое хочется использовать из TRIKStudio. Данное руководство описывает, как это сделать.

## Общая теория

Взаимодействие с любыми устройствами в TRIKStudio возможно в режиме интерпретации и в режиме генерации. При этом доступ из пользовательской программы к устройству может осуществляться через блоки и через сенсорные переменные. Сенсорные переменные позволяют использовать значения датчиков в математических выражениях так, будто это обычная переменная, блоки же позволяют делать с устройствами что угодно (что позволяет API устройств). Любое устройство в TRIKStudio подключается к некоторому порту, который может соответствовать реальному порту контроллера, к которому можно подключить несколько разных устройств, а может быть "фиктивным" портом для конкретного устройства. Если к одному порту может быть подключено несколько разных устройств, этот порт будет виден в виджете конфигурации, чтобы дать возможность пользователю сказать, что именно у него там за устройство. Одно устройство может быть подключено к разным портам, например, гироскоп может иметь три "фиктивных" порта --- для осей X, Y и Z соответственно (in fact, в TRIKStudio это будут три разных устройства, но реализованы они могут быть одним классом). Порту может соответствовать сенсорная переменная, куда записывается значение на этом порту. Каждое устройство наследует от класса Device, где описывается, во-первых, что это за устройство, во-вторых, что это устройство в принципе может делать. Обычно устройству соответствует интерфейс и реализации для каждой модели робота, которая поддерживает устройство --- например, двумерная модель или реальный робот в режиме интерпретации.

## Добавление нового устройства

### Описание устройства
* Понять, на что из иерархии устройств из InterpreterBase или устройств для конкретного конструктора больше похоже добавляемое устройство. Существующие устройства смотреть здесь:
  * InterpreterBase --- https://github.com/qreal/qreal/tree/master/plugins/robots/interpreters/interpreterBase/include/interpreterBase/robotModel/robotParts
  * ТРИК --- https://github.com/qreal/qreal/tree/master/plugins/robots/interpreters/trikKitInterpreter/src/robotModel/parts
  * NXT --- https://github.com/qreal/qreal/tree/master/plugins/robots/interpreters/nxtKitInterpreter/src/robotModel/parts
  * EV3 --- https://github.com/qreal/qreal/tree/master/plugins/robots/interpreters/ev3KitInterpreter/src/robotModel/parts
  * В других конструкторах предполагается что будет примерно так же
* Унаследоваться от выбранного устройства, создав интерфейс в соответствующей папке с конструктором, для которого устройство реализуется.
  * В Q_CLASSINFO("name", ...) пишем придуманный произвольно идентификатор устройства, но уникальный внутри системы. По нему мы потом будем ссылаться на устройства внутри генератора и в прочих местах.
  * Q_CLASSINFO("friendlyName", ...) пишем, как это устройство будет видно пользователю в окне конфигурации.
  * Q_CLASSINFO("simulated", "true") пишем, если устройство поддерживается на симуляционной модели (2D модель).
  * В public:-секции нам потребуется конструктор, принимающий объекты DeviceInfo и PortInfo. Туда же добавляем объявления всех методов, которые потребуются для режима интерпретации при реализации блоков. Если устройство не планируется использовать в режиме интерпретации, то можно оставить только конструктор.
* Прописать вновь описанное устройство в модель робота, в конструктор, по аналогии с https://github.com/qreal/qreal/blob/master/plugins/robots/interpreters/trikKitInterpreter/src/robotModel/trikRobotModelBase.cpp#L27. 
  * addAllowedConnection принимает структуру PortInfo, в которой задаётся имя порта для нового устройства, сенсорная переменная, ему соответствующая и прочие полезные штуки, а также список устройств, которые могут быть подключены к порту
  * Методы наподобие https://github.com/qreal/qreal/blob/master/plugins/robots/interpreters/trikKitInterpreter/src/robotModel/trikRobotModelBase.cpp#L117 нужны для того, чтобы писать меньше кода, когда надо сослаться в модели на устройство по его DeviceInfo (например, в методе createDevice), считается хорошим тоном описать такой метод для нового устройства, но не обязательно.
* Новую сенсорную переменную, если она есть, надо описать в документации соответствующего конструктора, например, для ТРИК, здесь: https://github.com/qreal/qreal/blob/master/plugins/robots/editor/doc/html/trik.html#L287

### Добавление в модель робота

Если планируется поддержать устройство в режиме интерпретации или в двумерной модели.
* реализовать интерфейс для реального робота и для двумерной модели (или либо для одного, либо для другого). Например, для реального робота ТРИК реализация добавляется сюда: https://github.com/qreal/qreal/tree/master/plugins/robots/interpreters/trikKitInterpreter/src/robotModel/real/parts. Реализация должна обеспечивать взаимодействие с соответствующим устройством реального робота в режиме интерпретации (по USB/Bluetooth/WiFi, в зависимости от возможностей конструктора).
* Прописать написанную реализацию в метод createDevice модели робота, для которой эта реализация писалась. Например, в случае с ТРИК, сюда: https://github.com/qreal/qreal/blob/master/plugins/robots/interpreters/trikKitInterpreter/src/robotModel/real/realRobotModelBase.cpp#L68
  * Для реальной модели ТРИК значения датчиков обновляются через службу телеметрии --- на робот шлётся запрос вида "sensor: <имя порта>". Так что для корректной работы нового датчика нужна поддержка в телеметрии в рантайме.

### Генерация сенсорной переменной
Если требуется, чтобы генерировался код на текстовом языке для использования сенсорной переменной.
* Создаём в папке templates папки нужным с генератором для нужного конструктора в подпапке sensors темплейт для генерации сенсорной переменной, который должен называться так же, как имя нового устройства. Например, https://github.com/qreal/qreal/blob/master/plugins/robots/generators/trik/trikQtsGenerator/templates/sensors/infrared.t
  * Можно поменять папку, где хранятся темплейты под новое устройство, переопределив в генераторе метод variableTemplatePath класса DeviceVariables, по образу и подобию https://github.com/qreal/qreal/blob/master/plugins/robots/generators/trik/trikGeneratorBase/src/parts/trikDeviceVariables.cpp
* Дописываем вновь созданный темплейт в templates.qrc 
* Если в темплейте используется порт, к которому подключено устройство (метка @@PORT@@), то, скорее всего, имя порта из внутреннего надо отконвертить к тому, который понимается выбранным для генерации рантаймом. Это делается описанием темплейта в папке templates/ports с именем файла, совпадающим с именем порта, который надо отконвертить, и содержанием, соответствующим отконверченному значению (см. PortNameConverter::convert). См., например, https://github.com/qreal/qreal/tree/master/plugins/robots/generators/nxt/nxtOsekCGenerator/templates/ports 
  * Опять-таки, не забываем добавить новые темплейты в templates.qrc

### Добавление нового блока
Если хочется работать с устройством не только через сенсорные переменные.
* Прописываем блок в метамодель визуального языка по аналогии с другими блоками, тут: https://github.com/qreal/qreal/blob/master/plugins/robots/editor/generated/robotsMetamodel.xml
* Не забываем добавить новый блок в палитру, https://github.com/qreal/qreal/blob/master/plugins/robots/editor/generated/robotsMetamodel.xml#L2673
* Дописываем создание блока в фабрику блоков соответствующего конструктора, например, для ТРИК: https://github.com/qreal/qreal/blob/master/plugins/robots/interpreters/trikKitInterpreter/src/blocks/trikBlocksFactory.cpp#L36. Если поддерживать блок в режиме интерпретации или в 2д-модели не нужно, достаточно возвращать экземпляр qReal::interpretation::blocks::EmptyBlock --- на палитру блок попадёт, интерпретатор будет его игнорировать, но генератор использовать сможет.
* Дописываем блок как поддерживаемый в нужные модели (реальный робот или двумерная модель), например (для ТРИК), сюда: https://github.com/qreal/qreal/blob/master/plugins/robots/interpreters/trikKitInterpreter/src/blocks/trikBlocksFactory.cpp#L131
* Если в какой-то из моделей блок не должен быть доступен, его можно показывать в палитре серым цветом, прописав его имя, например (для ТРИК), сюда: https://github.com/qreal/qreal/blob/master/plugins/robots/interpreters/trikKitInterpreter/src/blocks/trikBlocksFactory.cpp#L197
* Собираем редактор и переводим тексты для новых блоков, делая lupdate на https://github.com/qreal/qreal/blob/master/plugins/robots/editor/generated/translations.pro, затем linguist на обновлённую .ts-ку. Не забываем собрать qrtranslations.pro, чтобы увидеть изменения в переводах.
* Дописываем новые блоки в документацию, например, для ТРИК, сюда: https://github.com/qreal/qreal/blob/master/plugins/robots/editor/doc/html/trik.html#L48

### Поддержка блока в генераторе
* Добавляем класс-генератор, соответствующий блоку, к набору простых генераторов нужного конструктора. Например, для ТРИК это https://github.com/qreal/qreal/tree/master/plugins/robots/generators/trik/trikGeneratorBase/src/simpleGenerators
* Добавить соответствующие темплейты, на которые ссылаются вновь написанные генераторы. Не забыть добавить их в templates.qrc. Обратите внимание, что если класс-генератор пишется обычно для всего конструктора целиком, то темплейты пишутся для каждого целевого языка отдельно. 
  * Если в одном из целевых языков добавляемая функциональность не поддерживается (например, в ТРИК на F# нет Mailbox-ов), в этот целевой язык можно шаблоны не добавлять.
* Дописываем новые генераторы в фабрику для соответствующего конструктора. Например, в ТРИК это https://github.com/qreal/qreal/blob/master/plugins/robots/generators/trik/trikGeneratorBase/src/trikGeneratorFactory.cpp#L50

### Поддержка блока в режиме интерпретации
* Выбираем наиболее близкий по смыслу блок из https://github.com/qreal/qreal/tree/master/plugins/robots/interpreters/interpreterBase/include/interpreterBase/blocksBase/common
* Наследуемся от подходящего блока (https://github.com/qreal/qreal/blob/master/plugins/robots/interpreters/interpreterBase/include/interpreterBase/blocksBase/common/deviceBlock.h --- корень иерархии, ещё часто полезен https://github.com/qreal/qreal/blob/master/plugins/robots/interpreters/interpreterBase/include/interpreterBase/blocksBase/common/waitBlock.h или https://github.com/qreal/qreal/blob/master/plugins/robots/interpreters/interpreterBase/include/interpreterBase/blocksBase/common/waitForSensorBlock.h), наследника создаём в папке с блоками соответствующего интерпретатора. Например, для ТРИК здесь: https://github.com/qreal/qreal/tree/master/plugins/robots/interpreters/trikKitInterpreter/src/blocks/details