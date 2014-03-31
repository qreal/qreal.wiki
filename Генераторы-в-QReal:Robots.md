# Проблема
QReal:Robots - платформа, которая в идеале должна поддерживать кучу разных роботических конструкторов. Соответственно этой потребности, должен существовать механизм максимально быстрого и простого создания генератора диаграммы в код на каком-либо языке. Данный мануал содержит информацию о текущей реализации механизма генерации кода в QReal:Robots с описанием процесса создания нового генератора. 

# Как создать плагин-генератор

## Первые шаги
Покажем примерные шаги для создания нового генератора на примере генератора в выдуманный язык _sample_.

Все генераторы предлагается размещать в папке _plugins/robots/generators_. Создаем там папку с будущим генератором, в нашем случае _sampleGenerator_. С точки зрения плагинной системы QReal генератор ничем не будет отличаться от обычного тул-плагина. Поэтому на крайний случай всегда остается возможность написать генератор “с нуля” (в первое время в проекте так и было сделано, генераторов было всего два, на деле использовался один). Однако существует возможность сильно облегчить себе труд, воспользовавшись готовым фреймворком для генерации. Набор вспомогательных классов располагается в библиотеке _robotsGeneratorBase_ в той же папке _plugins/robots/generators_. Поэтому предлагается сразу прилинковаться к этой библиотеке, а также включить путь до ее исходников в includepath. Отсюда .pro-файл (в нашем случае _sampleGenerator.pro_) будет выглядеть примерно так:

	QT += widgets

	CONFIG += c++11

	TEMPLATE = lib
	CONFIG += plugin
	DESTDIR = ../../../bin/plugins/
	MOC_DIR = .moc
	RCC_DIR = .moc
	OBJECTS_DIR = .obj

	LIBS += -L../../../../bin -lqrkernel -lqrutils -lqrrepo -lrobotsGeneratorBase

	INCLUDEPATH += \
		$$PWD/../robotsGeneratorBase/ \
		$$PWD/../../../../ \
		$$PWD/../../../../qrgui \

	# workaround for http://bugreports.qt.nokia.com/browse/QTBUG-8110
	# when fixed it would become possible to use QMAKE_LFLAGS_RPATH
	!macx {
		QMAKE_LFLAGS += -Wl,-O1,-rpath,$$PWD/../../../../bin/
		QMAKE_LFLAGS += -Wl,-rpath,$$PWD/../../../../bin/plugins/
	}

	TRANSLATIONS = sampleGenerator_ru.ts

	RESOURCES = \
		$$PWD/templates.qrc \

	HEADERS += \
		# Some headers here
	SOURCES += \
		# Some sources here

Следующий шаг - создание главного класса тул-плагина, где будет описана, в некотором смысле, вся внешняя часть генератора (метаинформация плагина, пункты меню и прочее), другими словами, все, кроме самого генератора. Предлагается наследовать такой класс не от _ToolPluginInterface_, как обычно, а от _RobotsGeneratorPluginBase_. Там уже реализованы некоторые методы взаимодействия с движком QReal, например, вывод сгенерированного кода в текстовую вкладку когда надо и т.д. Минимальные версии .h- и .cpp-файлов примерно такие:

_sampleGeneratorPlugin.h:_

	#pragma once
	
	#include <robotsGeneratorPluginBase.h>
	
	namespace qReal {
	namespace robots {
	namespace generators {
	namespace sample {
	
	/// Plugin for generation code on Sample language
	class SampleGeneratorPlugin : public RobotsGeneratorPluginBase
	{
		Q_OBJECT
		Q_PLUGIN_METADATA(IID "qReal.robots.sampleGenerator.SampleGeneratorPlugin")
	
	public:
		SampleGeneratorPlugin();
	
		~SampleGeneratorPlugin() override;
	
		QList<qReal::ActionInfo> actions() override;
	
	private:
		MasterGeneratorBase *masterGenerator() override;
		void regenerateExtraFiles(QFileInfo const &newFileInfo) override;
		QString defaultFilePath(QString const &projectName) const override;
		QString extension() const override;
		QString extDescrition() const override;
		QString generatorName() const override;
	
		/// Action that launches code generator
		QAction mGenerateCodeAction;
	
		/// Translator object for this plugin
		QTranslator mAppTranslator;
	};
	
	}
	}
	}
	}

_sampleGeneratorPlugin.cpp:_

	#include "sampleGeneratorPlugin.h"
	
	#include <QtWidgets/QApplication>
	#include <QtCore/QFileInfo>
	
	#include "sampleMasterGenerator.h"
	
	using namespace qReal;
	using namespace qReal::robots::generators;
	using namespace sample;
	
	SampleGeneratorPlugin::SampleGeneratorPlugin()
	{
		mAppTranslator.load(":/sampleGenerator_" + QLocale::system().name());
		QApplication::installTranslator(&mAppTranslator);
	}
	
	SampleGeneratorPlugin::~SampleGeneratorPlugin()
	{
	}
	
	QList<ActionInfo> SampleGeneratorPlugin::actions()
	{
		QAction * const generateCodeAction = new QAction(tr("Generate Sample code"), this);
		ActionInfo generateCodeActionInfo(&mGenerateCodeAction, "generators", "tools");
		connect(&mGenerateCodeAction, SIGNAL(triggered()), this, SLOT(generateCode()));

		return { generateCodeActionInfo };
	}
	
	MasterGeneratorBase *SampleGeneratorPlugin::masterGenerator()
	{
		return new SampleMasterGenerator(*mRepo
				, *mMainWindowInterface->errorReporter()
				, mMainWindowInterface->activeDiagram());
	}
	
	void SampleGeneratorPlugin::regenerateExtraFiles(QFileInfo const &newFileInfo)
	{
		Q_UNUSED(newFileInfo);
	}
	
	QString SampleGeneratorPlugin::defaultFilePath(QString const &projectName) const
	{
		return QString("sample/%1/%1.qts").arg(projectName);
	}
	
	QString SampleGeneratorPlugin::extension() const
	{
		return "smpl";
	}
	
	QString SampleGeneratorPlugin::extDescrition() const
	{
		return tr("Sample Source File");
	}
	
	QString SampleGeneratorPlugin::generatorName() const
	{
		return "Sample";
	}

## Внутренняя инфраструктура

На данный момент у нас полностью готова внешняя часть генератора. Переходим к реализации внутренней архитектуры. За инфраструктурную часть отвечают три класса:
* Мастер-генератор
* Кастомизатор
* Фабрика

### Мастер-генератор

Это своего рода контроллер, управляющий всем процессом генерации. На самом деле, если не отходить от стандартной схемы генерации, то мастер-генератор получится очень маленьким в размерах: он всего-навсего должен уметь инстанциировать кастомизатор, а также решать, куда генерировать файл и говорить, поддерживает ли наш целевой язык _goto_ или что-то в этом роде для генерации неструктурированных диаграмм (пример такого случая реализован в генераторе для ТРИК). Как вариант, он может генерировать какие-либо дополнительные к самому коду файлы (как, например, мейкфайлы и .oil-файлы для nxtOSEK). Приведем здесь минимальную версию мастер-генератора для нашего случая:

_sampleMasterGenerator.h_

	#pragma once
	
	#include <masterGeneratorBase.h>
	
	namespace qReal {
	namespace robots {
	namespace generators {
	namespace sample {
	
	/// Master generator implementation for Sample language
	class SampleMasterGenerator : public MasterGeneratorBase
	{
	public:
		SampleMasterGenerator(qrRepo::RepoApi const &repo
				, ErrorReporterInterface &errorReporter
				, Id const &diagramId);
	
	private:
		GeneratorCustomizer *createCustomizer() override;
		QString targetPath() override;
		bool supportsGotoGeneration() const override;
	};
	
	}
	}
	}
	}

_sampleMasterGenerator.cpp_

	#include "sampleMasterGenerator.h"
	#include "sampleGeneratorCustomizer.h"
	
	using namespace qReal::robots::generators::sample;
	
	SampleMasterGenerator::SampleMasterGenerator(qrRepo::RepoApi const &repo
			, ErrorReporterInterface &errorReporter
			, Id const &diagramId)
		: MasterGeneratorBase(repo, errorReporter, diagramId)
	{
	}
	
	qReal::robots::generators::GeneratorCustomizer *SampleMasterGenerator::createCustomizer()
	{
		return new SampleGeneratorCustomizer(mRepo, mErrorReporter);
	}
	
	QString SampleMasterGenerator::targetPath()
	{
		return QString("%1/%2.smpl").arg(mProjectDir, mProjectName);
	}
	
	bool SampleMasterGenerator::supportsGotoGeneration() const
	{
		return false;
	}

### Кастомизатор

Кастомизатор - следующий логический уровень управления генерацией. Кастомизатор предоставляет возможность декларативно описать некоторые (уже более продвинутые аспекты) генерации. 

Например, кастомизатор позволяет определить семантику блоков с точки зрения потока управления, т.е. явно указать, что вот такой вот блок имеет семантику условного блока (т.е. от него должно отходить две связи, по одной из которых пойдет исполнение), такой вот блок имеет семантику распараллеливания, а другие - обыкновенную семантику с одним входом и одним выходом. На самом деле в базовой реализации (класс _GeneratorCustomizer_) уже задана семантика для стандартного набора блоков, так что такое расширение имеет смысл при реализации кардинально новой модели робота. 

Как обязательная для реализации в каждом кастомизаторе фича - инстанциация следующего уровня управления процессом генерации - фабрики. На самом деле, опять же, если в генераторе не требуется поддержать кардинально новые фичи, то кастомизатор получится весьма минималистичным:

_sampleGeneratorCustomizer.h_:

	#pragma once
	
	#include <generatorCustomizer.h>
	#include "sampleGeneratorFactory.h"
	
	namespace qReal {
	namespace robots {
	namespace generators {
	namespace sample {

	/// Generator customizer for Sample language generation process
	class SampleGeneratorCustomizer : public GeneratorCustomizer
	{
	public:
		SampleGeneratorCustomizer(qrRepo::RepoApi const &repo
				, ErrorReporterInterface &errorReporter);
	
		GeneratorFactoryBase *factory() override;
	
	private:
		SampleGeneratorFactory mFactory;
	};
	
	}
	}
	}
	}

_sampleGeneratorCustomizer.cpp_:

	#include "sampleGeneratorCustomizer.h"
	
	using namespace qReal::robots::generators::sample;
	
	SampleGeneratorCustomizer::SampleGeneratorCustomizer(qrRepo::RepoApi const &repo
			, ErrorReporterInterface &errorReporter)
		: mFactory(repo, errorReporter)
	{
	}
	
	qReal::robots::generators::GeneratorFactoryBase *SampleGeneratorCustomizer::factory()
	{
		return &mFactory;
	}

### Фабрика

Осталось реализовать последнюю и самую большую инфраструктурную часть нашего генератора - фабрику простейших компонентов генерации. На самом деле, из всех инфраструктурных классов, этот самый субъективный для каждого отдельно взятого генератора. По сути, каждая фабрика попросту добавляет, заменяет или удаляет производство стандартных компонентов из базового класса - _GeneratorFactoryBase_. Поэтому для того, чтобы понять, как реализовать фабрику для нашего случая, предлагается сначала посмотреть именно на базу всех фабрик. Ничего интеллектуальнее, чем просто инстанциация готовых компонентов на этом этапе происходить не будет, поэтому перейдем сразу к описанию таких компонентов.


## Конкретные компоненты генерации

Если не считать фабрики, на этом этапе готова вся инфраструктурная часть. Переходим к написанию конкретной части, т.е. компонентов, которые непосредственно будет заниматься генерацией готового кода.

### Генерация потока управления

Диаграммы в QReal:Robots, в отличие, например, от Robolab, не обязаны быть структурированными. Это означает, что их не всегда можно сгенерировать в код без goto. Таким образом, нам необходимо отделить генерацию самого шаблона программы, ее потока управления, скелета от конкретного кода (дабы не поддерживать два генератора в рамках, казалось бы одного). Более того, в будущем могут понадобиться потоки управления в continuation-стиле (например, если мы будем генерировать код на функциональных языках или просто в асинхронном стиле). 

Идея такого разделения проста: генератор потока управления выдает на выходе не готовый код, а объектное дерево, соответствующее коду и полностью отражающее его структуру, а потом на это дерево наращивается конкретный код (генерацией которого занимаются так называемые "простые генераторы (simple generators)", соответствующие секции "Generators" в базовой фабрике).

Подробно процесс построения такого вот объектного дерева, называемого нами семантическим, будет описан позже, сейчас важен только сам факт разделения генерации на два этапа.

### Простые генераторы

Простые генераторы служат для производства готового куска кода, соответствующего какому-либо одному блоку или одной конструкции в семантическом дереве. 

Рассмотрим для примера процесс генерации для блока "Задержка" в наш язык _sample_. Пусть целевой код, который мы хотим сгенерировать для этого блока в случае, если пользователь хочет подождать 2 секунды, выглядит так:

	sample_delay(2000);

Тогда мы можем написать простой генератор, который просто берет на вход id нашего блока и репозиторий, затем берет значение свойства Delay блока, соответствующего данному id и подставляет его в нужную строку. Например:

	return QString("sample_delay(%1);").arg(repo.property(id, "Delay").toString());

Но писать такое каждый раз для каждого нового блока и для каждого нового языка вообще не этично. Что говорить, лениво просто даже пересоздавать кучу классов, соответствующую каждому блоку в языке. Данная проблема решена следующим образом.

Нет необходимости писать генераторы для уже известных блоков. Т.е. в библиотеке _robotsGeneratorBase_ уже реализованы все генераторы для стандартных блоков, которые могут встретиться в любом языке. При необходимости их можно заменять, просто переопределив метод инстанциации нужных генераторов в фабрике. Но как переиспользовать один и тот же генератор для разных языков? Каждая реализация такого переиспользуемого генератора просто читает захардкоженный в нем файл, путь к которому начинается с переопределенного в кастомизаторе префикса. Т.е., например, этот самый блок задержки просто лезет в папку, указанную в кастомизаторе, ищет там файл _wait/timer.t_. В этом файле для нашего случая будет написано 

	sample_delay(@@DELAY@@);

В самом классе генератора декларативно описано, что нужно взять содержимое этого файла и подставить вместо него свойство данного блока _Delay_ вместо метки _@@DELAY@@_. Таким образом, нет необходимости переопределять весь набор генераторов в каждом новом плагине, есть возможность просто скопировать и поменять содержимое всех файлов с самим кодом, при необходимости дополнив множество простых генераторов.

### Конвертеры

На самом деле, просто подстановки значения свойства вместо метки (в нашем примере свойства _Delay_ вместо  _@@DELAY@@_) недостаточно для всех возможных вариантов значения этого свойства. Например, что делать если вместо _2000_ в свойстве задано некоторое арифметическое выражение, скажем, 

	2000 * sensor1

при сенсоре касания на первом порту (тогда данный блок ждет 2 секунды, если сенсор касания нажат и ничего не делает, если нет). Тогда на выходе мы должны выдать следующее:

	sample_delay(2 * sample_read_touch_sensor(sample_port1));

Понятно также, что такая ситуация относится к любому блоку, в котором можно написать целочисленное выражение. Для решения этой проблемы вместо примитивной подстановки вместо метки введено понятие _привязки_ (класс _Binding_ в библиотеке _robotsGeneratorBase_). Как этим воспользоваться? Вот, к примеру, код простого генератора блока "Задержка" в переиспользуемой реализации:

	#include "timerGenerator.h"
	#include "generatorCustomizer.h"
	
	using namespace qReal::robots::generators::simple;
	
	TimerGenerator::TimerGenerator(qrRepo::RepoApi const &repo
			, GeneratorCustomizer &customizer
			, Id const &id
			, QObject *parent)
		: BindingGenerator(repo, customizer, id, "wait/timer.t", 
				{ Binding::createConverting("@@DELAY@@", "Delay", customizer.factory()->intPropertyConverter()) }
				, parent)
	{
	}

Данный кусок кода просто декларативно описывает, что нужно сделать, чтобы получить нужный результат. Нужно взять содержимое файла _"wait/timer.t"_ и привязать свойство _Delay_ к метке _@@DELAY@@_, предварительно пропустив его значение через конвертер целочисленных свойств, который сам знает, какие вхождения переменных на что заменить и т.д. 

В библиотеке _robotsGeneratorBase_ уже реализована готовая иерархия конвертеров, многие из них также параметризованы файлами, поэтому для их переиспользования часто можно просто заменить содержимое этого файла-шаблона _.t_.

### Другие вспомогательные компоненты

Как выяснилось, простых генераторов в сочетании с конвертерами все равно недостаточно для покрытия всех задач генерации. Например, нужна отдельная логика, запоминающая все вызовы подпрограмм и генерирующая точно такой же код для них, выводящая тип переменных по алгоритму Хиндли-Миллера, генерирующая код инициализации и деинициализации сенсоров и моторов и т.д.

Все такие вспомогательные части описаны в компоненте _parts_. По сути, их можно считать набором специфичной логики генерации кода, на которую не накладывается никаких требований. Все эти части также доступны из любого места (например, из простых генераторов), т.к. они инстанциируются фабрикой.

### Снова о фабрике

Таким образом, был вкратце описан реализованный в системе фреймворк для создания генераторов. Вся конкретная логика генерации может быть разбита на четыре компонента:

1. Генераторы семантического дерева, "скелета" программы
2. Простые генераторы, параметризованные файлами-шаблонами _.t_
3. Конвертеры
4. Другие вспомогательные компоненты

С первым компонентом имеет дело мастер-генератор, фабрика о нем ничего не знает. В фабрику стоит добавлять методы создания последних трех пунктов.