Помимо автоматического модульного тестирования разрабатываемого приложения необходимо также проверять корректность пользовательского интерфейса. Для С++ и Qt существует довольно мало бесплатных кроссплатформенных средств, позволяющих выполнять тестирование UI и умеющих это делать в стиле юнит-тестов с предоставлением красивого отчёта. В качестве такого средства был выбран [Sikuli](http://sikuli.org/).

## Установка
Для комфортной работы требуется:   
- выполнить инструкции на [этой](http://sikuli.org/download.shtml) странице   
- установить python
- скачать [HTMLTestRunner](http://tungwaiyip.info/software/HTMLTestRunner_0_8_2/HTMLTestRunner.py) и [XMLTestRunner](http://www.rittau.org/python/xmlrunner.py) для генерации красивых отчётов

## Запуск
Можно работать напрямую с Sikuli IDE.   
Тесты можно запускать из консоли: ./sikuli-ide.sh -r test.sikuli   
Подробнее [тут](http://sikuli.org/docx/faq/010-command-line.html)

## Общий алгоритм работы
[Подробнее](http://sikuli.org/docx/)   
Язык написания тестов - python, расширенный специальными функциями sikuli. Поэтому следует синтаксис принятый в питоне.   
Тесты бывают трёх типов: обычный (просто записываем последовательность действий и вставляем нужные проверки), юнит-тест (обязательно должны быть определены функции setUp(self), tearDown(self) и хотя бы одна функция с префиксом test. Перед каждым таким тестом сначала будет вызван setUp, а после - tearDown), юнит-тест в классе, отнаследовавшемся от питоновского unittest.TestCase (аналог jUnit'а на питоне). Последний позволяет группировать тесты и использовать xml и html test runner'ы для вывода красивых отчётов. Примеры всех трёх типов будут ниже.   
Также в тестах можно использовать import'ы на другие питоновские скрипты или java-библиотеки, но всё это должно удовлетворять синтаксису питона. Перед выполением теста в IDE необходимо его сохранить. В пути к сохранению не должно различных символов типа '-', скобочек и т.п. Простые тесты нужно запускать при помощи обычной кнопки запуска, юнит-тесты же через ctrl+u и кнопку 'run'. Тесты с отчетами и import'ами надо запускать из консоли. Также обязательно нужно следить за правильной табуляцией.

## Примеры
### Простой тест
![simple](https://github.com/qreal/qreal/wiki/images/gui-testing/simple_test.png)

### Просто юнит-тест
![simple_unit](https://github.com/qreal/qreal/wiki/images/gui-testing/simple_unit_test.png)

### Юнит-тест с unittest.TestCase и текстовым выводом (default unittest output)
![simple_unittest](https://github.com/qreal/qreal/wiki/images/gui-testing/simple_with_unittest.png)   
Добавление import unittest обязательно. Текстовый отчёт будет выводится в консоль.

### Использование других видов отчётов
**HTMLTestRunner**. Чтобы получить отчёт в виде .html файла ([пример](http://tungwaiyip.info/software/sample_test_report.html)) нужно:   
- сделать import HTMLTestRunner, предварительно положив HTMLTestRunner.py в папку, где расположен тест (либо корректно добавить пути, например, sys.path.append('/some/path'))   
- выбрать тесткейс, файл для отчёта (пример использует файлы предыдущего), настроить runner и запустить тесты   
suite = unittest.TestLoader().loadTestsFromTestCase(FirstTests)   
outfile = open("report.html", "w")   
runner = HTMLTestRunner.HTMLTestRunner(stream=outfile, title='Test Report', description='This is example')   
runner.run(suite)

**XMLTestRunner**. Чтобы получить отчёт в виде .xml файла, похожего на отчёт gtest'а, нужно:   
- сделать from xmlrunner import *, проделав аналогичную операцию с xmlrunner.py   
- выбрать тесткейс, запустить тесты, указав файл отчёта   
suite = unittest.TestLoader().loadTestsFromTestCase(FirstTests)   
result = XMLTestRunner(file("report.xml", "w")).run(suite)

### Импорт тесткейсов из других файлов
Чтобы не хранить все тесты в одном файле, рекомендуется писать каждый тесткейс в отдельном файле, а потом делать их импорт и добавлять в suite. Для корректной работы в каждом таком файле должен присутствовать from sikuli import * и import unittest   
Например, если рассмотреть изначальный пример и вынести TestCase FirstTests в отдельный файл, то в главном файле, который будет собирать все тесты, запускать их и генерировать отчёт, надо будет добавить строку from FirstTests import * (если тест сохранён в той же папке и сохранение называется FirstTests.sikuli), а остальное без изменений. Для добавления многих тесткейсов в один suite нужно написать:   
suite.addTests(unittest.TestLoader().loadTestsFromTestCase(SecondTests))