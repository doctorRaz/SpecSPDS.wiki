# лог загрузчика

**User:** dRz  
**Created:** 1/17/2026 10:48:12  
**Updated:** 1/19/2026 9:59:51  
**Exported:** 1/19/2026 10:31:22  
**Link:** [https://chatgpt.com/g/g-p-696bc645681c8191b062ee0233ef0e6c-specspds/c/696b3e66-61e0-832a-89e1-c4cabb5537b4](https://chatgpt.com/g/g-p-696bc645681c8191b062ee0233ef0e6c-specspds/c/696b3e66-61e0-832a-89e1-c4cabb5537b4)  

## Prompt:
NanoCad
Если при загрузке аддона в методе инициализации произойдет исключение.
Сборка будет загружена, команды зарегистрируются?
Как это все устроено?

## Response:
Коротко: **да, сборка будет загружена**, но **что именно произойдёт с инициализацией и командами — зависит от того, где и как возникло исключение**.

Ниже — разбор по этапам загрузки аддона nanoCAD (.NET).

* * *

1\. Общая схема загрузки аддона
-------------------------------

Упрощённо процесс такой:

1.  nanoCAD загружает **DLL** в AppDomain
2.  CLR:
    *   загружает типы
    *   выполняет **static constructors**
3.  nanoCAD ищет классы:
    *   помеченные `CommandClass`
    *   реализующие `IExtensionApplication`
4.  Вызывает:
    *   `Initialize()` (если есть `IExtensionApplication`)
5.  Регистрирует команды (`[CommandMethod]`)
6.  Пользователь может вызывать команды

* * *

2\. Исключение в `Initialize()`
-------------------------------

### Сценарий

```csharp
public class Plugin : IExtensionApplication
{
    public void Initialize()
    {
        throw new Exception("boom");
    }

    public void Terminate() { }
}
```

### Поведение

*   ✔ DLL **уже загружена**
*   ✔ `Initialize()` **вызван**
*   ❌ Исключение **прерывает инициализацию**
*   ⚠ nanoCAD:
    *   ловит исключение
    *   выводит сообщение / лог
*   ❓ **Команды**:
    *   **могут быть зарегистрированы**
    *   но состояние плагина — неконсистентное

📌 **nanoCAD не выгружает сборку обратно**  
CLR не умеет выгружать отдельные DLL (без отдельного AppDomain).

* * *

3\. Исключение в static-конструкторе
------------------------------------

```csharp
public class Commands
{
    static Commands()
    {
        throw new Exception("static fail");
    }

    [CommandMethod("TEST")]
    public void Test() { }
}
```

### Поведение

*   ❌ Тип **не будет загружен**
*   ❌ Команды этого класса **не зарегистрируются**
*   ❌ Любая попытка обратиться к типу → `TypeInitializationException`
*   ✔ Сборка загружена, но **тип “отравлен” навсегда**

📌 Это **самый опасный сценарий**.

* * *

4\. Исключение при регистрации команд
-------------------------------------

Команды регистрируются **рефлексией**. Если:

*   тип загрузился успешно
*   атрибуты корректны
*   нет исключений в static ctor

➡ команды будут зарегистрированы **даже если `Initialize()` упал**

* * *

5\. Исключение внутри команды
-----------------------------

```csharp
[CommandMethod("DOIT")]
public void DoIt()
{
    throw new Exception();
}
```

*   ✔ команда зарегистрирована
*   ❌ при выполнении:
    *   исключение
    *   сообщение пользователю
    *   команда аварийно завершается
*   ✔ аддон продолжает жить

* * *

6\. Итоговая таблица
--------------------

| Где произошло исключение | DLL загружена | Initialize | Команды |
| --- | --- | --- | --- |
| `Initialize()` | ✔ | ❌ | ⚠ чаще ✔ |
| `static ctor` | ✔ | ❌ | ❌ |
| Конструктор команды | ✔ | ✔ | ❌ (для этого типа) |
| Тело команды | ✔ | ✔ | ✔ |

* * *

7\. Рекомендованная практика (важно)
------------------------------------

### ❌ Плохо

*   Логика в `static`
*   IO / файлы / конфиги в `static`
*   Исключения, “пробрасываемые наружу” из `Initialize`

### ✔ Правильно

```csharp
public void Initialize()
{
    try
    {
        Bootstrap.Run();
        PluginState.IsReady = true;
    }
    catch (Exception ex)
    {
        PluginState.IsReady = false;
        Logger.Fatal(ex);
        Application.ShowNotification(
            "Плагин не инициализирован. Команды отключены.");
    }
}
```

```csharp
[CommandMethod("MYCMD")]
public void MyCmd()
{
    if (!PluginState.IsReady)
    {
        Application.ShowNotification(
            "Плагин не инициализирован");
        return;
    }

    // рабочая логика
}
```

* * *

8\. Ключевой вывод
------------------

*   nanoCAD **не откатывает загрузку**
*   CLR **не выгружает сборки**
*   Исключения в `Initialize()` **не гарантируют**, что команды не появятся
*   Единственный надёжный контроль — **собственное состояние и флаги**

Если хочешь — могу:

*   разобрать **реальный стек nanoCAD**
*   показать **паттерн “Fail-Fast без регистрации команд”**
*   предложить архитектуру bootstrap под 23/24/26 версии

## Prompt:
предложить архитектуру bootstrap под 23/24/26 версии

## Response:
Ниже — **практическая архитектура bootstrap для nanoCAD 23 / 24 / 26**, ориентированная на:

*   один код Core
*   минимальные различия по версиям
*   контролируемую инициализацию
*   _жёсткое отключение команд при ошибке bootstrap_

Без магии, без `static`\-ловушек.

* * *

1\. Цели bootstrap
==================

Bootstrap должен:

1.  Определить версию хоста (23 / 24 / 26)
2.  Подготовить окружение:
    *   каталоги
    *   конфигурацию
    *   логирование
3.  Инициализировать Core
4.  Вернуть **детерминированный результат**
5.  Не допустить выполнения команд при ошибке

* * *

2\. Структура решений
=====================

```
SpecSPDS.sln
│
├─ SpecSPDS.Core
│   ├─ Abstractions
│   │   ├─ IHostContext.cs
│   │   ├─ IBootstrap.cs
│   │   └─ IBootstrapResult.cs
│   │
│   ├─ Bootstrap
│   │   ├─ Bootstrapper.cs
│   │   ├─ BootstrapResult.cs
│   │   └─ BootstrapStage.cs
│   │
│   ├─ Services
│   └─ State
│       └─ PluginState.cs
│
├─ SpecSPDS.NCAD23
├─ SpecSPDS.NCAD24
└─ SpecSPDS.NCAD26
```

* * *

3\. Общий PluginState (единая точка истины)
===========================================

```csharp
public static class PluginState
{
    public static bool IsInitialized { get; private set; }
    public static string? Error { get; private set; }

    internal static void Success()
    {
        IsInitialized = true;
        Error = null;
    }

    internal static void Fail(Exception ex)
    {
        IsInitialized = false;
        Error = ex.Message;
    }
}
```

📌 Допустимый `static`: **только состояние**, без логики.

* * *

4\. Контракт bootstrap
======================

```csharp
public interface IBootstrap
{
    BootstrapResult Run();
}
```

```csharp
public sealed class BootstrapResult
{
    public bool Success { get; }
    public Exception? Error { get; }

    private BootstrapResult(bool success, Exception? error)
    {
        Success = success;
        Error = error;
    }

    public static BootstrapResult Ok() => new(true, null);
    public static BootstrapResult Fail(Exception ex) => new(false, ex);
}
```

* * *

5\. Bootstrapper (Core)
=======================

```csharp
public sealed class Bootstrapper : IBootstrap
{
    private readonly IHostContext _host;

    public Bootstrapper(IHostContext host)
    {
        _host = host;
    }

    public BootstrapResult Run()
    {
        try
        {
            InitDirectories();
            InitLogging();
            InitConfiguration();
            InitServices();

            PluginState.Success();
            return BootstrapResult.Ok();
        }
        catch (Exception ex)
        {
            PluginState.Fail(ex);
            return BootstrapResult.Fail(ex);
        }
    }

    private void InitDirectories() { }
    private void InitLogging() { }
    private void InitConfiguration() { }
    private void InitServices() { }
}
```

* * *

6\. HostContext — различия версий
=================================

### Контракт

```csharp
public interface IHostContext
{
    string HostName { get; }
    int MajorVersion { get; }

    string GetAppDataPath();
    void ShowError(string message);
}
```

* * *

### Реализация для nanoCAD 23/24

```csharp
public sealed class NanoCad23Context : IHostContext
{
    public string HostName => "nanoCAD";
    public int MajorVersion => 23;

    public string GetAppDataPath()
        => HostApplicationServices.Current.UserDataPath;

    public void ShowError(string message)
        => Application.ShowNotification(message);
}
```

* * *

### Реализация для nanoCAD 26

```csharp
public sealed class NanoCad26Context : IHostContext
{
    public string HostName => "nanoCAD";
    public int MajorVersion => 26;

    public string GetAppDataPath()
        => Application.GetSystemVariable("ROAMABLEROOTPREFIX") as string
           ?? throw new InvalidOperationException("Path not resolved");

    public void ShowError(string message)
        => Application.ShowAlertDialog(message);
}
```

📌 Отличия изолированы **строго здесь**.

* * *

7\. EntryPoint (адаптер версии)
===============================

```csharp
public sealed class EntryPoint : IExtensionApplication
{
    public void Initialize()
    {
        var host = CreateHostContext();

        var bootstrap = new Bootstrapper(host);
        var result = bootstrap.Run();

        if (!result.Success)
        {
            host.ShowError(
                "Плагин не инициализирован.\n" +
                result.Error?.Message);
        }
    }

    public void Terminate() { }

    private static IHostContext CreateHostContext()
    {
#if NCAD26
        return new NanoCad26Context();
#elif NCAD24
        return new NanoCad24Context();
#else
        return new NanoCad23Context();
#endif
    }
}
```

* * *

8\. Команды (жёсткий gate)
==========================

```csharp
public abstract class CommandBase
{
    protected static bool EnsureReady()
    {
        if (PluginState.IsInitialized)
            return true;

        Application.ShowNotification(
            "Плагин не инициализирован");
        return false;
    }
}
```

```csharp
public sealed class SpecCommands : CommandBase
{
    [CommandMethod("SPEC")]
    public void Run()
    {
        if (!EnsureReady())
            return;

        // рабочая логика
    }
}
```

* * *

9\. Что это даёт
================

*   ❌ нет логики в `static`
*   ✔ команды **физически зарегистрированы**, но **логически заблокированы**
*   ✔ единый Core
*   ✔ версио-зависимый код локализован
*   ✔ bootstrap можно тестировать вне nanoCAD

* * *

10\. Расширения (если нужно дальше)
===================================

Можно добавить:

*   `BootstrapStage` с enum + логированием
*   lazy-сервисы
*   DI-контейнер (но осторожно)
*   “Safe commands” через `CommandFilter`

* * *

Короткий вывод
--------------

Это **минимально надёжная** архитектура под nanoCAD 23/24/26,  
которая учитывает ограничения CLR и реальное поведение хоста.

Если хочешь дальше:

*   вариант **без static вообще**
*   автогенерацию адаптеров
*   сравнение с AutoCAD-паттернами

## Prompt:
Если к лоадеру подключить сборки specspds.nanocad23...26
В лоадере определять версию хоста и вызывать подходящую сборку, не загружать а вызывать это будет лучше?

## Response:
Короткий ответ: **да, это архитектурно лучше**, _если_ сделать это правильно.  
Длинный — ниже, с нюансами nanoCAD / CLR.

* * *

1\. Что именно ты предлагаешь
-----------------------------

Схема:

```
nanoCAD
  └─ SpecSPDS.Loader.dll   (единственная, которую грузит nanoCAD)
        ├─ определяет версию хоста
        ├─ выбирает specspds.nanocad23/24/26
        └─ передаёт управление
```

При этом:

*   версии **не подключены ссылками**
*   loader решает, **какую сборку вообще грузить**

Это принципиально отличается от:

> «подключить все сборки и внутри выбирать нужную»

* * *

2\. Почему это лучше
--------------------

### 2.1 CLR: загруженная сборка — навсегда

Если ты **ссылаешься** на:

```xml
SpecSPDS.NanoCad23
SpecSPDS.NanoCad24
SpecSPDS.NanoCad26
```

то:

*   CLR может загрузить **все три**
*   даже если код никогда не выполнится
*   static-конструкторы могут отработать
*   зависимости потянутся

📌 **Выбрать “не использовать” ≠ “не загрузить”**

* * *

### 2.2 Loader = единственная точка входа

Правильный loader:

*   маленький
*   без Core-логики
*   без сторонних зависимостей
*   без static

Он:

1.  читает версию nanoCAD
2.  грузит **ровно одну** сборку
3.  вызывает **явный контракт**

* * *

3\. Критически важное различие
------------------------------

### ❌ Плохо

```csharp
// loader с reference на все версии
new Spec23.Entry().Init();
```

→ CLR уже всё загрузил.

* * *

### ✔ Правильно

```csharp
Assembly.LoadFrom(pathToSpec23);
```

→ загружается **только выбранная DLL**

* * *

4\. Рекомендуемая архитектура
-----------------------------

```
SpecSPDS.Loader
│
├─ VersionDetector
├─ AssemblyResolver
└─ IPluginEntry (контракт)
```

```
SpecSPDS.NanoCad23
SpecSPDS.NanoCad24
SpecSPDS.NanoCad26
    └─ implements IPluginEntry
```

* * *

5\. Контракт между loader и плагином
------------------------------------

### Общий интерфейс (в отдельной DLL!)

```csharp
public interface IPluginEntry
{
    void Initialize();
    void Terminate();
}
```

📌 DLL с контрактами:

*   **без ссылок на nanoCAD**
*   используется loader’ом и плагинами

* * *

6\. Loader: определение версии
------------------------------

```csharp
int version = HostVersionDetector.GetMajor();
```

(через `Application.Version`, `ProductVersion`, registry — не принципиально)

* * *

7\. Loader: загрузка сборки
---------------------------

```csharp
string dllPath = ResolvePluginPath(version);

var asm = Assembly.LoadFrom(dllPath);

var entryType = asm.GetTypes()
    .First(t => typeof(IPluginEntry).IsAssignableFrom(t));

var entry = (IPluginEntry)Activator.CreateInstance(entryType)!;

entry.Initialize();
```

📌:

*   **никаких static**
*   `GetTypes()` допустим, если сборка маленькая
*   лучше кэшировать `entry`

* * *

8\. Что происходит с командами
------------------------------

*   Команды **регистрируются только** в выбранной сборке
*   В остальных версиях:
    *   DLL даже не загружена
    *   атрибуты не просканированы
    *   команд не существует

Это **главный выигрыш** по сравнению с multi-adapter подходом.

* * *

9\. Ошибки и отказоустойчивость
-------------------------------

Если:

*   версия не поддерживается
*   DLL не найдена
*   `Initialize()` упал

→ loader:

*   ловит исключение
*   показывает сообщение
*   **не оставляет “полуживой” плагин**

* * *

10\. Сравнение двух подходов
----------------------------

| Критерий | Multi-adapter | Loader |
| --- | --- | --- |
| Загруженные DLL | Все | Одна |
| Static-риски | Высокие | Минимальные |
| Изоляция версий | Средняя | Жёсткая |
| Контроль ошибок | Слабый | Полный |
| Поддержка | Сложнее | Чище |

* * *

11\. Когда loader **не нужен**
------------------------------

Loader — избыточен, если:

*   различия между 23/24/26 минимальны
*   нет проблем со static
*   важна простота деплоя

Но у тебя:

*   разные API
*   разные notifier’ы
*   разные пути
*   разные версии SDK

➡ **loader оправдан**

* * *

12\. Ключевой вывод
-------------------

> **Да. Loader, который _выбирает и загружает_ нужную сборку, архитектурно лучше, чем условная инициализация заранее подключённых сборок.**

Это:

*   ближе к ARX/AutoCAD loader’ам
*   безопаснее для CLR
*   предсказуемо для nanoCAD

Если хочешь — дальше могу:

*   предложить **минимальный loader (≤200 строк)**
*   разобрать **как правильно детектить версию nanoCAD**
*   показать, как совместить loader + твой текущий bootstrap

## Prompt:
разобрать как правильно детектить версию nanoCAD

## Response:
Ниже — **практический разбор детекта версии nanoCAD**, с приоритетами и подводными камнями.  
Ориентир: **loader**, который должен работать стабильно на 23 / 24 / 26.

* * *

1\. Ключевой принцип
====================

**Версию нужно детектить:**

*   как можно раньше
*   без побочных эффектов
*   без загрузки “лишних” сборок
*   без обращения к нестабильному API

👉 Loader **не должен** зависеть от Core или адаптеров.

* * *

2\. Основные источники информации о версии
==========================================

2.1 `Application.Version` (предпочтительно)
-------------------------------------------

В большинстве версий nanoCAD:

```csharp
string version = Application.Version;
```

Типично:

```
"23.0.0.0"
"24.1.2"
"26.0"
```

### Парсинг

```csharp
public static int GetMajorFromApplication()
{
    var v = Application.Version;
    if (string.IsNullOrEmpty(v))
        throw new InvalidOperationException("Application.Version is empty");

    return int.Parse(v.Split('.')[0]);
}
```

### Плюсы

*   ✔ официальный API
*   ✔ не требует рефлексии
*   ✔ работает рано

### Минусы

*   ❌ формат строки не задокументирован жёстко  
    (но на практике стабилен)

* * *

2.2 `Application.ProductVersion`
--------------------------------

Иногда доступно:

```csharp
string pv = Application.ProductVersion;
```

Пример:

```
"nanoCAD 24.0"
```

Парсинг сложнее → **вторичный вариант**.

* * *

2.3 `HostApplicationServices.Current`
-------------------------------------

```csharp
var has = HostApplicationServices.Current;
```

Сам по себе **версию не даёт**,  
но используется как fallback для косвенных признаков (см. ниже).

* * *

2.4 Registry (надёжно, но тяжелее)
----------------------------------

nanoCAD **всегда пишет версию в реестр**.

Типично:

```
HKLM\Software\Nanosoft\nanoCAD x64\24.0
HKCU\Software\Nanosoft\nanoCAD x64\26.0
```

### Пример

```csharp
public static int? GetMajorFromRegistry()
{
    using var key = Registry.LocalMachine.OpenSubKey(
        @"Software\Nanosoft\nanoCAD x64");

    if (key == null)
        return null;

    var versions = key.GetSubKeyNames();
    return versions
        .Select(v => int.TryParse(v.Split('.')[0], out var m) ? m : (int?)null)
        .Max();
}
```

### Плюсы

*   ✔ максимально надёжно
*   ✔ не зависит от API

### Минусы

*   ❌ права
*   ❌ медленнее
*   ❌ разные ветки HKLM / HKCU

* * *

2.5 Косвенный детект по API (НЕ рекомендуется)
----------------------------------------------

Примеры:

*   наличие `Application.ShowAlertDialog`
*   наличие `ROAMABLEROOTPREFIX`
*   различия в `Notifier`

```csharp
typeof(Application).GetMethod("ShowAlertDialog") != null
```

⚠ **Плохо**:

*   ломается при минорных апдейтах
*   неочевидно
*   трудно поддерживать

Использовать **только как последний fallback**.

* * *

3\. Рекомендуемая стратегия (боевой вариант)
============================================

### Приоритеты

1.  `Application.Version`
2.  Registry
3.  Fallback → Unsupported

* * *

4\. Эталонный `HostVersionDetector`
-----------------------------------

```csharp
public static class HostVersionDetector
{
    public static int DetectMajor()
    {
        // 1. Application.Version
        try
        {
            var v = Application.Version;
            if (!string.IsNullOrEmpty(v))
                return int.Parse(v.Split('.')[0]);
        }
        catch
        {
            // ignored
        }

        // 2. Registry
        var reg = GetFromRegistry();
        if (reg.HasValue)
            return reg.Value;

        throw new NotSupportedException(
            "Не удалось определить версию nanoCAD");
    }

    private static int? GetFromRegistry()
    {
        using var key = Registry.LocalMachine.OpenSubKey(
            @"Software\Nanosoft\nanoCAD x64");

        if (key == null)
            return null;

        return key.GetSubKeyNames()
            .Select(n => int.TryParse(n.Split('.')[0], out var v) ? v : (int?)null)
            .Max();
    }
}
```

* * *

5\. Как использовать в loader
=============================

```csharp
public void Initialize()
{
    int major;

    try
    {
        major = HostVersionDetector.DetectMajor();
    }
    catch (Exception ex)
    {
        Application.ShowAlertDialog(
            "SpecSPDS: не удалось определить версию nanoCAD\n" + ex.Message);
        return;
    }

    LoadAndRunPlugin(major);
}
```

* * *

6\. Маппинг версий → DLL
========================

```csharp
private static string ResolvePluginPath(int major)
{
    return major switch
    {
        23 => "SpecSPDS.NanoCad23.dll",
        24 => "SpecSPDS.NanoCad24.dll",
        26 => "SpecSPDS.NanoCad26.dll",
        _  => throw new NotSupportedException(
                  $"nanoCAD {major} не поддерживается")
    };
}
```

📌 **Явный отказ** лучше, чем “попробовать”.

* * *

7\. Типовые ошибки
==================

### ❌ Детект внутри Core

→ Core начинает зависеть от nanoCAD

### ❌ Детект через `#if`

→ сборка жёстко привязана к версии

### ❌ Детект по наличию метода

→ хрупко и неочевидно

* * *

8\. Проверка корректности (must-have)
=====================================

После детекта логируй:

```
[Loader] nanoCAD detected: 26
[Loader] loading SpecSPDS.NanoCad26.dll
```

Это **экономит часы отладки**.

* * *

Ключевой вывод
--------------

**Правильный детект версии nanoCAD:**

*   основан на `Application.Version`
*   имеет fallback через registry
*   выполняется _до_ загрузки адаптеров
*   живёт **только в loader**

Если хочешь дальше:

*   разобрать **конкретные форматы Version у 23/24/26**
*   показать **unit-тестируемый детектор**
*   разобрать кейс с **несколькими установленными nanoCAD**

## Prompt:
Application.Version не строка

## Response:
Да, верно.  
В nanoCAD **`Application.Version` — не `string`**, и это принципиальный момент.

Разберём аккуратно и **без предположений**.

* * *

1\. Что такое `Application.Version` в nanoCAD
=============================================

В .NET API nanoCAD:

```csharp
Application.Version
```

возвращает **`System.Version`**, а не строку.

Типично:

```csharp
System.Version { Major = 23, Minor = 0, Build = 0, Revision = 0 }
```

Это **лучший вариант**, потому что:

*   не нужен парсинг
*   формат стабилен
*   Major — ровно то, что нужно loader’у

* * *

2\. Правильный детект версии (рекомендуемый)
============================================

```csharp
public static int DetectMajor()
{
    try
    {
        Version v = Application.Version;
        return v.Major;
    }
    catch (Exception ex)
    {
        throw new InvalidOperationException(
            "Не удалось получить Application.Version", ex);
    }
}
```

✔ надёжно  
✔ без строк  
✔ без рефлексии

* * *

3\. Что важно учитывать
=======================

### 3.1 Когда `Application.Version` доступен

*   доступен **уже в `IExtensionApplication.Initialize()`**
*   безопасен для loader
*   не требует полной инициализации документа

* * *

### 3.2 Что НЕ делать

```csharp
Application.Version.ToString().Split('.')
```

— избыточно и хрупко.

* * *

4\. Fallback, если API недоступен (редко)
=========================================

На практике `Application.Version` есть в 23 / 24 / 26.  
Но если loader должен быть _параноидально_ устойчив:

```csharp
private static int? TryFromApplication()
{
    try
    {
        return Application.Version?.Major;
    }
    catch
    {
        return null;
    }
}
```

* * *

5\. Registry остаётся вторичным
===============================

Registry нужен только если:

*   loader запускается в нетипичном контексте
*   API недоступен (очень редко)

* * *

6\. Итоговая схема детекта
==========================

```csharp
int major = Application.Version.Major;
```

Если это не сработало — это **не штатный запуск nanoCAD**.

* * *

Ключевой вывод
--------------

> В nanoCAD **`Application.Version` — `System.Version`**, и именно поэтому  
> **детект версии через него — эталонный и самый безопасный вариант**.

Если хочешь, следующим шагом могу:

*   показать **минимальный loader целиком**
*   разобрать **реальные значения Version у 23 / 24 / 26**
*   обсудить **что делать при beta / SP / hotfix версиях**

## Prompt:
Есть ли смысл в лоадер добавлять логирование?
Или это лишнее
Если адаптер загрузился ии так понятно, а если нет? Как сообщить пользователю не уронив хост

## Response:
Коротко: **да, логирование в loader имеет смысл**, но **очень ограниченное**.  
Loader ≠ Core. Его логирование решает _другую задачу_.

* * *

1\. Зачем логирование вообще нужно в loader
-------------------------------------------

Loader — это:

*   единственная точка входа
*   место, где:
    *   определяется версия хоста
    *   выбирается DLL
    *   происходит `Assembly.LoadFrom`
*   зона **самых тяжёлых для диагностики ошибок**

Без логов ты видишь только:

> «плагин не работает»

и **не знаешь где**:

*   версия не та?
*   DLL не найдена?
*   зависимость не подтянулась?
*   `Initialize()` упал?

* * *

2\. Почему нельзя тащить “нормальный” логгер
--------------------------------------------

❌ **NLog / Serilog / DI** в loader:

*   увеличивает поверхность отказа
*   требует конфигов
*   может упасть **раньше**, чем адаптер загрузится
*   нарушает принцип «тонкого loader»

📌 Loader **не должен** зависеть от инфраструктуры.

* * *

3\. Правильный уровень логирования loader’а
-------------------------------------------

### ✔ Допустимо

*   `System.Diagnostics.Trace`
*   простой `StreamWriter`
*   лог **в один файл**
*   без конфигурации
*   без уровней/таргетов

### ❌ Недопустимо

*   async логирование
*   external packages
*   static singletons со сложной логикой

* * *

4\. Минимальный, безопасный logger для loader
---------------------------------------------

```csharp
internal static class LoaderLog
{
    private static readonly string _path =
        Path.Combine(
            Environment.GetFolderPath(
                Environment.SpecialFolder.LocalApplicationData),
            "SpecSPDS",
            "loader.log");

    public static void Info(string message)
        => Write("INFO", message);

    public static void Error(string message, Exception? ex = null)
        => Write("ERROR", message + "\n" + ex);

    private static void Write(string level, string message)
    {
        try
        {
            Directory.CreateDirectory(Path.GetDirectoryName(_path)!);
            File.AppendAllText(
                _path,
                $"{DateTime.Now:O} [{level}] {message}\n");
        }
        catch
        {
            // намеренно игнорируем
        }
    }
}
```

📌 Ошибка логирования **никогда** не должна валить loader.

* * *

5\. Что именно логировать в loader
----------------------------------

Минимум:

```text
loader started
nanoCAD version detected: 26
loading SpecSPDS.NanoCad26.dll
plugin Initialize started
plugin Initialize failed: <message>
```

Не больше.

* * *

6\. Как сообщать пользователю, не уронив хост
---------------------------------------------

### Золотое правило

**UI — только в самом конце и только при фатальной ошибке**

* * *

### Пример `Initialize()` loader’а

```csharp
public void Initialize()
{
    LoaderLog.Info("Loader started");

    try
    {
        int version = Application.Version.Major;
        LoaderLog.Info($"nanoCAD detected: {version}");

        LoadAndRun(version);

        LoaderLog.Info("Plugin initialized successfully");
    }
    catch (Exception ex)
    {
        LoaderLog.Error("Initialization failed", ex);

        SafeNotifyUser(
            "SpecSPDS не был загружен.\n" +
            "Подробности: %LOCALAPPDATA%\\SpecSPDS\\loader.log");
    }
}
```

* * *

### Safe UI-уведомление

```csharp
private static void SafeNotifyUser(string message)
{
    try
    {
#if NCAD26
        Application.ShowAlertDialog(message);
#else
        Application.ShowNotification(message);
#endif
    }
    catch
    {
        // даже UI не должен ронять хост
    }
}
```

* * *

7\. Почему «и так понятно» — неверное допущение
-----------------------------------------------

> _«Если адаптер загрузился — и так понятно»_

Да.  
Но **если не загрузился — непонятно ничего**:

*   пользователю
*   тебе через месяц
*   тебе на другой машине
*   тебе после обновления nanoCAD

Loader без логов = чёрный ящик.

* * *

8\. Итоговая рекомендация
-------------------------

| Вопрос | Ответ |
| --- | --- |
| Логирование в loader нужно? | ✔ Да |
| Полноценный логгер? | ❌ Нет |
| Минимальный файл-лог? | ✔ Да |
| UI-уведомление? | ✔ Только при фатале |
| Игнорировать ошибки логирования? | ✔ Обязательно |

* * *

Ключевой вывод
--------------

> **Loader должен логировать ровно столько, чтобы объяснить, почему плагин не загрузился, и не больше.**

Если хочешь — следующим шагом могу:

*   показать **полный loader (detector + log + load)**
*   разобрать, **куда именно лучше писать лог в Windows**
*   показать вариант **без файлов, только Trace**

## Prompt:
Эти логи надо чистить?

## Response:
Коротко: **да, но примитивно**.  
Loader-логи **не должны расти бесконечно**, но и полноценная ротация им не нужна.

* * *

1\. Особенности loader-логов
----------------------------

Loader пишет:

*   **очень редко** (старт nanoCAD)
*   **очень мало** (10–50 строк за запуск)
*   **только при проблемах** представляет интерес

Это не эксплуатационные логи.

* * *

2\. Что НЕ нужно делать
-----------------------

❌ Ротация по датам  
❌ Архивация  
❌ NLog / rolling files  
❌ Очистка по таймеру  
❌ Фоновые потоки

Любая сложность здесь — лишний риск.

* * *

3\. Правильная стратегия очистки
--------------------------------

### Вариант 1 (рекомендуемый): ограничение размера

> **Оставлять только последние N КБ**

```csharp
private const long MaxSize = 256 * 1024; // 256 KB

private static void TrimIfNeeded(string path)
{
    try
    {
        var fi = new FileInfo(path);
        if (!fi.Exists || fi.Length <= MaxSize)
            return;

        using var fs = new FileStream(path, FileMode.Open, FileAccess.Read);
        fs.Seek(-MaxSize, SeekOrigin.End);

        using var reader = new StreamReader(fs);
        string tail = reader.ReadToEnd();

        File.WriteAllText(path, tail);
    }
    catch
    {
        // игнорируем
    }
}
```

Вызывать **перед первой записью**.

✔ просто  
✔ детерминировано  
✔ безопасно

* * *

### Вариант 2: пересоздавать при каждом запуске

```csharp
File.WriteAllText(path, string.Empty);
```

✔ ещё проще  
❌ теряется история предыдущего падения

Подходит, если loader стабилен.

* * *

### Вариант 3: дата последнего изменения (опционально)

Удалять, если старше N дней:

```csharp
if (File.GetLastWriteTimeUtc(path) < DateTime.UtcNow.AddDays(-30))
    File.Delete(path);
```

Использовать **только вместе** с вариантом 1.

* * *

4\. Что я рекомендую для твоего случая
--------------------------------------

Для SpecSPDS:

*   ✔ **1 файл**
*   ✔ **Max 256 KB**
*   ✔ trim при старте loader
*   ✔ без архивов

Это занимает <20 строк кода и решает проблему навсегда.

* * *

5\. Почему не оставлять “как есть”
----------------------------------

Через год:

*   десятки запусков в день
*   обновления nanoCAD
*   тестовые сборки
*   разные машины

→ лог в несколько мегабайт  
→ читать невозможно  
→ люди начинают его удалять вручную

* * *

6\. Итог
--------

| Вопрос | Ответ |
| --- | --- |
| Чистить логи? | ✔ Да |
| Сложная ротация? | ❌ Нет |
| Ограничение размера? | ✔ Да |
| Потеря старых данных допустима? | ✔ Да |

* * *

### Ключевой вывод

> **Loader-лог — это диагностический след, а не журнал эксплуатации.  
> Он должен быть коротким, саморегулируемым и безопасным.**

Если хочешь, дальше могу:

*   собрать **LoaderLog.cs целиком**
*   предложить **общий каталог логов loader + core**
*   разобрать, как **не конфликтовать с NLog адаптера**

## Prompt:
Подводим итог
Напиши класс логера его очистки
Пример использования

## Response:
Ниже — **итоговый минималистичный logger для loader**:  
один файл, автоочистка по размеру, безопасный (ничего не роняет), без зависимостей.

* * *

1\. Класс `LoaderLogger`
------------------------

```csharp
using System;
using System.IO;
using System.Text;

internal static class LoaderLogger
{
    private const long MaxSizeBytes = 256 * 1024; // 256 KB

    private static readonly string LogPath =
        Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData),
            "SpecSPDS",
            "loader.log");

    private static bool _initialized;

    public static void Info(string message)
        => Write("INFO", message);

    public static void Error(string message, Exception? ex = null)
        => Write("ERROR", ex == null ? message : $"{message}\n{ex}");

    private static void Write(string level, string message)
    {
        try
        {
            EnsureInitialized();

            var line =
                $"{DateTime.Now:yyyy-MM-dd HH:mm:ss.fff} [{level}] {message}{Environment.NewLine}";

            File.AppendAllText(LogPath, line, Encoding.UTF8);
        }
        catch
        {
            // Логгер loader НИКОГДА не должен ронять хост
        }
    }

    private static void EnsureInitialized()
    {
        if (_initialized)
            return;

        _initialized = true;

        try
        {
            Directory.CreateDirectory(Path.GetDirectoryName(LogPath)!);
            TrimIfNeeded();
        }
        catch
        {
            // игнорируем
        }
    }

    private static void TrimIfNeeded()
    {
        var fi = new FileInfo(LogPath);
        if (!fi.Exists || fi.Length <= MaxSizeBytes)
            return;

        using var fs = new FileStream(LogPath, FileMode.Open, FileAccess.Read);
        fs.Seek(-MaxSizeBytes, SeekOrigin.End);

        using var reader = new StreamReader(fs, Encoding.UTF8);
        string tail = reader.ReadToEnd();

        File.WriteAllText(LogPath, tail, Encoding.UTF8);
    }
}
```

### Свойства этого логгера

*   ✔ один файл
*   ✔ автоограничение размера
*   ✔ без `static ctor`
*   ✔ без внешних пакетов
*   ✔ ошибки логирования игнорируются
*   ✔ безопасен для `Initialize()`

* * *

2\. Пример использования в loader
---------------------------------

```csharp
public sealed class EntryPoint : IExtensionApplication
{
    public void Initialize()
    {
        LoaderLogger.Info("Loader started");

        try
        {
            int major = Application.Version.Major;
            LoaderLogger.Info($"nanoCAD detected: {major}");

            LoadAndRunAdapter(major);

            LoaderLogger.Info("Adapter initialized successfully");
        }
        catch (Exception ex)
        {
            LoaderLogger.Error("Loader initialization failed", ex);
            SafeNotifyUser();
        }
    }

    public void Terminate()
    {
        LoaderLogger.Info("Loader terminated");
    }

    private static void LoadAndRunAdapter(int major)
    {
        string dllPath = ResolveAdapterPath(major);

        LoaderLogger.Info($"Loading adapter: {dllPath}");

        var asm = Assembly.LoadFrom(dllPath);

        var entryType = asm.GetTypes()
            .First(t => typeof(IPluginEntry).IsAssignableFrom(t));

        var entry = (IPluginEntry)Activator.CreateInstance(entryType)!;
        entry.Initialize();
    }

    private static string ResolveAdapterPath(int major)
    {
        return major switch
        {
            23 => "SpecSPDS.NanoCad23.dll",
            24 => "SpecSPDS.NanoCad24.dll",
            26 => "SpecSPDS.NanoCad26.dll",
            _  => throw new NotSupportedException(
                      $"nanoCAD {major} не поддерживается")
        };
    }

    private static void SafeNotifyUser()
    {
        try
        {
#if NCAD26
            Application.ShowAlertDialog(
                "SpecSPDS не был загружен.\n" +
                "Подробности см. в loader.log");
#else
            Application.ShowNotification(
                "SpecSPDS не был загружен.\n" +
                "Подробности см. в loader.log");
#endif
        }
        catch
        {
            // даже UI не должен ломать хост
        }
    }
}
```

* * *

3\. Куда писать лог (итог)
--------------------------

```
%LOCALAPPDATA%\SpecSPDS\loader.log
```

*   доступен пользователю
*   не требует прав администратора
*   не конфликтует с логами адаптера (NLog)

* * *

Финальный вывод
---------------

*   **Да, логирование в loader нужно**
*   **Да, логи нужно чистить**
*   Делать это надо **максимально примитивно**
*   Loader-лог — это _страховочная нить_, а не система логирования

Этот код можно копировать как есть и использовать без доработок.

## Prompt:
это сервис или инфраструктура, в какой каталог?

## Response:
Коротко: **это инфраструктура loader’а**, не сервис домена.  
Размещать нужно **в инфраструктурном слое loader**, максимально близко к точке входа.

* * *

1\. Классификация
-----------------

### Что это **НЕ**:

*   ❌ не domain-service
*   ❌ не application-service
*   ❌ не part of Core
*   ❌ не reusable logging abstraction

### Что это **ЕСТЬ**:

*   ✔ infrastructure utility
*   ✔ технический helper loader’а
*   ✔ реализация сквозной (cross-cutting) инфраструктуры
*   ✔ **часть loader, а не SpecSPDS.Core**

* * *

2\. Рекомендуемая структура каталогов
-------------------------------------

### Вариант (оптимальный)

```
SpecSPDS.Loader
│
├─ EntryPoint.cs
├─ Infrastructure
│   ├─ LoaderLogger.cs
│   └─ HostVersionDetector.cs
│
├─ Loading
│   ├─ AdapterResolver.cs
│   └─ AdapterLoader.cs
│
└─ Contracts
    └─ IPluginEntry.cs
```

📌 `LoaderLogger` лежит рядом с:

*   детектом версии
*   механизмом загрузки сборок

Это **единый технический слой**.

* * *

3\. Почему не `Services`
------------------------

`Services` обычно означает:

*   бизнес-логику
*   orchestration use-cases
*   DI
*   повторное использование

LoaderLogger:

*   не бизнес
*   не переиспользуется
*   не подменяется
*   не тестируется отдельно

➡ `Services` будет вводить в заблуждение.

* * *

4\. Почему не `Core / Common / Utils`
-------------------------------------

*   `Core` → потянешь зависимости в адаптеры
*   `Common` → начнёт использоваться “где попало”
*   `Utils` → свалка без ответственности

Loader должен быть **замкнутым**.

* * *

5\. Namespace
-------------

```csharp
namespace SpecSPDS.Loader.Infrastructure;
```

или, если проще:

```csharp
namespace SpecSPDS.Loader.Internal;
```

Главное:

*   `internal`
*   явно привязан к loader

* * *

6\. Правило на будущее
----------------------

Если код:

*   используется **только в loader**
*   не должен “утечь” в Core
*   не должен развиваться

→ **Infrastructure loader’а**

* * *

Итог
----

| Вопрос | Ответ |
| --- | --- |
| Это сервис? | ❌ Нет |
| Это инфраструктура? | ✔ Да |
| Где хранить? | `SpecSPDS.Loader/Infrastructure` |
| Делать public? | ❌ Нет (`internal`) |

* * *

### Ключевой вывод

> **LoaderLogger — часть технической инфраструктуры загрузчика и должен оставаться локальным, закрытым и простым.**

Если нужно — следующим шагом могу:

*   привести **полную структуру SpecSPDS.Loader**
*   сравнить с вариантом _без Infrastructure-папки_
*   разобрать, где держать **контракты vs инфраструктуру**

## Prompt:
/* EntryPoint.cs
 * © Andrey Bushman, 2014
 * Поиск и загрузка версии плагина .NET, ARX или VBA, наиболее пригодной для 
 * текущей версии AutoCAD.
 * http://bushman-andrey.blogspot.ru/2014/06/dll-autocad.html
 */
using System;
using System.Reflection;
using dRz.nCad.Loader.Infrastructure;

#if AC

using Rtm = Autodesk.AutoCAD.Runtime;

#elif NC

using HostMgd.ApplicationServices;
using HostMgd.EditorInput;
using Rtm = Teigha.Runtime;

#endif

[assembly: Rtm.ExtensionApplication(typeof(dRz.nCad.Loader.EntryPoint))]

namespace dRz.nCad.Loader
{

    /// <summary>
    /// Задачей данного класса является поиск и загрузка в AutoCAD наиболее 
    /// подходящей для него версии плагина.
    /// </summary>
    public sealed class EntryPoint : Rtm.IExtensionApplication
    {
        const string netPluginExtension = ".dll";
        static readonly string[] extensions = new string[] { ".arx", ".dvb" };
        static readonly string[] methodNames = new string[] { "LoadArx", "LoadDVB"
    };

        /// <summary>
        /// Код этого метода будет запущен на исполнение при загрузке сборки в 
        /// AutoCAD. В результате его работы происходит попытка найти и загрузить в
        /// AutoCAD наиболее подходящую версию плагина из имеющихся в наличии.
        /// </summary>
        public void Initialize()

        {
            LoaderLogger.Info("Loader started");

            // Для начала извлекаем информацию о текущей версии AutoCAD и ищем
            // соответствующую ей версию файла. Имя такого файла должно 
            // формироваться по правилу: 
            //    ИмяТекущейСборки.Major.Minor[x86|x64].(dll|arx|dvb).
            // Где <Major> и <Minor> - это значения одноимённых свойств объекта 
            // Version, полученного из Application.Version.
            Version version = Application.Version;

            LoaderLogger.Info($"nanoCAD detected: {version.ToString()}");

            string fileFullName = GetType().Assembly.Location;

            Version minVersion = new Version(23, 0);

            FileInfo targetDllFullName = FindFile(fileFullName, version, minVersion);

            if (targetDllFullName == null)
            {
                string msg = $"Не найден подходящий адаптер для nanoCAD {version.ToString()}";
                LoaderLogger.Error($"{msg}");

                //не найден хуже не будет, сообщаем об этом пользователю
                Document doc = Application.DocumentManager.MdiActiveDocument;
                if (doc == null)
                {
                    return;
                }

                Editor ed = doc.Editor;

                ed.WriteMessage($"{msg}");

                return;
            }

            LoaderLogger.Info($"Loading adapter: {targetDllFullName}");

            // Если найден файл, соответствующий нашей версии AutoCAD, то 
            // загружаем его.
            Assembly? asm = null;
            try
            {
                if (targetDllFullName.Extension.Equals(netPluginExtension,
                  StringComparison.CurrentCultureIgnoreCase))
                    asm = Assembly.LoadFrom(targetDllFullName.FullName);
                else
                {
                    int index = Array.IndexOf(extensions, targetDllFullName.Extension);

                    if (index >= 0)
                    {
                        object application = Application.AcadApplication;

                        application.GetType().InvokeMember(methodNames[index], BindingFlags
                          .InvokeMethod, null, application, new object[] {
                            targetDllFullName.FullName });
                    }
                }
                LoaderLogger.Info("Adapter initialized successfully");
            }
            catch (Exception ex)
            {
                LoaderLogger.Error(ex.Message, ex);
            }

        }

        /// <summary>
        /// Получить имя наиболее подходящего файла, для его последующей загрузки в
        /// AutoCAD. Если такой файл не будет найден, то возвращается null.
        /// </summary>
        /// <param name="fileFullName">"Базовое" имя файла, т.е. полное имя 
        /// файла без указания в нём версий ядра и разрядности платформы.</param>
        /// <param name="expectedVersion">Версия AutoCAD, для которой следует 
        /// выполнить поиск соответствующей версии файла.</param>
        /// <param name="minVersion">Наименьшая версия AutoCAD, ниже которой не 
        /// следует выполнять поиск.</param>
        /// <returns>Возвращается FileInfo наиболее подходящего файла, для его 
        /// последующей загрузки в AutoCAD. Если такой файл не будет найден, то 
        /// возвращается null.</returns>
        private FileInfo FindFile(string fileFullName, Version expectedVersion,
          Version minVersion)
        {

            if (fileFullName == null)
                throw new ArgumentNullException("fileFullName");

            if (fileFullName.Trim() == string.Empty)
                throw new ArgumentException(
                  "fileFullName.Trim() == String.Empty");

            if (expectedVersion < minVersion)
                throw new ArgumentException(
                  "expectedVersion < minVersion");

            int major = expectedVersion.Major;
            //if (major != 26)
            //{
            //    major = 23;
            //}
            int minor = expectedVersion.Minor;

            string? directory = Path.GetDirectoryName(fileFullName);
            string fileName = Path.GetFileNameWithoutExtension(fileFullName);

            string coreString = string.Format("{0}.{1}", major.ToString(),
              minor.ToString());
            //string coreString = string.Format("{0}", major.ToString());

            string subDirectoryName = "R" + coreString;
            string subDirectoryName_xPlatform = subDirectoryName + (IntPtr.Size == 4
              ? "x86" : "x64");

            string targetFileName = string.Empty;
            string targetFileName_xPlatform = string.Empty;
            string targetFileFullName = string.Empty;
            string targetFileFullName_xPlatform = string.Empty;

            List<string> items = new List<string>(extensions);
            items.Insert(0, netPluginExtension);

            string name = string.Empty;

            foreach (string extension in items)
            {

                targetFileName = string.Format("{0}.{1}{2}", fileName, coreString,
                  extension);
                targetFileName_xPlatform = string.Format("{0}.{1}{2}{3}", fileName,
                  coreString, IntPtr.Size == 4 ? "x86" : "x64", extension);

                // Сначала выполняем поиск в текущем каталоге
                targetFileFullName = Path.Combine(directory, targetFileName);
                if (File.Exists(targetFileFullName))
                {
                    name = targetFileFullName;
                    break;
                }
                targetFileFullName_xPlatform = Path.Combine(directory,
                  targetFileName_xPlatform);
                if (File.Exists(targetFileFullName_xPlatform))
                {
                    name = targetFileFullName_xPlatform;
                    break;
                }

                // Если в текущем каталоге подходящий файл не найден, то продолжаем
                // поиск по соответствующим подкаталогам
                targetFileFullName = directory + "\\" + subDirectoryName +
                  "\\" + targetFileName;
                if (File.Exists(targetFileFullName))
                {
                    name = targetFileFullName;
                    break;
                }

                targetFileFullName_xPlatform = directory + "\\" +
                  subDirectoryName_xPlatform + "\\" + targetFileName_xPlatform;
                if (File.Exists(targetFileFullName_xPlatform))
                {
                    name = targetFileFullName_xPlatform;
                    break;
                }
            }

            // Если найден файл, соответствующий нашей версии AutoCAD, то возвращаем 
            // соответствующий ему объект FileInfo.
            if (File.Exists(name))
            {
                return new FileInfo(name);
            }
            // Если соответствия не найдено, то продолжаем поиск, последовательно 
            // проверяя наличие подходящего файла для более ранних версий AutoCAD
            else
            {
                if (minor == 0)
                {
                    minor = 3;
                    --major;
                }
                else
                {
                    --minor;
                }

                Version version = new Version(major, minor);
                if (version < minVersion)
                    return null;
                FileInfo file = FindFile(fileFullName, new Version(major, minor),
                  minVersion);
                return file;
            }
        }

        /// <summary>
        /// Код данного метода выполняется при завершении работы AutoCAD.
        /// </summary>
        public void Terminate()
        {
            LoaderLogger.Info("Loader terminated");
        }

    }
}
как корректно передать в логер assembly product =SpecSPDS

## Response:
Задача понятна:  
**нужно, чтобы loader-логер писал `AssemblyProduct = "SpecSPDS"` корректно**, без жёстких строк и без утечки зависимости в адаптеры.

Ниже — **правильный и минимальный способ**.

* * *

1\. Где брать `AssemblyProduct` (эталон)
----------------------------------------

Корректный источник — **атрибут сборки loader’а**:

```csharp
[assembly: AssemblyProduct("SpecSPDS")]
```

Чтение:

```csharp
var product =
    Assembly.GetExecutingAssembly()
        .GetCustomAttribute<AssemblyProductAttribute>()?
        .Product;
```

📌 Важно:

*   **`GetExecutingAssembly()`**, а не `GetEntryAssembly()`
*   loader — это и есть _executing assembly_

* * *

2\. Почему НЕ надо читать product каждый раз
--------------------------------------------

*   рефлексия
*   I/O нет, но лишняя работа
*   loader стартует один раз → значение константно

➡ **прочитать один раз при старте loader’а**  
➡ передать логеру как контекст

* * *

3\. Минимальное расширение `LoaderLogger`
-----------------------------------------

### Добавляем контекст продукта

```csharp
internal static class LoaderLogger
{
    private static string _product = "Unknown";

    public static void SetProduct(string product)
    {
        if (!string.IsNullOrWhiteSpace(product))
            _product = product;
    }

    public static void Info(string message)
        => Write("INFO", message);

    public static void Error(string message, Exception? ex = null)
        => Write("ERROR", ex == null ? message : $"{message}\n{ex}");

    private static void Write(string level, string message)
    {
        try
        {
            EnsureInitialized();

            var line =
                $"{DateTime.Now:yyyy-MM-dd HH:mm:ss.fff} " +
                $"[{_product}] [{level}] {message}{Environment.NewLine}";

            File.AppendAllText(LogPath, line, Encoding.UTF8);
        }
        catch
        {
            // loader logger не имеет права ломать хост
        }
    }

    // остальной код без изменений
}
```

📌 Это **не сервис**, а _однократная конфигурация инфраструктуры_.

* * *

4\. Где и как устанавливать product (правильно)
-----------------------------------------------

### В `EntryPoint.Initialize()` — в самом начале

```csharp
public void Initialize()
{
    var asm = GetType().Assembly;

    var product =
        asm.GetCustomAttribute<AssemblyProductAttribute>()?.Product
        ?? asm.GetName().Name
        ?? "Unknown";

    LoaderLogger.SetProduct(product);

    LoaderLogger.Info("Loader started");
```

✔ без static ctor  
✔ без Core  
✔ без DI  
✔ безопасно

* * *

5\. Как это будет выглядеть в логе
----------------------------------

```
2026-01-19 10:42:01.123 [SpecSPDS] [INFO] Loader started
2026-01-19 10:42:01.130 [SpecSPDS] [INFO] nanoCAD detected: 26.0.0.0
2026-01-19 10:42:01.145 [SpecSPDS] [INFO] Loading adapter: SpecSPDS.NanoCad26.dll
2026-01-19 10:42:01.312 [SpecSPDS] [INFO] Adapter initialized successfully
```

Это **идеальный уровень детализации для loader**.

* * *

6\. Почему это архитектурно корректно
-------------------------------------

*   product — **метаданные сборки**
*   loader — **владелец логера**
*   адаптеры и Core:
    *   ничего не знают о loader-логере
    *   не зависят от него

➡ нет утечек ответственности  
➡ нет циклических зависимостей

* * *

7\. Чего НЕ стоит делать
------------------------

❌ Читать product в static ctor логера  
❌ Жёстко писать `"SpecSPDS"` в коде  
❌ Пытаться получить product из адаптера  
❌ Использовать `Application.ProductName` (в nanoCAD = ODA)

* * *

Итог
----

**Корректная схема:**

1.  `EntryPoint.Initialize()`
2.  Читаем `AssemblyProduct` **у loader’а**
3.  Передаём в `LoaderLogger.SetProduct(...)`
4.  Дальше логер пишет автоматически

* * *

### Ключевой вывод

> **`AssemblyProduct` — это контекст загрузчика, а не доменная информация.  
> Его нужно прочитать один раз и зафиксировать в инфраструктуре loader’а.**

Если хочешь — следующим шагом могу:

*   привести **финальную версию EntryPoint.cs целиком**
*   предложить **единый формат логов loader + core**
*   разобрать, **как отличать loader-лог от адаптер-лога**

## Prompt:
SpecSPDS для пути лога

## Response:
Подводя итог по **SpecSPDS** и логированию — фиксируем архитектурно корректный вариант.

* * *

1\. Что это такое по слоям
--------------------------

### Логирование — **инфраструктура**

Причины:

*   не содержит бизнес-логики SpecSPDS;
*   используется bootstrap’ом, loader’ом и адаптерами;
*   может быть заменено (NLog / Trace / file);
*   не зависит от nanoCAD API напрямую.

**Не сервис домена**, а техническая инфраструктура.

* * *

2\. Где размещать в проекте
---------------------------

Рекомендуемая структура:

```
SpecSPDS.Core
 └─ Infrastructure
    └─ Logging
       ├─ IAppLogger.cs
       ├─ FileLogger.cs
       └─ LogCleaner.cs
```

Почему **Core**, а не `SpecSPDS.NCadXX`:

*   путь лога — часть идентичности продукта SpecSPDS;
*   лог нужен **до** загрузки адаптера;
*   Core можно тестировать без CAD.

Адаптер nanoCAD **использует**, но не определяет логгер.

* * *

3\. Путь лога для SpecSPDS
--------------------------

Единый, стабильный, не зависящий от версии CAD:

```csharp
%AppData%\SpecSPDS\Logs
```

Пример:

```
C:\Users\<user>\AppData\Roaming\SpecSPDS\Logs
```

Внутри — файлы:

```
specspds-2026-01-19.log
```

* * *

4\. Класс логгера (минимальный, без NLog)
-----------------------------------------

### IAppLogger

```csharp
public interface IAppLogger
{
    void Info(string message);
    void Warn(string message);
    void Error(string message, Exception? ex = null);
}
```

* * *

### FileLogger

```csharp
public sealed class FileLogger : IAppLogger
{
    private readonly string _logFile;

    public FileLogger(string basePath)
    {
        Directory.CreateDirectory(basePath);

        _logFile = Path.Combine(
            basePath,
            $"specspds-{DateTime.Today:yyyy-MM-dd}.log");
    }

    public void Info(string message)  => Write("INFO", message);
    public void Warn(string message)  => Write("WARN", message);
    public void Error(string message, Exception? ex = null)
        => Write("ERROR", $"{message}\n{ex}");

    private void Write(string level, string message)
    {
        File.AppendAllText(
            _logFile,
            $"{DateTime.Now:HH:mm:ss} [{level}] {message}\n");
    }
}
```

* * *

5\. Очистка логов (retention policy)
------------------------------------

### LogCleaner

```csharp
public static class LogCleaner
{
    public static void Clean(string logDir, int keepDays = 14)
    {
        if (!Directory.Exists(logDir))
            return;

        var border = DateTime.Today.AddDays(-keepDays);

        foreach (var file in Directory.GetFiles(logDir, "*.log"))
        {
            if (File.GetCreationTime(file) < border)
            {
                try { File.Delete(file); }
                catch { /* ignore */ }
            }
        }
    }
}
```

**Когда вызывать:**

*   один раз при старте loader’а;
*   **до** загрузки адаптера.

* * *

6\. Пример использования в Loader
---------------------------------

```csharp
string logDir =
    Path.Combine(
        Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData),
        "SpecSPDS",
        "Logs");

LogCleaner.Clean(logDir);

IAppLogger logger = new FileLogger(logDir);

try
{
    logger.Info("SpecSPDS loader started");

    var adapter = AdapterFactory.LoadForHost();
    adapter.Initialize();

    logger.Info("Adapter initialized successfully");
}
catch (Exception ex)
{
    logger.Error("Failed to initialize SpecSPDS", ex);

    // UI уведомление без падения хоста
    McNotifier.Show(
        "SpecSPDS не был загружен.\nПодробности см. в логах.",
        McNotifierIcon.Error);
}
```

* * *

7\. Ответы на ключевые вопросы (коротко)
----------------------------------------

| Вопрос | Ответ |
| --- | --- |
| Есть ли смысл логировать loader | **Да**, это единственное место, где видно «почему не загрузилось» |
| Чистить ли логи | **Да**, по дате |
| Где хранить | `%AppData%\SpecSPDS\Logs` |
| Сервис или инфраструктура | **Инфраструктура** |
| Зависит от nanoCAD | **Нет** |

* * *

8\. Архитектурное правило (важно)
---------------------------------

> Loader **никогда не должен кидать исключения наружу**.  
> Все ошибки — в лог + уведомление пользователю.

Если нужно — следующим шагом можно:

*   обернуть `IAppLogger` в NLog;
*   добавить `CompositeLogger` (файл + Trace);
*   связать лог с `AssemblyInformationalVersion`.

Скажи, если нужен вариант именно под **NLog + nanoCAD Notifier target**.

## Prompt:
FileLogger возможно лучше static?

## Response:
Коротко: **нет, `FileLogger` не стоит делать `static`**.  
Ниже — обоснование и допустимый компромисс.

* * *

Почему `static` — плохая идея
-----------------------------

### 1\. Жёсткая глобальная связанность

```csharp
static FileLogger
```

*   невозможно заменить реализацию (NLog / Trace / mock);
*   усложняет тестирование;
*   появляется скрытое глобальное состояние.

Для **bootstrap / loader** это особенно критично.

* * *

### 2\. Неявная инициализация

Статик почти всегда приводит к коду вида:

```csharp
FileLogger.Init(path);
FileLogger.Info("...");
```

Проблемы:

*   порядок вызовов не гарантирован;
*   ошибки инициализации сложнее контролировать;
*   сложнее понять жизненный цикл.

* * *

### 3\. Несколько хостов / адаптеров

В перспективе:

*   разные CAD (nanoCAD / MultiCAD);
*   разные каталоги логов;
*   разные политики retention.

`static` это блокирует.

* * *

Что лучше вместо `static`
-------------------------

### Вариант 1 (рекомендуемый): **instance + DI вручную**

```csharp
IAppLogger logger = new FileLogger(logDir);
```

Передаётся:

*   в loader;
*   в bootstrap;
*   в адаптер.

Просто и прозрачно.

* * *

### Вариант 2 (допустимый компромисс): **static factory**

Если не хочется таскать logger по всем конструкторам:

```csharp
public static class AppLog
{
    private static IAppLogger? _logger;

    public static void Init(IAppLogger logger)
        => _logger = logger;

    public static IAppLogger Current =>
        _logger ?? throw new InvalidOperationException("Logger not initialized");
}
```

Использование:

```csharp
AppLog.Init(new FileLogger(logDir));

AppLog.Current.Info("Loader started");
```

✔ контроль инициализации  
✔ можно подменить реализацию  
✖ всё ещё глобальный доступ (но управляемый)

* * *

Когда `static` допустим
-----------------------

Только если выполняются **все** условия:

*   один файл лога навсегда;
*   нет тестов;
*   нет DI;
*   код живёт строго внутри одного CAD-хоста;
*   нет планов на расширение.

**SpecSPDS под 23/24/26 этим условиям не соответствует.**

* * *

Архитектурный вывод
-------------------

| Вариант | Оценка |
| --- | --- |
| `static FileLogger` | ❌ |
| `FileLogger` как instance | ✅ **лучший** |
| `static AppLog + instance внутри` | ⚠ допустимо |

* * *

### Правило для SpecSPDS

> **Логгер — инфраструктурный instance**,  
> инициализируется в loader,  
> используется через интерфейс.

Если хочешь — дальше можно разобрать:

*   thread-safety (`lock` / async);
*   ротацию по размеру;
*   миграцию на NLog без изменения Core.

## Prompt:
Мы пишем простой логер для лоадера, это автономная сборка, никаких core.
Загрузили лоадер в инициализации он нашел или нет библиотеку адаптера, результат и ошибки записал в лог.
Старые логи удалил по дате
Ничего лишнего.
Необходимый минимум

## Response:
Принято. Тогда фиксируем **минималистичную, автономную** реализацию **строго под loader**.  
Без Core, без DI, без расширяемости «на будущее».

* * *

Принципы (жёстко)
-----------------

*   одна сборка (Loader);
*   один каталог логов;
*   файловый лог;
*   очистка по дате;
*   ошибки **не пробрасываются наружу**;
*   логер **не используется адаптером**.

* * *

Архитектурное решение
---------------------

### Да, здесь **static уместен**

Причины:

*   loader живёт один раз;
*   нет тестов;
*   нет подмены реализации;
*   нет повторного использования;
*   лог — purely diagnostic.

В этом **узком** контексте `static` — нормальный и рациональный выбор.

* * *

Минимальный API
---------------

```csharp
internal static class LoaderLog
{
    void Init();
    void Info(string message);
    void Error(string message, Exception ex);
}
```

* * *

Каталог логов
-------------

Жёстко:

```
%AppData%\SpecSPDS\Loader\Logs
```

* * *

Реализация
----------

### LoaderLog.cs

```csharp
internal static class LoaderLog
{
    private static string _logFile = string.Empty;

    public static void Init()
    {
        try
        {
            string dir = Path.Combine(
                Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData),
                "SpecSPDS",
                "Loader",
                "Logs");

            Directory.CreateDirectory(dir);
            Cleanup(dir, keepDays: 14);

            _logFile = Path.Combine(
                dir,
                $"loader-{DateTime.Today:yyyy-MM-dd}.log");

            Write("INFO", "Loader initialized");
        }
        catch
        {
            // логер НИКОГДА не должен ломать загрузку CAD
        }
    }

    public static void Info(string message)
        => Write("INFO", message);

    public static void Error(string message, Exception ex)
        => Write("ERROR", $"{message}\n{ex}");

    private static void Write(string level, string message)
    {
        if (string.IsNullOrEmpty(_logFile))
            return;

        try
        {
            File.AppendAllText(
                _logFile,
                $"{DateTime.Now:HH:mm:ss} [{level}] {message}\n");
        }
        catch
        {
            // игнорируем
        }
    }

    private static void Cleanup(string dir, int keepDays)
    {
        DateTime border = DateTime.Today.AddDays(-keepDays);

        foreach (var file in Directory.GetFiles(dir, "*.log"))
        {
            try
            {
                if (File.GetCreationTime(file) < border)
                    File.Delete(file);
            }
            catch
            {
                // игнорируем
            }
        }
    }
}
```

* * *

Использование в loader
----------------------

```csharp
public void Initialize()
{
    LoaderLog.Init();

    try
    {
        LoaderLog.Info("SpecSPDS loader started");

        var adapter = AdapterResolver.Resolve();
        adapter.Initialize();

        LoaderLog.Info("Adapter loaded successfully");
    }
    catch (Exception ex)
    {
        LoaderLog.Error("Failed to load adapter", ex);

        McNotifier.Show(
            "SpecSPDS не загружен.\nПодробности см. в логах.",
            McNotifierIcon.Error);
    }
}
```

* * *

Почему это **правильно именно здесь**
-------------------------------------

*   ❌ нет NLog
*   ❌ нет DI
*   ❌ нет Core
*   ❌ нет зависимостей
*   ✅ диагностика старта
*   ✅ не роняет host
*   ✅ легко удалить / переписать

* * *

Архитектурное правило для loader
--------------------------------

> Loader — **одноразовый технический код**,  
> логер в нём может быть `static`,  
> но **не должен утекать дальше**.

Если дальше будешь выносить loader в общий bootstrap —  
тогда **static первым пойдёт под рефакторинг**.

## Prompt:
loader живёт один раз;
Живет пока жив хост

## Response:
Корректное уточнение. Формулировку надо зафиксировать точнее.

* * *

Жизненный цикл loader’а
-----------------------

**Фактически:**

*   сборка loader **загружается один раз**;
*   `Initialize()` вызывается **один раз**;
*   домен приложения живёт **пока живёт host (nanoCAD)**;
*   `static`\-состояние живёт **всё время работы host**.

То есть:

> loader живёт **не “один раз”**,  
> а **один раз инициализируется и дальше висит в AppDomain хоста**.

* * *

Влияет ли это на решение со `static`
------------------------------------

**Нет, критично не влияет**, потому что:

### 1\. Нет повторной инициализации

*   `Init()` вызывается один раз
*   повторного конфигурирования не требуется

### 2\. Нет параллельного использования

*   loader не используется командами
*   нет многопоточности
*   нет повторных записей из разных контекстов

### 3\. Нет сценария «перезапуска»

*   loader нельзя выгрузить
*   пересоздание состояния не требуется

* * *

Уточнённая формулировка правила
-------------------------------

Правильнее так:

> Loader — **долгоживущий, но одноразово инициализируемый объект**,  
> поэтому `static` допустим для **диагностического состояния**,  
> которое:
> 
> *   не участвует в бизнес-логике;
> *   не используется адаптерами;
> *   не требует повторной инициализации.
>     

* * *

Когда `static` станет ошибкой
-----------------------------

Сразу станет проблемой, если появится хотя бы одно из:

*   команды начнут писать в лог loader’а;
*   появится несколько адаптеров одновременно;
*   логер понадобится вне loader’а;
*   появится необходимость смены каталога логов;
*   понадобится unit-тестирование.

Тогда это **уже инфраструктура**, и:

*   `static` → сервис
*   конфигурация → извне
*   логер → общий

* * *

Итог
----

В текущих условиях SpecSPDS loader:

*   `static FileLogger` — **нормально**
*   очистка логов при старте — **правильно**
*   отсутствие зависимостей — **обязательно**
*   игнорирование ошибок логера — **обязательно**

Ты выбрал корректный уровень сложности для задачи.

## Prompt:
Как передать логеру specspds из assembly product для построения пути к каталогу логов?

## Response:
Коротко: **один раз прочитать `AssemblyProduct` и зафиксировать его внутри логера**.  
Никаких прокидываний, интерфейсов и зависимостей.

* * *

Источник истины
---------------

Для loader’а правильный источник — **его собственная сборка**:

```csharp
typeof(EntryPoint).Assembly
```

Не `ExecutingAssembly`, не `GetCallingAssembly`.

* * *

Чтение AssemblyProduct
----------------------

```csharp
internal static class AssemblyInfo
{
    public static readonly string Product = GetProduct();

    private static string GetProduct()
    {
        var asm = typeof(EntryPoint).Assembly;

        return asm
            .GetCustomAttribute<AssemblyProductAttribute>()
            ?.Product
            ?? asm.GetName().Name
            ?? "UnknownProduct";
    }
}
```

*   читается **один раз**;
*   безопасный fallback;
*   не зависит от host.

* * *

Использование в логере
----------------------

```csharp
internal static class LoaderLog
{
    private static string _logFile = string.Empty;

    public static void Init()
    {
        try
        {
            string product = AssemblyInfo.Product;

            string dir = Path.Combine(
                Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData),
                product,
                "Loader",
                "Logs");

            Directory.CreateDirectory(dir);
            Cleanup(dir, keepDays: 14);

            _logFile = Path.Combine(
                dir,
                $"loader-{DateTime.Today:yyyy-MM-dd}.log");

            Write("INFO", $"Loader initialized ({product})");
        }
        catch
        {
            // не ломаем host
        }
    }

    // остальное без изменений
}
```

* * *

Почему это корректно архитектурно
---------------------------------

*   loader **сам знает, кто он**;
*   нет передачи строк из `EntryPoint`;
*   нет дублирования `SpecSPDS`;
*   при ребрендинге меняется только `AssemblyInfo.cs`.

* * *

Где задаётся Product
--------------------

```csharp
[assembly: AssemblyProduct("SpecSPDS")]
```

Жёстко. Явно. Без магии.

* * *

Итоговое правило
----------------

> **Путь логов = функция от AssemblyProduct loader’а.**  
> Не от host, не от адаптера, не от версии CAD.

Для loader’а это **единственная устойчивая идентичность**.

## Prompt:
Если сделать не static будет надежнее?
Класс все равно будет жить    , пока не закроется хост?

## Response:
Короткий ответ: **нет, надёжнее не станет**.  
Длинный — ниже, по пунктам.

* * *

1\. Время жизни
---------------

### `static`

*   живёт в `AppDomain` хоста;
*   уничтожается при закрытии nanoCAD.

### `instance`

*   объект живёт, пока на него есть ссылка;
*   **сборка всё равно живёт до закрытия хоста**.

**Итог:** время жизни _эквивалентно_.

* * *

2\. Надёжность (что вообще может пойти не так)
----------------------------------------------

| Риск | static | instance |
| --- | --- | --- |
| Утечки памяти | ❌ | ❌ |
| Двойная инициализация | ❌ | ⚠️ возможно |
| Потеря состояния | ❌ | ⚠️ возможно |
| Ошибка конфигурации | ❌ | ❌ |
| Крах host из-за логера | ❌ | ❌ |

**Instance не даёт дополнительной защиты.**

* * *

3\. Где instance действительно лучше
------------------------------------

Только если есть хотя бы одно:

*   несколько логеров;
*   разные каталоги логов;
*   конфигурация изнаружи;
*   жизненный цикл короче host;
*   unit-тесты.

**У тебя этого нет.**

* * *

4\. Реальный риск instance в loader’е
-------------------------------------

```csharp
new LoaderLog();
new LoaderLog(); // случайно
```

*   два объекта;
*   два файла;
*   два Cleanup;
*   гонки состояний.

Со `static` это невозможно.

* * *

5\. Архитектурный критерий (ключевой)
-------------------------------------

> **Если объект логически глобален для сборки — он должен быть static.**

Loader:

*   один;
*   глобальный;
*   без сценариев подмены.

* * *

6\. Корректная формулировка
---------------------------

> Instance живёт **не надёжнее**,  
> а **менее детерминированно**.

* * *

Итог
----

**Для loader’а:**

*   `static` — **правильный выбор**
*   `instance` — усложнение без выигрыша
*   надёжность не увеличивается
*   рисков становится больше

Если когда-нибудь логер понадобится **вне loader’а** —  
тогда это будет **другой класс**, в другой сборке, с другой архитектурой.

## Prompt:
Можно ли в логер передать product из лоадера?

## Response:
Коротко: **можно, но это хуже**, и вот почему.

* * *

Технически — да, можно
----------------------

Простейший вариант:

```csharp
LoaderLog.Init(product: "SpecSPDS");
```

И внутри:

```csharp
public static void Init(string product)
{
    _product = product;
    ...
}
```

Это **работоспособно**.

* * *

Почему архитектурно это слабее
------------------------------

### 1\. Дублирование источника истины

*   `AssemblyProduct` уже существует;
*   передаваемая строка — вторичный источник;
*   возможна рассинхронизация:
    *   атрибут = `SpecSPDS`
    *   строка = `SpecSPDS.Loader`

* * *

### 2\. Связь `EntryPoint → Logger`

Loader начинает:

*   **знать**, как логер устроен;
*   **отвечать** за его конфигурацию.

Для loader’а это лишняя ответственность.

* * *

### 3\. Ухудшение сопровождаемости

Через полгода:

*   появится ещё один вызов `Init()`;
*   кто-то передаст другое значение;
*   лог «разъедется» по каталогам.

* * *

Когда передавать `product` оправдано
------------------------------------

**Только если выполняется хотя бы одно:**

*   логер — часть Core;
*   логер используется разными сборками;
*   продукт не совпадает с `AssemblyProduct`;
*   логер тестируется отдельно.

Это **не твой случай**.

* * *

Рекомендованный вариант (ещё раз)
---------------------------------

```csharp
var product =
    typeof(EntryPoint).Assembly
        .GetCustomAttribute<AssemblyProductAttribute>()
        ?.Product;
```

И использовать его **внутри логера**, а не снаружи.

* * *

Итоговое правило
----------------

> **Если логер обслуживает одну сборку —  
> он сам читает метаданные этой сборки.**

Передача `product` извне:

*   допустима технически;
*   не добавляет надёжности;
*   увеличивает связность.

В твоей архитектуре — **не стоит**.



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)