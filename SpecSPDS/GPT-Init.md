# Init

**User:** dRz  
**Created:** 1/19/2026 16:03:40  
**Updated:** 1/19/2026 18:13:37  
**Exported:** 1/19/2026 21:25:28  
**Link:** [https://chatgpt.com/g/g-p-696bc645681c8191b062ee0233ef0e6c/c/696e2b98-60b0-8332-858a-b93f1dc6ae5f](https://chatgpt.com/g/g-p-696bc645681c8191b062ee0233ef0e6c/c/696e2b98-60b0-8332-858a-b93f1dc6ae5f)  

## Prompt:
Initialize в адаптере как правильно пространство имен и название класса

## Response:
Ниже — практичные рекомендации для **пространства имён**, **названия класса** и **метода Initialize** для адаптера (в контексте nanoCAD / плагин / loader).

* * *

1\. Пространство имён (namespace)
---------------------------------

### Базовое правило

Namespace отражает:

1.  продукт
2.  платформу / хост
3.  слой
4.  конкретный адаптер

**Рекомендуемый шаблон:**

```csharp
<Company>.<Product>.<Host>.<Layer>.<Adapter>
```

### Пример для твоего случая

```csharp
SpecSPDS.NCad.Adapter
SpecSPDS.NCad.Adapters.Classic
SpecSPDS.NCad.Adapters.NCad26
```

Если адаптеры под разные версии nanoCAD:

```csharp
SpecSPDS.NCad.Adapters.v26
SpecSPDS.NCad.Adapters.v25
```

❌ Плохо:

```csharp
Adapters
Loader.Adapter
Utils
```

* * *

2\. Название класса адаптера
----------------------------

### Если есть общий контракт

```csharp
INCadAdapter
```

Тогда конкретная реализация:

```csharp
NCad26Adapter
NCadClassicAdapter
NCadAdapterV26
```

### Рекомендуемый вариант

Версия **в конце**, без лишних слов:

```csharp
public sealed class NCad26Adapter : INCadAdapter
```

Почему:

*   легко сортируется
*   читается в логах
*   удобно искать reflection’ом

* * *

3\. Метод Initialize — как правильно
------------------------------------

### Контракт (интерфейс)

```csharp
public interface INCadAdapter
{
    void Initialize(AdapterContext context);
}
```

**Почему не без параметров**

*   адаптер не должен лазить в static
*   контекст расширяем без ломающих изменений

* * *

4\. AdapterContext (ключевой момент)
------------------------------------

Минимально разумный контекст:

```csharp
public sealed class AdapterContext
{
    public string ProductName { get; init; } = "";
    public Version HostVersion { get; init; } = new(0,0);
    public IServiceProvider? Services { get; init; }
    public string LogDirectory { get; init; } = "";
}
```

Использование:

```csharp
public sealed class NCad26Adapter : INCadAdapter
{
    public void Initialize(AdapterContext context)
    {
        // регистрация команд
        // подписка на события
        // инициализация логера
    }
}
```

* * *

5\. Где НЕ должен жить Initialize
---------------------------------

❌ В статике:

```csharp
static void Initialize() // плохо
```

❌ В EntryPoint:

```csharp
public void InitializeAdapter() // размазывает ответственность
```

✔️ **Initialize — ответственность адаптера**

* * *

6\. Связка loader → adapter (идеальная схема)
---------------------------------------------

```csharp
var adapter = new NCad26Adapter();

adapter.Initialize(new AdapterContext
{
    ProductName = "SpecSPDS",
    HostVersion = hostVersion,
    LogDirectory = logDir,
    Services = serviceProvider
});
```

* * *

7\. Итог (коротко)
------------------

| Элемент | Рекомендация |
| --- | --- |
| Namespace | `SpecSPDS.NCad.Adapters.v26` |
| Класс | `NCad26Adapter` |
| Интерфейс | `INCadAdapter` |
| Метод | `void Initialize(AdapterContext context)` |
| Статика | ❌ избегать |
| Контекст | ✔ обязателен |

Если нужно — могу:

*   предложить **единый контракт для всех CAD**
*   показать **reflection-поиск адаптеров**
*   разобрать **как Initialize связан с жизненным циклом nanoCAD**

## Prompt:
Это iextensionapplication

## Response:
Понял. Если речь **строго про `IExtensionApplication`**, тогда правила чуть жёстче — их диктует host (nanoCAD / AutoCAD-совместимый API).

Ниже — **каноничный и безопасный вариант**.

* * *

1\. Пространство имён для `IExtensionApplication`
-------------------------------------------------

`IExtensionApplication` — это **точка входа**, а не адаптер.  
Её задача: минимальный bootstrap.

### Рекомендуемый namespace

```csharp
SpecSPDS.NCad.Entry
```

или короче:

```csharp
SpecSPDS.NCad
```

❌ Плохо:

```csharp
SpecSPDS.NCad.Adapters
SpecSPDS.NCad.Loader
Utils
```

Причина: класс будет искаться хостом как **entry-point**, а не как бизнес-логика.

* * *

2\. Название класса
-------------------

### Каноничное имя

```csharp
public sealed class EntryPoint : IExtensionApplication
```

Допустимые варианты:

```csharp
SpecSPDSApplication
NCadApplication
```

❌ Не стоит:

```csharp
NCad26Adapter
Initializer
Bootstrap
```

Почему:

*   это **не адаптер**
*   nanoCAD ожидает жизненный цикл приложения

* * *

3\. Реализация `IExtensionApplication`
--------------------------------------

```csharp
using Autodesk.AutoCAD.Runtime;

namespace SpecSPDS.NCad.Entry;

public sealed class EntryPoint : IExtensionApplication
{
    public void Initialize()
    {
        // минимум логики
        AdapterBootstrap.Initialize();
    }

    public void Terminate()
    {
        AdapterBootstrap.Terminate();
    }
}
```

* * *

4\. Где должна быть реальная инициализация
------------------------------------------

### ❌ Плохо

```csharp
public void Initialize()
{
    RegisterCommands();
    InitLogger();
    LoadAdapters();
}
```

### ✔ Правильно

```csharp
public void Initialize()
{
    ApplicationHost.Start();
}
```

* * *

5\. Связка с адаптерами
-----------------------

```csharp
internal static class ApplicationHost
{
    public static void Start()
    {
        var context = new AdapterContext
        {
            ProductName = "SpecSPDS",
            HostVersion = HostInfo.Version,
            LogDirectory = Paths.Logs
        };

        INCadAdapter adapter = AdapterResolver.Resolve(context);
        adapter.Initialize(context);
    }

    public static void Stop()
    {
        // при необходимости
    }
}
```

* * *

6\. Итоговая структура проекта
------------------------------

```text
SpecSPDS.NCad
│
├─ Entry
│  └─ EntryPoint.cs          ← IExtensionApplication
│
├─ Adapters
│  ├─ v26
│  │  └─ NCad26Adapter.cs
│  └─ INCadAdapter.cs
│
├─ Hosting
│  ├─ ApplicationHost.cs
│  └─ AdapterContext.cs
│
└─ Logging
```

* * *

7\. Краткое резюме
------------------

| Элемент | Правильно |
| --- | --- |
| `IExtensionApplication` | **EntryPoint** |
| Namespace | `SpecSPDS.NCad.Entry` |
| Логика внутри | ❌ минимум |
| Инициализация | ✔ через bootstrap |
| Адаптер | ❌ не `IExtensionApplication` |

Если нужно — могу разобрать:

*   **как nanoCAD находит `IExtensionApplication`**
*   **несколько `IExtensionApplication` в сборке**
*   **что безопасно делать в `Terminate()`**

## Prompt:
AdapterResolver.Resolve(context);
        adapter.Initialize(context);
Покажи

## Response:
Ниже — **рабочий, минимальный и расширяемый** вариант `AdapterResolver.Resolve(context)` под `IExtensionApplication` / nanoCAD.  
Без DI, без статики в адаптере, с чёткой ответственностью.

* * *

1\. Контракт адаптера
---------------------

```csharp
namespace SpecSPDS.NCad.Adapters;

public interface INCadAdapter
{
    bool CanRun(AdapterContext context);
    void Initialize(AdapterContext context);
}
```

* * *

2\. AdapterContext (минимум)
----------------------------

```csharp
namespace SpecSPDS.NCad.Hosting;

public sealed class AdapterContext
{
    public string ProductName { get; init; } = "";
    public Version HostVersion { get; init; } = new(0, 0);
    public string HostName { get; init; } = "nanoCAD";
}
```

* * *

3\. Реализация адаптера (пример v26)
------------------------------------

```csharp
using SpecSPDS.NCad.Hosting;

namespace SpecSPDS.NCad.Adapters.v26;

public sealed class NCad26Adapter : INCadAdapter
{
    public bool CanRun(AdapterContext context)
        => context.HostName == "nanoCAD"
           && context.HostVersion.Major == 26;

    public void Initialize(AdapterContext context)
    {
        // регистрация команд
        // подписка на события
        // инициализация логирования
    }
}
```

* * *

4\. AdapterResolver (ключевая часть)
------------------------------------

```csharp
using System.Reflection;
using SpecSPDS.NCad.Adapters;
using SpecSPDS.NCad.Hosting;

namespace SpecSPDS.NCad.Hosting;

internal static class AdapterResolver
{
    public static INCadAdapter Resolve(AdapterContext context)
    {
        var adapters = Assembly.GetExecutingAssembly()
            .GetTypes()
            .Where(t =>
                !t.IsAbstract &&
                typeof(INCadAdapter).IsAssignableFrom(t))
            .Select(t => (INCadAdapter)Activator.CreateInstance(t)!)
            .ToList();

        foreach (var adapter in adapters)
        {
            if (adapter.CanRun(context))
                return adapter;
        }

        throw new NotSupportedException(
            $"No adapter found for {context.HostName} {context.HostVersion}");
    }
}
```

* * *

5\. Использование в `IExtensionApplication`
-------------------------------------------

```csharp
public void Initialize()
{
    var context = new AdapterContext
    {
        ProductName = "SpecSPDS",
        HostName = "nanoCAD",
        HostVersion = HostInfo.Version
    };

    var adapter = AdapterResolver.Resolve(context);
    adapter.Initialize(context);
}
```

* * *

6\. Почему именно так
---------------------

### ✔ Почему `CanRun`

*   не завязываемся на имя класса
*   легко добавить `v27`, `v28`
*   можно учитывать API-флаги, сборку, окружение

### ✔ Почему reflection

*   nanoCAD грузит **одну** сборку
*   адаптеры лежат рядом
*   нет зависимостей

### ✔ Почему исключение

*   лучше упасть явно, чем молча не зарегистрироваться

* * *

7\. Минимальная альтернатива (без reflection)
---------------------------------------------

Если адаптеров мало:

```csharp
public static INCadAdapter Resolve(AdapterContext context)
{
    if (context.HostVersion.Major == 26)
        return new NCad26Adapter();

    throw new NotSupportedException();
}
```

* * *

8\. Что можно улучшить позже
----------------------------

*   кеширование адаптера
*   логирование выбора
*   приоритет адаптеров
*   загрузка из отдельных DLL

Если хочешь — покажу **вариант без reflection**, но с compile-time безопасностью, или **как это связать с твоим loader’ом**.

## Prompt:
Мне из инициализации entrypoint 
 Надо получить пути, к логер. Конфиг
Выходным логам
Путь к settings
 и настроить логер
Все, дальше ждем команду command, получаем settings и выполняем команду

## Response:
Ниже — **строгая, рабочая схема именно для твоего сценария**:  
`IExtensionApplication.Initialize()` делает **только инфраструктуру**: пути, логер, settings.  
Дальше — **ничего не делает**, ждёт команд.

* * *

1\. Что именно делаем в `EntryPoint.Initialize`
===============================================

**Разрешено и правильно:**

*   определить **корневые пути**
*   инициализировать **логер**
*   загрузить / подготовить **settings**
*   сохранить это в **ApplicationContext**
*   выйти

**Запрещено:**

*   выполнять бизнес-логику
*   регистрировать команды в адаптере
*   читать чертеж / БД

* * *

2\. ApplicationContext — единый источник правды
===============================================

```csharp
namespace SpecSPDS.NCad.Hosting;

public sealed class ApplicationContext
{
    public string ConfigDirectory { get; init; } = "";
    public string LogsDirectory { get; init; } = "";
    public string SettingsPath { get; init; } = "";

    public ILogger Logger { get; init; } = NullLogger.Instance;
}
```

Хранится **один раз**, живёт весь хост.

* * *

3\. Определение путей (канонично)
=================================

```csharp
internal static class PathResolver
{
    public static string GetBaseDirectory()
        => AppDomain.CurrentDomain.BaseDirectory;

    public static string GetConfigDirectory()
        => Path.Combine(GetBaseDirectory(), "Config");

    public static string GetLogsDirectory()
        => Path.Combine(GetBaseDirectory(), "Logs");

    public static string GetSettingsPath()
        => Path.Combine(GetConfigDirectory(), "settings.json");
}
```

⚠️ **Важно:**  
`AppDomain.CurrentDomain.BaseDirectory` — единственный стабильный вариант под nanoCAD.

* * *

4\. Инициализация логера (пример с NLog)
========================================

```csharp
internal static class LoggerBootstrap
{
    public static ILogger Initialize(string configDir, string logsDir)
    {
        Directory.CreateDirectory(configDir);
        Directory.CreateDirectory(logsDir);

        var configPath = Path.Combine(configDir, "nlog.config");

        var config = new XmlLoggingConfiguration(configPath);
        LogManager.Configuration = config;

        return LogManager.GetLogger("SpecSPDS");
    }
}
```

> `nlog.config` лежит **рядом с settings**, не в DLL.

* * *

5\. EntryPoint — итоговый вид
=============================

```csharp
using Autodesk.AutoCAD.Runtime;
using SpecSPDS.NCad.Hosting;

namespace SpecSPDS.NCad.Entry;

public sealed class EntryPoint : IExtensionApplication
{
    internal static ApplicationContext Context { get; private set; } = null!;

    public void Initialize()
    {
        var configDir = PathResolver.GetConfigDirectory();
        var logsDir   = PathResolver.GetLogsDirectory();
        var settings  = PathResolver.GetSettingsPath();

        var logger = LoggerBootstrap.Initialize(configDir, logsDir);

        Context = new ApplicationContext
        {
            ConfigDirectory = configDir,
            LogsDirectory   = logsDir,
            SettingsPath    = settings,
            Logger          = logger
        };

        logger.Info("SpecSPDS initialized");
    }

    public void Terminate()
    {
        LogManager.Shutdown();
    }
}
```

* * *

6\. Команда: получаем settings и работаем
=========================================

```csharp
public sealed class Commands
{
    [CommandMethod("SPECSPDS_RUN")]
    public void Run()
    {
        var ctx = EntryPoint.Context;

        ctx.Logger.Info("Command started");

        var settings = SettingsLoader.Load(ctx.SettingsPath);

        // бизнес-логика
    }
}
```

* * *

7\. Почему это правильная архитектура
=====================================

| Вопрос | Ответ |
| --- | --- |
| Где пути? | `PathResolver` |
| Где логер? | `ApplicationContext` |
| Кто инициализирует? | `EntryPoint` |
| Когда читаем settings? | **только в команде** |
| Жизненный цикл | совпадает с nanoCAD |

* * *

8\. Ключевой принцип (важно)
============================

> **EntryPoint = bootstrap**  
> **Command = execution**

Если хочешь — следующим шагом покажу:

*   lazy-загрузку settings с кешем
*   hot-reload settings
*   как передать `ApplicationContext` в адаптер, не через static

## Prompt:
AppDomain.CurrentDomain.BaseDirectory — единственный стабильный вариант под nanoCAD.
Пути в appdata
Подкаталог product из assembly

## Response:
Ок. Тогда фиксируем **корректную для nanoCAD схему**:  
**AppData + подкаталог `Product`, извлечённый из assembly**.  
`BaseDirectory` **не используем**.

Ниже — законченная, практическая реализация.

* * *

1\. Базовый каталог: AppData (правильно)
========================================

Для плагинов nanoCAD **единственно безопасно**:

```csharp
Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData)
```

Это:

*   `%APPDATA%` (Roaming)
*   без прав администратора
*   стабильно между версиями nanoCAD

* * *

2\. Имя Product из assembly (без хардкода)
==========================================

Используем **AssemblyProductAttribute**.

```csharp
internal static class ProductResolver
{
    public static string GetProductName()
    {
        var asm = Assembly.GetExecutingAssembly();

        var attr = asm.GetCustomAttribute<AssemblyProductAttribute>();
        return string.IsNullOrWhiteSpace(attr?.Product)
            ? asm.GetName().Name!
            : attr.Product;
    }
}
```

⚠️ Это важно:  
`Product` должен быть задан **один раз** (Directory.Build.props).

* * *

3\. Структура каталогов в AppData
=================================

```text
%APPDATA%
└─ SpecSPDS
   ├─ Config
   │  ├─ nlog.config
   │  └─ settings.json
   └─ Logs
      └─ specspds.log
```

* * *

4\. PathResolver (итоговый)
===========================

```csharp
internal static class PathResolver
{
    public static string GetProductRoot()
    {
        var appData = Environment.GetFolderPath(
            Environment.SpecialFolder.ApplicationData);

        var product = ProductResolver.GetProductName();

        return Path.Combine(appData, product);
    }

    public static string GetConfigDirectory()
        => Path.Combine(GetProductRoot(), "Config");

    public static string GetLogsDirectory()
        => Path.Combine(GetProductRoot(), "Logs");

    public static string GetSettingsPath()
        => Path.Combine(GetConfigDirectory(), "settings.json");

    public static string GetNLogConfigPath()
        => Path.Combine(GetConfigDirectory(), "nlog.config");
}
```

* * *

5\. Инициализация логера (AppData)
==================================

```csharp
internal static class LoggerBootstrap
{
    public static ILogger Initialize()
    {
        var configDir = PathResolver.GetConfigDirectory();
        var logsDir   = PathResolver.GetLogsDirectory();

        Directory.CreateDirectory(configDir);
        Directory.CreateDirectory(logsDir);

        var configPath = PathResolver.GetNLogConfigPath();

        var config = new XmlLoggingConfiguration(configPath);
        LogManager.Configuration = config;

        return LogManager.GetLogger(
            ProductResolver.GetProductName());
    }
}
```

* * *

6\. EntryPoint — окончательный вариант
======================================

```csharp
public sealed class EntryPoint : IExtensionApplication
{
    internal static ApplicationContext Context { get; private set; } = null!;

    public void Initialize()
    {
        var logger = LoggerBootstrap.Initialize();

        Context = new ApplicationContext
        {
            ConfigDirectory = PathResolver.GetConfigDirectory(),
            LogsDirectory   = PathResolver.GetLogsDirectory(),
            SettingsPath    = PathResolver.GetSettingsPath(),
            Logger          = logger
        };

        logger.Info("Initialized");
    }

    public void Terminate()
    {
        LogManager.Shutdown();
    }
}
```

* * *

7\. Почему это **правильно именно для nanoCAD**
===============================================

*   ✔ не зависит от каталога установки
*   ✔ работает под обычным пользователем
*   ✔ несколько версий nanoCAD не конфликтуют
*   ✔ `Product` централизован в assembly
*   ✔ легко чистится / переносится

* * *

Критически важно
----------------

Убедись, что в `Directory.Build.props` **один** `Product`:

```xml
<PropertyGroup>
  <Product>SpecSPDS</Product>
</PropertyGroup>
```

* * *

Если хочешь — следующим шагом:

*   сделаем **автосоздание nlog.config**
*   добавим **fallback, если config отсутствует**
*   разведём **Roaming / LocalAppData** для логов

## Prompt:
Static безопасно?

## Response:
Коротко: **да, `static` здесь безопасен**, **если** использовать его **ограниченно и правильно**.  
Ниже — чёткие правила без общих слов.

* * *

1\. Почему `static` в nanoCAD вообще допустим
---------------------------------------------

Факты про nanoCAD:

*   плагин загружается **один раз**
*   `AppDomain` **не пересоздаётся**
*   сборка **не выгружается**
*   `IExtensionApplication.Initialize()` вызывается **1 раз за сессию**

Следствие:  
`static` живёт **ровно столько же**, сколько живёт nanoCAD.

➡️ Утечки памяти через `static` тут **не накапливаются между сессиями**.

* * *

2\. Что МОЖНО делать `static` (белый список)
--------------------------------------------

### ✔ Контекст приложения (твой случай)

```csharp
internal static class AppHost
{
    public static ApplicationContext Context { get; private set; } = null!;

    public static void Initialize(ApplicationContext context)
        => Context = context;
}
```

Это **правильно**, потому что:

*   контекст один
*   он read-mostly
*   жизненный цикл совпадает с хостом

* * *

### ✔ PathResolver / ProductResolver

```csharp
internal static class PathResolver
```

*   чистые функции
*   нет состояния
*   потокобезопасно

* * *

### ✔ Logger (через фасад)

```csharp
internal static class Log
{
    public static ILogger Logger => AppHost.Context.Logger;
}
```

* * *

3\. Что НЕЛЬЗЯ делать `static` (чёрный список)
----------------------------------------------

### ❌ Бизнес-логику

```csharp
static void RunCommand() // плохо
```

* * *

### ❌ Settings с возможностью изменения

```csharp
static Settings Current; // плохо
```

Причина:

*   нет контроля жизненного цикла
*   гонки потоков
*   сложно тестировать

* * *

### ❌ ObjectId / Database / Document

```csharp
static Document Doc; // запрещено
static Database Db;  // запрещено
```

nanoCAD может:

*   закрыть документ
*   сменить активный чертёж

* * *

### ❌ Подписки на события без отписки

```csharp
static App()
{
    Application.DocumentManager.DocumentActivated += ...
}
```

Это **реальная утечка**.

* * *

4\. Правильный паттерн для тебя
-------------------------------

### EntryPoint

```csharp
public void Initialize()
{
    var ctx = ApplicationContextFactory.Create();
    AppHost.Initialize(ctx);
}
```

* * *

### Command

```csharp
[CommandMethod("SPECSPDS_RUN")]
public void Run()
{
    var ctx = AppHost.Context;

    var settings = SettingsLoader.Load(ctx.SettingsPath);

    // выполнение
}
```

* * *

5\. Потокобезопасность (важно, но кратко)
-----------------------------------------

*   команды выполняются в **UI-потоке**
*   `static` **не требует lock**, если:
    *   инициализируется один раз
    *   дальше только читается

Если появятся async / Task — тогда пересмотр.

* * *

6\. Итоговая таблица
--------------------

| Элемент | Static |
| --- | --- |
| ApplicationContext | ✔ |
| PathResolver | ✔ |
| Logger | ✔ |
| Settings (mutable) | ❌ |
| Document / Database | ❌ |
| Adapter | ❌ |

* * *

Ключевое правило (запомни)
--------------------------

> **Static можно, если объект живёт столько же, сколько nanoCAD  
> и не привязан к документу или команде.**

Если хочешь — дальше могу:

*   разобрать **как безопасно кешировать settings**
*   показать **lazy-init static без гонок**
*   объяснить **почему static Adapter — плохая идея**

## Prompt:
Есть смысл вынести в core?

## Response:
Короткий ответ: **да, есть смысл**, но **не всё**.  
Ниже — чёткое разделение, что **обязательно выносить в Core**, а что **оставлять в NCad**.

* * *

1\. Зачем вообще Core в твоей архитектуре
-----------------------------------------

Core нужен **не ради “красоты”**, а для:

*   повторного использования (NCad / другой CAD / тесты)
*   изоляции от API nanoCAD
*   стабильности (Core меняется редко)

Если Core **не зависит от `Autodesk.*` / `HostMgd`** — это правильный Core.

* * *

2\. Что ИМЕЕТ смысл вынести в Core (белый список)
-------------------------------------------------

### ✔ ApplicationContext (контракт)

```csharp
namespace SpecSPDS.Core.Hosting;

public sealed class ApplicationContext
{
    public string ProductName { get; init; } = "";
    public string ConfigDirectory { get; init; } = "";
    public string LogsDirectory { get; init; } = "";
    public string SettingsPath { get; init; } = "";

    public ILogger Logger { get; init; } = NullLogger.Instance;
}
```

Почему:

*   не знает о nanoCAD
*   используется в командах, сервисах, логере

* * *

### ✔ Path / Product resolver (абстракция)

```csharp
public interface IPathProvider
{
    string ConfigDirectory { get; }
    string LogsDirectory { get; }
    string SettingsPath { get; }
}
```

Реализация:

*   `NCadPathProvider` → в NCad
*   `TestPathProvider` → в тестах

* * *

### ✔ Settings (модель + загрузчик)

```csharp
SpecSPDS.Core.Settings
SpecSPDS.Core.Settings.SettingsLoader
```

*   JSON
*   валидация
*   дефолты

* * *

### ✔ Logging facade (НЕ NLog напрямую)

```csharp
SpecSPDS.Core.Logging.ILog
```

NCad решает:

*   NLog
*   Trace
*   FileStream

* * *

3\. Что НЕ выносить в Core (чёрный список)
------------------------------------------

### ❌ IExtensionApplication

*   это **host-specific**
*   живёт только в NCad

* * *

### ❌ AdapterResolver (reflection по сборке)

*   зависит от способа загрузки
*   специфично для хоста

* * *

### ❌ CommandMethod

*   прямой API nanoCAD

* * *

### ❌ PathResolver с AppData

*   выбор `%APPDATA%` — политика хоста

* * *

4\. Рекомендуемая структура
---------------------------

```text
SpecSPDS.Core
│
├─ Hosting
│  ├─ ApplicationContext.cs
│  └─ IPathProvider.cs
│
├─ Logging
│  └─ ILog.cs
│
├─ Settings
│  ├─ Settings.cs
│  └─ SettingsLoader.cs
│
└─ Abstractions
```

```text
SpecSPDS.NCad
│
├─ Entry
│  └─ EntryPoint.cs
│
├─ Hosting
│  ├─ NCadPathProvider.cs
│  └─ AppHost.cs
│
├─ Adapters
├─ Commands
└─ Logging (NLog bootstrap)
```

* * *

5\. Правило принятия решения (простое)
--------------------------------------

Задай вопрос:

> **Этот код можно использовать без nanoCAD?**

*   **да** → Core
*   **нет** → NCad

* * *

6\. Практический минимум (если не хочется дробить)
--------------------------------------------------

Если делать **минимальный Core**, вынеси только:

*   `ApplicationContext`
*   `Settings`
*   `SettingsLoader`

Остальное оставь в NCad — ты ничего не потеряешь.

* * *

7\. Итог
--------

| Компонент | Core |
| --- | --- |
| Context | ✔ |
| Settings | ✔ |
| Logging facade | ✔ |
| EntryPoint | ❌ |
| AdapterResolver | ❌ |
| Paths (AppData) | ❌ |

Если хочешь — могу:

*   предложить **минимальный Core без DI**
*   показать **как тестировать Core без nanoCAD**
*   разобрать **границу Core / Adapter на примере команды**

## Prompt:
1

## Response:
Принято. **Вариант 1 — минимальный Core без DI.**  
Только то, что реально нужно сейчас. Без усложнений.

* * *

1\. Что входит в минимальный Core
---------------------------------

**Ровно три вещи:**

1.  `ApplicationContext`
2.  `Settings` + `SettingsLoader`
3.  Лёгкий лог-фасад (интерфейс)

❌ Без DI  
❌ Без nanoCAD API  
❌ Без путей AppData

* * *

2\. `SpecSPDS.Core` — структура
-------------------------------

```text
SpecSPDS.Core
│
├─ Hosting
│  └─ ApplicationContext.cs
│
├─ Settings
│  ├─ Settings.cs
│  └─ SettingsLoader.cs
│
└─ Logging
   └─ ILog.cs
```

* * *

3\. ApplicationContext (Core)
-----------------------------

```csharp
namespace SpecSPDS.Core.Hosting;

public sealed class ApplicationContext
{
    public string ProductName { get; init; } = "";

    public string ConfigDirectory { get; init; } = "";
    public string LogsDirectory   { get; init; } = "";
    public string SettingsPath    { get; init; } = "";

    public ILog Log { get; init; } = NullLog.Instance;
}
```

* * *

4\. Лог-фасад (Core)
--------------------

```csharp
namespace SpecSPDS.Core.Logging;

public interface ILog
{
    void Info(string message);
    void Warn(string message);
    void Error(Exception ex, string message);
}
```

```csharp
internal sealed class NullLog : ILog
{
    public static readonly ILog Instance = new NullLog();

    public void Info(string _) { }
    public void Warn(string _) { }
    public void Error(Exception _, string __) { }
}
```

Core **ничего не знает** про NLog.

* * *

5\. Settings (Core)
-------------------

```csharp
namespace SpecSPDS.Core.Settings;

public sealed class Settings
{
    public bool EnableFeatureX { get; set; }
    public int  SomeLimit { get; set; } = 10;
}
```

```csharp
public static class SettingsLoader
{
    public static Settings Load(string path)
    {
        if (!File.Exists(path))
            return new Settings();

        var json = File.ReadAllText(path);
        return JsonSerializer.Deserialize<Settings>(json)
               ?? new Settings();
    }
}
```

* * *

6\. NCad-часть — связывание (важно)
-----------------------------------

### AppHost (static допустим)

```csharp
internal static class AppHost
{
    public static ApplicationContext Context { get; private set; } = null!;

    public static void Initialize(ApplicationContext context)
        => Context = context;
}
```

* * *

### EntryPoint (nanoCAD)

```csharp
public sealed class EntryPoint : IExtensionApplication
{
    public void Initialize()
    {
        var product = ProductResolver.GetProductName();

        var ctx = new ApplicationContext
        {
            ProductName     = product,
            ConfigDirectory = PathResolver.GetConfigDirectory(),
            LogsDirectory   = PathResolver.GetLogsDirectory(),
            SettingsPath    = PathResolver.GetSettingsPath(),
            Log             = NLogAdapter.Create(product)
        };

        AppHost.Initialize(ctx);

        ctx.Log.Info("Initialized");
    }

    public void Terminate()
    {
        LogManager.Shutdown();
    }
}
```

* * *

7\. Команда — использование Core
--------------------------------

```csharp
[CommandMethod("SPECSPDS_RUN")]
public void Run()
{
    var ctx = AppHost.Context;

    var settings = SettingsLoader.Load(ctx.SettingsPath);

    ctx.Log.Info("Command executed");
}
```

* * *

8\. Почему это **идеальный минимум**
------------------------------------

*   Core **можно тестировать**
*   NCad — тонкий слой
*   `static` только как **хранилище контекста**
*   без DI, без reflection, без магии

* * *

Ключевое правило
----------------

> **Core = данные + правила  
> NCad = среда + жизненный цикл**

Если дальше пойдём:

*   🔹 добавим кеш settings (lazy)
*   🔹 сделаем hot-reload
*   🔹 аккуратно введём DI **без ломки текущей схемы**



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)