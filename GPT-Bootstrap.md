# Bootstrap

**User:** dRz  
**Created:** 1/15/2026 22:29:39  
**Updated:** 1/18/2026 14:02:42  
**Exported:** 1/19/2026 6:45:51  
**Link:** [https://chatgpt.com/g/g-p-696bc645681c8191b062ee0233ef0e6c/c/69693f7a-fe20-832b-a81b-3dacf5775ffd](https://chatgpt.com/g/g-p-696bc645681c8191b062ee0233ef0e6c/c/69693f7a-fe20-832b-a81b-3dacf5775ffd)  

## Prompt:
NanoCad
Класс инициализации nlog  в init или может лучше отдельный метод?
Загрузка nlog.config
Задать пути к логам appdata/addonName/logs

## Response:
Ниже — практичная схема для **nanoCAD-плагина** без избыточной архитектуры.

* * *

1\. Где инициализировать NLog
-----------------------------

### Рекомендация

**Отдельный статический класс + явный метод `Initialize()`**, вызываемый из `Init()` плагина.

**Почему не прямо в `Init()`**

*   `Init()` должен быть минимальным
*   логгер часто нужен **до** основной инициализации (ошибки конфигурации, пути, версии)
*   удобно переиспользовать в тестах и других хостах

* * *

2\. Структура
-------------

```text
Addon
 ├─ Logging
 │   └─ LogBootstrapper.cs
 ├─ Init.cs   (IExtensionApplication / CommandClass)
 └─ nlog.config (в ресурсах или рядом со сборкой)
```

* * *

3\. Пример класса инициализации
-------------------------------

```csharp
using NLog;
using NLog.Config;
using NLog.Targets;
using System;
using System.IO;

public static class LogBootstrapper
{
    public static string LogRoot { get; private set; }

    public static void Initialize(string addonName)
    {
        LogRoot = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData),
            addonName,
            "logs");

        Directory.CreateDirectory(LogRoot);

        // Переменные NLog (до загрузки конфига!)
        LogManager.Configuration = new LoggingConfiguration();
        LogManager.Configuration.Variables["logDir"] = LogRoot;

        LoadConfig();
    }

    private static void LoadConfig()
    {
        var configPath = Path.Combine(
            AppDomain.CurrentDomain.BaseDirectory,
            "nlog.config");

        if (!File.Exists(configPath))
            throw new FileNotFoundException("nlog.config not found", configPath);

        LogManager.Configuration = new XmlLoggingConfiguration(configPath);
    }
}
```

* * *

4\. Вызов из nanoCAD `Init()`
-----------------------------

```csharp
public class PluginInit : IExtensionApplication
{
    public void Initialize()
    {
        LogBootstrapper.Initialize("MyNanoCadAddon");

        var log = LogManager.GetCurrentClassLogger();
        log.Info("Addon initialized");
    }

    public void Terminate()
    {
        LogManager.Shutdown();
    }
}
```

* * *

5\. `nlog.config` с путём в AppData
-----------------------------------

```xml
<nlog>
  <variable name="logDir" value="${basedir}/logs"/>

  <targets>
    <target xsi:type="File"
            name="file"
            fileName="${var:logDir}/${shortdate}.log"
            layout="${longdate}|${level}|${logger}|${message} ${exception:format=ToString}" />
  </targets>

  <rules>
    <logger name="*" minlevel="Info" writeTo="file" />
  </rules>
</nlog>
```

> `${var:logDir}` будет переопределён из кода **до** загрузки XML.

* * *

6\. Альтернатива: конфиг полностью из кода (редко нужно)
--------------------------------------------------------

Используется, если:

*   плагин поставляется без `nlog.config`
*   нужна динамическая сборка targets

В nanoCAD обычно **избыточно**.

* * *

7\. Частые ошибки
-----------------

| Ошибка | Последствие |
| --- | --- |
| Задание переменных после загрузки `nlog.config` | Путь не применяется |
| Инициализация в каждом Command | Дублирование targets |
| Отсутствие `Shutdown()` | Потеря логов при async |
| Логи в `Program Files` | Нет прав записи |

* * *

Итог
----

**Оптимальный вариант для nanoCAD**

*   ✔ отдельный `LogBootstrapper`
*   ✔ явный `Initialize()` из `Init()`
*   ✔ путь: `%AppData%\<Addon>\logs`
*   ✔ переменные задать **до** загрузки `nlog.config`

Если нужно — покажу вариант:

*   под nanoCAD 23 / 26
*   с async + fallback
*   с выводом ошибок в `Application.ShowNotification()`

## Prompt:
using System;
using System.IO;
using System.Xml.Serialization;

namespace dRz.SpecSPDS.Core.Settings
{
    public class AppSettings
    {
        /*static*/
        public AppSettings()
        {
            LoadSettings();

        }

        public ApplicationSettings Settings
        {
            get => _settings;
            set => _settings = value ?? new ApplicationSettings();
        }

        public ApplicationSettings DefaultSettings
        {
            get => new ApplicationSettings();
        }

        public void SaveSettings()
        {
            string folder = Path.GetDirectoryName(_configPath);
            if (!Directory.Exists(folder))
            {
                Directory.CreateDirectory(folder);
            }

            using (FileStream writer = new FileStream(_configPath, FileMode.Create, FileAccess.Write, FileShare.None))
            {
                _serializer.Serialize(writer, _settings);
            }

        }
        public void LoadSettings()

        {
            try
            {
                if (File.Exists(_configPath))
                {
                    using (FileStream stream = new FileStream(_configPath, FileMode.Open))
                    {
                        _settings = (ApplicationSettings)_serializer.Deserialize(stream);
                    }
                }
                else
                {
                    _settings = new ApplicationSettings();
                }

                SaveSettings();//если добавилось свойство
            }
            catch
            {
                _settings = new ApplicationSettings();
            }
        }

        public string ConfigPath => _configPath;

        private /*static*/ ApplicationSettings _settings;

        private static readonly XmlSerializer _serializer = new XmlSerializer(typeof(ApplicationSettings));

        private static readonly string _configPath = Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData),
                                                                  "SpecSPDS",
                                                                  "SpecSPDS.config");
    }
}
этот же путь используется для лога, как лучше сделать?

## Response:
Коротко: **разделить ответственность и пути**, но **иметь единый корень**.  
Использовать **один AppData-root**, от которого уже строятся _config_ и _logs_.

* * *

1\. Что сейчас не идеально
--------------------------

1.  **Config и логи в одном файле/каталоге**
    *   разные жизненные циклы
    *   разные политики очистки
2.  `SaveSettings()` вызывается в `LoadSettings()`
    *   побочный эффект при чтении
3.  Путь «зашит» в `AppSettings`
    *   трудно переиспользовать (NLog, кэш, temp)

* * *

2\. Рекомендуемая схема каталогов
---------------------------------

```text
%AppData%
 └─ SpecSPDS
     ├─ config
     │   └─ app.config
     └─ logs
         └─ 2026-01-15.log
```

**Принцип**

*   один корень → много подсистем
*   никакой логики путей в бизнес-классах

* * *

3\. Выделить единый `AppPaths`
------------------------------

```csharp
using System;
using System.IO;

namespace dRz.SpecSPDS.Core
{
    public static class AppPaths
    {
        public static string AppRoot =>
            Path.Combine(
                Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData),
                "SpecSPDS");

        public static string ConfigDir =>
            Path.Combine(AppRoot, "config");

        public static string LogDir =>
            Path.Combine(AppRoot, "logs");

        public static string ConfigFile =>
            Path.Combine(ConfigDir, "app.config");

        public static void Ensure()
        {
            Directory.CreateDirectory(ConfigDir);
            Directory.CreateDirectory(LogDir);
        }
    }
}
```

> `Ensure()` вызывается **один раз** при старте плагина.

* * *

4\. Обновлённый `AppSettings` (корректная ответственность)
----------------------------------------------------------

```csharp
using System.IO;
using System.Xml.Serialization;

namespace dRz.SpecSPDS.Core.Settings
{
    public sealed class AppSettings
    {
        private static readonly XmlSerializer _serializer =
            new XmlSerializer(typeof(ApplicationSettings));

        private ApplicationSettings _settings;

        public ApplicationSettings Settings =>
            _settings ??= new ApplicationSettings();

        public string ConfigPath => AppPaths.ConfigFile;

        public void Load()
        {
            if (!File.Exists(ConfigPath))
            {
                _settings = new ApplicationSettings();
                Save();
                return;
            }

            using var stream = File.OpenRead(ConfigPath);
            _settings = (ApplicationSettings)_serializer.Deserialize(stream);
        }

        public void Save()
        {
            Directory.CreateDirectory(Path.GetDirectoryName(ConfigPath)!);

            using var stream = File.Create(ConfigPath);
            _serializer.Serialize(stream, Settings);
        }
    }
}
```

### Что улучшилось

*   нет логики путей внутри класса
*   `Load()` **не имеет побочных эффектов**
*   `Save()` вызывается осознанно

* * *

5\. Использование того же пути в NLog
-------------------------------------

### Инициализация

```csharp
AppPaths.Ensure();

LogManager.Configuration.Variables["logDir"] = AppPaths.LogDir;
LogManager.Setup().LoadConfigurationFromFile("nlog.config");
```

### `nlog.config`

```xml
<variable name="logDir" value="${basedir}/logs"/>

<target xsi:type="File"
        fileName="${var:logDir}/${shortdate}.log" />
```

* * *

6\. Итоговая рекомендация
-------------------------

| Вопрос | Ответ |
| --- | --- |
| Один путь для всего? | ❌ нет |
| Один корень AppData? | ✔ да |
| Пути в `Settings`? | ❌ |
| Отдельный `AppPaths`? | ✔ |
| Использовать и для NLog? | ✔ |

* * *

Минимальное правило
-------------------

> **AppSettings — только данные**  
> **AppPaths — только пути**  
> **Init — только сборка системы**

Если нужно — покажу:

*   версию с `Lazy<AppSettings>`
*   потокобезопасный вариант
*   авто-миграцию старого `SpecSPDS.config` без логов

## Prompt:
Path.Combine(
                Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData),
                "SpecSPDS");
SpecSPDS заменить на Product из assembly
public static string ConfigFile =>
    Path.Combine(ConfigDir, "app.config");
app то же самое

## Response:
Решение корректное: **брать имя продукта из `Assembly`**, а не хардкодить строки. Ниже — практичный и устойчивый вариант.

* * *

1\. Имя продукта из assembly (правильный источник)
--------------------------------------------------

**Не** `Assembly.GetName().Name`  
**Да** → `AssemblyProductAttribute`

```csharp
using System.Reflection;

public static class AssemblyInfo
{
    public static string Product
    {
        get
        {
            var asm = Assembly.GetExecutingAssembly();
            return asm
                .GetCustomAttribute<AssemblyProductAttribute>()?.Product
                   ?? asm.GetName().Name!;
        }
    }
}
```

> `AssemblyProduct` стабилен между версиями и не содержит `.23.0`, `.26.0` и т.п.

* * *

2\. Универсальный `AppPaths`
----------------------------

```csharp
using System;
using System.IO;

namespace dRz.SpecSPDS.Core
{
    public static class AppPaths
    {
        private static string Product => AssemblyInfo.Product;

        public static string AppRoot =>
            Path.Combine(
                Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData),
                Product);

        public static string ConfigDir =>
            Path.Combine(AppRoot, "config");

        public static string LogDir =>
            Path.Combine(AppRoot, "logs");

        public static string ConfigFile =>
            Path.Combine(ConfigDir, $"{Product}.config");

        public static void Ensure()
        {
            Directory.CreateDirectory(ConfigDir);
            Directory.CreateDirectory(LogDir);
        }
    }
}
```

* * *

3\. Что указать в `.csproj`
---------------------------

```xml
<PropertyGroup>
  <Product>SpecSPDS</Product>
</PropertyGroup>
```

или (если уже есть)

```xml
<AssemblyProduct>SpecSPDS</AssemblyProduct>
```

* * *

4\. Почему **не** `Assembly.GetName().Name`
-------------------------------------------

| Причина | Комментарий |
| --- | --- |
| Версионность | `SpecSPDS.NCAD.26.0` |
| Переименование DLL | ломает пути |
| Тесты | другое имя сборки |

* * *

5\. Замена `app.config`
-----------------------

### Было

```csharp
Path.Combine(ConfigDir, "app.config")
```

### Стало

```csharp
Path.Combine(ConfigDir, $"{Product}.config")
```

✔ уникально  
✔ без конфликтов  
✔ согласуется с логами

* * *

6\. Если несколько плагинов одного продукта
-------------------------------------------

```csharp
Path.Combine(
    Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData),
    AssemblyInfo.Product,
    Assembly.GetExecutingAssembly().GetName().Name);
```

* * *

Итог
----

*   ✔ `Product` — из `AssemblyProduct`
*   ✔ единый корень `%AppData%\{Product}`
*   ✔ имя конфига = имя продукта
*   ❌ никаких строк `"SpecSPDS"` и `"app.config"` в коде

Если нужно — покажу вариант с `AssemblyCompany` или multi-product layout.

## Prompt:
этот  код мы выполняем из core, а product в основной сборке

## Response:
Это нормальная ситуация. **Core не должен зависеть от основной сборки**, но **данные о продукте можно передать или корректно определить**. Ниже — варианты по возрастанию архитектурной чистоты.

* * *

Вариант 1. Передать `Product` в Core при инициализации (**рекомендуется**)
--------------------------------------------------------------------------

### Идея

Core — библиотека.  
**Хост (nanoCAD-плагин)** знает, что он за продукт → он и сообщает это Core.

### Core

```csharp
public static class AppPaths
{
    private static string? _product;

    public static void Initialize(string product)
    {
        if (string.IsNullOrWhiteSpace(product))
            throw new ArgumentException(nameof(product));

        _product = product;
    }

    private static string Product =>
        _product ?? throw new InvalidOperationException("AppPaths not initialized");

    public static string AppRoot =>
        Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData),
            Product);

    public static string ConfigDir => Path.Combine(AppRoot, "config");
    public static string LogDir    => Path.Combine(AppRoot, "logs");
    public static string ConfigFile =>
        Path.Combine(ConfigDir, $"{Product}.config");
}
```

### Основная сборка (Init)

```csharp
var product =
    Assembly.GetExecutingAssembly()
            .GetCustomAttribute<AssemblyProductAttribute>()!
            .Product;

AppPaths.Initialize(product);
```

**Плюсы**

*   Core полностью независим
*   легко тестировать
*   нет reflection внутри Core

* * *

Вариант 2. Передать `Assembly` (допустимо)
------------------------------------------

### Core

```csharp
public static void Initialize(Assembly hostAssembly)
{
    var product =
        hostAssembly
            .GetCustomAttribute<AssemblyProductAttribute>()?.Product
        ?? hostAssembly.GetName().Name;

    _product = product;
}
```

### Хост

```csharp
AppPaths.Initialize(Assembly.GetExecutingAssembly());
```

**Минус**: Core знает про `Reflection`.

* * *

Вариант 3. `GetEntryAssembly()` (**не рекомендую для nanoCAD**)
---------------------------------------------------------------

```csharp
Assembly.GetEntryAssembly()
```

❌ в плагинах часто `null`  
❌ хост — nanoCAD.exe, а не ваш продукт

* * *

Вариант 4. Атрибут в Core (**плохая идея**)
-------------------------------------------

Дублировать `<Product>` в Core-проекте —  
❌ рассинхронизация  
❌ ошибки при переименовании

* * *

Минимально корректная архитектура
---------------------------------

```text
Host (nanoCAD)
 ├─ знает Product
 ├─ вызывает Core.Initialize(product)
 │
Core
 ├─ не знает про nanoCAD
 └─ использует переданное имя
```

* * *

Практический вывод
------------------

**Правильный ответ на ваш вопрос:**

> Код выполняется в Core, а Product в основной сборке  
> → **Product передаётся из основной сборки в Core при старте**

Это единственный вариант без скрытых зависимостей.

Если нужно — покажу:

*   потокобезопасную инициализацию
*   защиту от повторного вызова
*   DI-вариант без static

## Prompt:
 public class ApplicationSettings
 {
     public string ApplicationName { get; set; } = "SpecSPDS";

     /// <summary>
     /// Gets or sets the unique identifier. McUmarker
     /// </summary>
     /// <value>
     /// The unique identifier.
     /// </value>
     public string Guid { get; set; } = "00000001-0014-aaaa-aaaa-050b00000000";//McUmarker

     /// <summary> Имя маркера, можно только часть имени, регистр неважен </summary>
     public string MarkerName { get; set; } = "Спецификация";

     /// <summary>
     /// Собирать маркеры с флагом спецификации
     /// </summary>
     /// <value>
     ///   <c>true</c> Собирать только с флагом true (1); otherwise (0), <c>false</c>.
     /// </value>
     public bool IsSpec { get; set; } = true;

     /// <summary>
     /// Названия полей маркера
     /// </summary>
     /// <value>
     /// The name of the field.
     /// </value>
     public FieldNameSettings FieldNames { get; set; } = new FieldNameSettings();
 }
как передать product для ApplicationName

## Response:
Ключевой момент: **`ApplicationSettings` — это данные**, он **не должен сам узнавать Product**.  
`Product` передаётся **снаружи** при инициализации и используется как **default**, а не как жёсткое значение.

* * *

Правильная модель
-----------------

*   `ApplicationName` — **настройка**, сериализуемая в config
*   `Product` — **идентичность приложения**, приходит из host-сборки
*   связь: _при первом запуске_ `ApplicationName = Product`

* * *

1\. `ApplicationSettings` — без логики
--------------------------------------

```csharp
public class ApplicationSettings
{
    public string ApplicationName { get; set; } = string.Empty;

    public string Guid { get; set; } =
        "00000001-0014-aaaa-aaaa-050b00000000";

    public string MarkerName { get; set; } = "Спецификация";

    public bool IsSpec { get; set; } = true;

    public FieldNameSettings FieldNames { get; set; } =
        new FieldNameSettings();
}
```

❌ никаких `"SpecSPDS"`  
❌ никакого `Assembly`

* * *

2\. Передача `Product` при старте (host → core)
-----------------------------------------------

### Init в основной сборке

```csharp
var product =
    Assembly.GetExecutingAssembly()
            .GetCustomAttribute<AssemblyProductAttribute>()!
            .Product;

CoreBootstrapper.Initialize(product);
```

* * *

3\. `CoreBootstrapper` (одно место инициализации)
-------------------------------------------------

```csharp
public static class CoreBootstrapper
{
    public static void Initialize(string product)
    {
        AppPaths.Initialize(product);

        var settings = new AppSettings();
        settings.Load();

        ApplyProduct(settings.Settings, product);

        settings.Save();
    }

    private static void ApplyProduct(
        ApplicationSettings settings,
        string product)
    {
        // только если ещё не задано пользователем
        if (string.IsNullOrWhiteSpace(settings.ApplicationName))
        {
            settings.ApplicationName = product;
        }
    }
}
```

* * *

4\. Почему именно так
---------------------

| Вопрос | Ответ |
| --- | --- |
| Почему не в конструкторе `ApplicationSettings` | Побочный эффект + сериализация |
| Почему не static | Тестируемость |
| Почему не всегда перезаписывать | Пользователь мог изменить |
| Почему не тянуть `Assembly` | Core не знает про host |

* * *

5\. Поведение по сценариям
--------------------------

| Сценарий | ApplicationName |
| --- | --- |
| Первый запуск | `Product` из assembly |
| Обновление | сохранённое значение |
| Переименование продукта | остаётся старое (осознанно) |
| Сброс конфига | снова подставится `Product` |

* * *

Минимальное правило
-------------------

> **Product → передаётся**  
> **Settings → хранятся**  
> **Bootstrapper → связывает**

Если нужно — покажу вариант:

*   с миграцией имени продукта
*   с защитой от разных GUID
*   с поддержкой нескольких хостов nanoCAD

## Prompt:
Как сбросить settings на default?

## Response:
Ниже — **чёткая и безопасная схема сброса настроек** без скрытых эффектов.

* * *

1\. Что считать “default”
-------------------------

**Default = новое состояние `ApplicationSettings`**,  
плюс обязательные значения, приходящие от host (`Product`, `Guid` и т.п.).

> Default **не** = “как в файле после первого запуска”.

* * *

2\. Базовый способ (рекомендуемый)
----------------------------------

### В `AppSettings`

```csharp
public void ResetToDefault(string product)
{
    _settings = new ApplicationSettings
    {
        ApplicationName = product
    };

    Save();
}
```

### Использование

```csharp
settings.ResetToDefault(product);
```

**Свойства**

*   гарантированно чистое состояние
*   файл сразу пересоздаётся
*   логика в одном месте

* * *

3\. Полный сброс (включая файл)
-------------------------------

Если нужно **удалить файл целиком**:

```csharp
public void ResetToDefault(string product)
{
    if (File.Exists(ConfigPath))
        File.Delete(ConfigPath);

    _settings = new ApplicationSettings
    {
        ApplicationName = product
    };

    Save();
}
```

Использовать, если:

*   менялась схема XML
*   есть битые значения
*   нужно «как с нуля»

* * *

4\. Через `DefaultSettings` (если нужен шаблон)
-----------------------------------------------

```csharp
public ApplicationSettings CreateDefault(string product)
{
    var s = new ApplicationSettings
    {
        ApplicationName = product
    };

    return s;
}
```

```csharp
_settings = CreateDefault(product);
Save();
```

* * *

5\. Почему **не** так
---------------------

### ❌ Обнулять по свойствам

```csharp
settings.MarkerName = "Спецификация";
settings.IsSpec = true;
```

— легко забыть новое поле.

### ❌ `new ApplicationSettings()` без product

— потеря идентичности приложения.

### ❌ В конструкторе `ApplicationSettings`

— невозможно контролировать момент сброса.

* * *

6\. Где вызывать сброс
----------------------

| Сценарий | Место |
| --- | --- |
| Кнопка «Сбросить» | UI / Command |
| Ошибка десериализации | `catch` в `Load()` |
| Миграция версии | Bootstrapper |

* * *

7\. Минимальный контракт
------------------------

```csharp
ResetToDefault(product)
```

> **Всегда передавать `product` извне**  
> Core сам его не вычисляет.

* * *

Итог
----

**Правильный сброс**:

*   создаёт новый `ApplicationSettings`
*   подставляет `Product`
*   пересохраняет файл

Если нужно — покажу:

*   reset без сохранения
*   reset с backup старого конфига
*   reset по версии схемы

## Prompt:
public static class AppPaths
Может product лучше в этом классе сделать публичным свойством?
Чтобы не передавать в ApplicationSettings?

## Response:
Коротко: **нет, не лучше**.  
Публичный `Product` в `AppPaths` — это **скрытая глобальная зависимость**.

Ниже — аргументация и корректная альтернатива.

* * *

Почему **не стоит** делать `AppPaths.Product` публичным
-------------------------------------------------------

### 1\. Неявная связь

```csharp
settings.ApplicationName = AppPaths.Product;
```

*   `ApplicationSettings` начинает **зависеть от инфраструктуры**
*   невозможно понять, откуда пришло значение
*   порядок инициализации становится критичным

* * *

### 2\. Проблемы тестирования

```csharp
AppPaths.Initialize("SpecSPDS");
```

обязателен **в каждом тесте**, даже если тестируешь настройки.

* * *

### 3\. Нарушение слоёв

```text
Settings (data)
 ↑
Infrastructure (paths)
```

Это обратная зависимость. Core «течёт» вверх.

* * *

### 4\. Сложная эволюция

Сегодня `Product` = строка  
Завтра:

*   multi-product
*   разные host’ы
*   профиль пользователя

С public static всё это ломается.

* * *

Когда публичное свойство допустимо
----------------------------------

Только если:

*   это **чисто инфраструктурная информация**
*   используется **только инфраструктурой**
*   не влияет на бизнес-логику

`Product` этому **не соответствует** — это идентичность приложения.

* * *

Правильная модель (чётко разделённая)
-------------------------------------

### 1\. `AppPaths` — ТОЛЬКО пути

```csharp
public static class AppPaths
{
    private static string? _product;

    public static void Initialize(string product)
    {
        _product = product;
    }

    internal static string Product =>
        _product ?? throw new InvalidOperationException();
}
```

> `internal`, не `public`

* * *

### 2\. `CoreBootstrapper` — связывает

```csharp
settings.ApplyDefaults(product);
```

* * *

### 3\. `ApplicationSettings` — ничего не знает про пути

```csharp
public void ApplyDefaults(string product)
{
    if (string.IsNullOrWhiteSpace(ApplicationName))
        ApplicationName = product;
}
```

* * *

Если очень хочется избежать передачи параметра
----------------------------------------------

### Компромиссный вариант (хуже, но допустим)

```csharp
public interface IProductInfo
{
    string Product { get; }
}
```

```csharp
public static class AppEnvironment
{
    public static IProductInfo ProductInfo { get; set; }
}
```

Но это уже **ручной DI**. Сложнее, чем передать строку.

* * *

Итог (жёстко)
-------------

*   ❌ `public static AppPaths.Product`
*   ✔ `product` передаётся явно
*   ✔ связывание в одном месте (`Bootstrapper`)
*   ✔ Core остаётся предсказуемым

> Если убрать один параметр — появятся **10 неявных зависимостей**.

Если нужно — покажу DI-вариант или схему для нескольких плагинов одного Core.

## Prompt:
связывание в одном месте (Bootstrapper)
В нем задаем пути и получаем настройки?
Или пути получаем независимо при инициализации?

## Response:
Короткий ответ: **да, в одном месте**, и **строго в правильном порядке**.  
`Bootstrapper` — это **точка сборки среды выполнения**.

* * *

Роль `Bootstrapper`
-------------------

`Bootstrapper` **не содержит логики**, он:

1.  принимает данные от host
2.  инициализирует инфраструктуру
3.  связывает инфраструктуру и данные

* * *

Правильный порядок инициализации
--------------------------------

```text
Host (nanoCAD)
   ↓
Bootstrapper.Initialize(product)
   ↓
AppPaths.Initialize(product)
   ↓
LogBootstrapper.Initialize(AppPaths.LogDir)
   ↓
AppSettings.Load()
   ↓
ApplyDefaults(product)
```

* * *

Что именно делает `Bootstrapper`
--------------------------------

### ✔ Делает

*   инициализирует `AppPaths`
*   гарантирует существование каталогов
*   загружает настройки
*   применяет значения по умолчанию (Product и т.п.)
*   решает: сохранять или нет

### ❌ Не делает

*   не хранит состояние
*   не предоставляет глобальный доступ
*   не используется после старта

* * *

Пример `Bootstrapper`
---------------------

```csharp
public static class CoreBootstrapper
{
    public static AppSettings Settings { get; private set; }

    public static void Initialize(string product)
    {
        AppPaths.Initialize(product);
        AppPaths.Ensure();

        LogBootstrapper.Initialize(AppPaths.LogDir);

        Settings = new AppSettings();
        Settings.Load();

        ApplyDefaults(Settings.Settings, product);

        Settings.Save();
    }

    private static void ApplyDefaults(
        ApplicationSettings settings,
        string product)
    {
        if (string.IsNullOrWhiteSpace(settings.ApplicationName))
            settings.ApplicationName = product;
    }
}
```

* * *

Почему **не** получать пути «независимо»
----------------------------------------

### ❌ Плохо

```csharp
var path = AppPaths.LogDir;
```

без `Initialize()` → неявная ошибка

### ✔ Хорошо

```csharp
Bootstrapper.Initialize(product);
```

*   один вход
*   один порядок
*   один контракт

* * *

Если разделять инициализацию
----------------------------

Допустимо **только** так:

```text
Init()
 ├─ AppPaths.Initialize(product)
 ├─ LogBootstrapper.Initialize()
 └─ CoreBootstrapper.InitializeSettings(product)
```

Но это хуже:

*   выше риск нарушения порядка
*   больше точек ответственности

* * *

Минимальное правило
-------------------

> **Все singletons и statics инициализируются в Bootstrapper**  
> **После — только используются**

* * *

Итог
----

*   ✔ Пути и настройки инициализируются **в одном Bootstrapper**
*   ✔ Пути получаются **после** `AppPaths.Initialize`
*   ❌ Никаких «самоинициализаций» внутри классов

Если нужно — могу нарисовать минимальную диаграмму зависимостей или показать вариант без static.

## Prompt:
Как использовать Settings?

## Response:
Ниже — **чёткая и рабочая модель использования `Settings`** без расползания зависимостей.

* * *

1\. Единственная точка жизни `Settings`
---------------------------------------

`Settings` **создаётся и загружается один раз** в `Bootstrapper`.

```csharp
CoreBootstrapper.Initialize(product);
```

После этого — **только чтение / осознанные изменения**.

* * *

2\. Доступ к настройкам
-----------------------

### Вариант A (простой, допустим)

```csharp
var settings = CoreBootstrapper.Settings.Settings;
```

Использовать:

*   в командах
*   в сервисах Core
*   в логике сбора данных

**Ограничение**: не вызывать до `Initialize`.

* * *

### Вариант B (лучше, но сложнее): интерфейс

```csharp
public interface IAppSettings
{
    ApplicationSettings Current { get; }
    void Save();
}
```

```csharp
public sealed class AppSettings : IAppSettings
{
    public ApplicationSettings Current => _settings;
}
```

```csharp
public static IAppSettings Settings => _settings;
```

* * *

3\. Чтение (основной сценарий)
------------------------------

```csharp
if (settings.IsSpec)
{
    CollectSpecMarkers(settings.MarkerName);
}
```

✔ без побочных эффектов  
✔ без сохранения

* * *

4\. Изменение настроек
----------------------

### Только через явный Save

```csharp
settings.MarkerName = "Спецификация (новая)";
CoreBootstrapper.Settings.Save();
```

> **Никогда не сохранять автоматически** при каждом изменении.

* * *

5\. Когда сохранять
-------------------

| Сценарий | Save |
| --- | --- |
| UI «ОК» | ✔ |
| UI «Применить» | ✔ |
| Каждая команда | ❌ |
| Чтение | ❌ |
| Initialize | ✔ (один раз) |

* * *

6\. Чего **не делать**
----------------------

### ❌ Создавать `new AppSettings()`

— получишь второй конфиг.

### ❌ Хранить `ApplicationSettings` в static

— потеря контроля сохранения.

### ❌ Менять `Settings` в середине инициализации

— трудно отлаживать.

* * *

7\. Минимальный контракт
------------------------

```csharp
var cfg = CoreBootstrapper.Settings.Settings;
```

> **Один источник правды**.

* * *

8\. Пример использования в команде nanoCAD
------------------------------------------

```csharp
[CommandMethod("SPEC_RUN")]
public void Run()
{
    var cfg = CoreBootstrapper.Settings.Settings;

    if (!cfg.IsSpec)
        return;

    RunSpecification(cfg);
}
```

* * *

Итог
----

*   ✔ `Settings` живёт в `Bootstrapper`
*   ✔ загружается один раз
*   ✔ читается везде
*   ✔ сохраняется явно

Если нужно — покажу:

*   thread-safe вариант
*   immutable snapshot
*   передачу в сервисы без static

## Prompt:
AppPaths.Initialize(product);
        AppPaths.Ensure();
Почему б не вызвать ensure из initialize?

## Response:
Короткий ответ: **можно**, но **по умолчанию лучше не делать**.  
Это вопрос **контракта и побочных эффектов**.

* * *

Почему `Ensure()` обычно **не вызывают** из `Initialize()`
----------------------------------------------------------

### 1\. `Initialize()` должен быть _чистым_

```csharp
AppPaths.Initialize(product);
```

Смысл:

*   зафиксировать **идентичность приложения**
*   подготовить вычисляемые значения

**Без IO.**  
Создание каталогов = побочный эффект.

* * *

### 2\. Не всегда нужны все каталоги

Примеры:

*   тесты
*   headless-режим
*   утилиты миграции
*   запуск без логирования

`Ensure()` создаёт **всё сразу**, даже если не используется.

* * *

### 3\. Контроль порядка

```text
Initialize → вычисление путей
Ensure     → решение "где и когда писать"
```

Например:

*   сначала изменить `LogDir`
*   потом создать каталог
*   потом инициализировать NLog

* * *

### 4\. Повторные вызовы

`Initialize()` вызывается **один раз**.  
`Ensure()` может вызываться:

*   условно
*   повторно
*   частично

Смешивание ломает эту модель.

* * *

Когда **можно** объединить
--------------------------

Если соблюдены все условия:

*   один host
*   всегда нужен диск
*   нет тестов без файловой системы

Тогда допустим упрощённый вариант:

```csharp
public static void Initialize(string product)
{
    _product = product;
    Ensure();
}
```

* * *

Компромиссный вариант (часто лучший)
------------------------------------

```csharp
public static void Initialize(string product, bool ensureDirectories)
{
    _product = product;

    if (ensureDirectories)
        Ensure();
}
```

Но это усложняет контракт.

* * *

Рекомендованная практика
------------------------

```csharp
// Bootstrapper
AppPaths.Initialize(product);
AppPaths.Ensure();

LogBootstrapper.Initialize(AppPaths.LogDir);
```

**Чётко читается**:

*   что инициализация
*   где IO
*   в каком порядке

* * *

Минимальное правило
-------------------

> `Initialize()` — **настройка**  
> `Ensure()` — **побочный эффект**

Смешивать можно, но только осознанно.

* * *

Итог
----

*   ❌ автоматически вызывать `Ensure()` из `Initialize()` — не универсально
*   ✔ держать `Ensure()` отдельным — безопаснее и тестируемее
*   ✔ вызывать оба из `Bootstrapper`

Если хочешь — покажу вариант с lazy-созданием каталогов или с логированием ошибок IO.

## Prompt:
CoreBootstrapper в сборке Core или адаптера nanoCad?

## Response:
Коротко: **`CoreBootstrapper` — в адаптере nanoCAD**, не в Core.

Ниже — строгое объяснение.

* * *

Принципиальное правило
----------------------

> **Core не знает, _где_ и _как_ он будет запущен**

nanoCAD — это **host**.  
Инициализация среды выполнения — ответственность host-адаптера.

* * *

Почему `CoreBootstrapper` **не** должен быть в Core
---------------------------------------------------

### 1\. Core становится зависим от среды

`CoreBootstrapper`:

*   знает про файловую систему
*   знает про NLog
*   знает про жизненный цикл nanoCAD

Это **инфраструктура**, а не бизнес-логика.

* * *

### 2\. Ограничение переиспользования Core

Завтра:

*   консольная утилита
*   unit-тест
*   другой CAD

С `CoreBootstrapper` в Core — всё тянется с собой.

* * *

### 3\. Чёткое разделение слоёв

```text
nanoCAD Adapter
 ├─ CoreBootstrapper   ← здесь
 │
 └─ Core
     ├─ Services
     ├─ Domain
     └─ Settings (POCO)
```

* * *

Что тогда остаётся в Core
-------------------------

✔ `ApplicationSettings`  
✔ `AppSettings` (как хранилище / сериализация)  
✔ сервисы и бизнес-логика  
✔ интерфейсы (если нужны)

❌ пути  
❌ логирование  
❌ знание о host

* * *

Как это выглядит на практике
----------------------------

### В адаптере nanoCAD

```csharp
public static class CoreBootstrapper
{
    public static AppSettings Settings { get; private set; }

    public static void Initialize()
    {
        var product = Assembly
            .GetExecutingAssembly()
            .GetCustomAttribute<AssemblyProductAttribute>()!
            .Product;

        AppPaths.Initialize(product);
        AppPaths.Ensure();

        LogBootstrapper.Initialize(AppPaths.LogDir);

        Settings = new AppSettings();
        Settings.Load();

        ApplyDefaults(Settings.Settings, product);
        Settings.Save();
    }
}
```

* * *

А если очень хочется в Core?
----------------------------

Только если переименовать и упростить:

```text
CoreInitializer
```

И он:

*   не знает про nanoCAD
*   принимает всё параметрами
*   не трогает IO

Но это уже **другой класс**.

* * *

Итог (жёстко)
-------------

| Вопрос | Ответ |
| --- | --- |
| Где `CoreBootstrapper` | **В адаптере nanoCAD** |
| Знает ли Core о host | ❌ |
| Кто управляет жизненным циклом | Host |
| Кто связывает всё вместе | Bootstrapper |

Если нужно — могу показать диаграмму зависимостей или минимальный шаблон адаптера под nanoCAD 23/26.

## Prompt:
CoreBootstrapper как вести отладку и тестировать вне адаптера?

## Response:
Ниже — **практичная схема**, как **отлаживать и тестировать Core вне nanoCAD**, не ломая архитектуру.

* * *

Ключевая идея
-------------

**CoreBootstrapper остаётся в адаптере**,  
но **вся логика инициализации выносится в переиспользуемый Core-класс**  
→ адаптер только _поставляет данные_.

* * *

1\. Разделить «оркестрацию» и «логику»
--------------------------------------

### В Core — нейтральный инициализатор

```csharp
public sealed class CoreRuntime
{
    public AppSettings Settings { get; }

    public CoreRuntime(
        AppSettings settings,
        string product)
    {
        Settings = settings;
        ApplyDefaults(settings.Settings, product);
    }

    private static void ApplyDefaults(
        ApplicationSettings s,
        string product)
    {
        if (string.IsNullOrWhiteSpace(s.ApplicationName))
            s.ApplicationName = product;
    }
}
```

✔ нет nanoCAD  
✔ нет файловых путей  
✔ тестируется обычным `new`

* * *

2\. В адаптере — только сборка среды
------------------------------------

```csharp
public static class CoreBootstrapper
{
    public static CoreRuntime Runtime { get; private set; }

    public static void Initialize()
    {
        var product = GetProductFromAssembly();

        AppPaths.Initialize(product);
        AppPaths.Ensure();

        LogBootstrapper.Initialize(AppPaths.LogDir);

        var settings = new AppSettings();
        settings.Load();

        Runtime = new CoreRuntime(settings, product);

        settings.Save();
    }
}
```

* * *

3\. Как тестировать Core **без адаптера**
-----------------------------------------

### Unit-тест

```csharp
[Test]
public void Default_application_name_is_product()
{
    var appSettings = new AppSettings
    {
        Settings = new ApplicationSettings()
    };

    var runtime = new CoreRuntime(appSettings, "SpecSPDS");

    Assert.AreEqual("SpecSPDS", appSettings.Settings.ApplicationName);
}
```

✔ без файлов  
✔ без nanoCAD  
✔ без NLog

* * *

4\. Как отлаживать Core вручную
-------------------------------

### Консольное приложение / TestHost

```csharp
static void Main()
{
    var settings = new AppSettings();
    settings.Load(); // локальный файл

    var runtime = new CoreRuntime(settings, "SpecSPDS.Debug");

    RunCoreLogic(runtime);
}
```

Используется:

*   для пошаговой отладки
*   для экспериментов с логикой
*   для проверки миграций

* * *

5\. Как тестировать с файлами (интеграционные тесты)
----------------------------------------------------

```csharp
[Test]
public void Settings_saved_to_disk()
{
    AppPaths.Initialize("SpecSPDS.Test");
    AppPaths.Ensure();

    var settings = new AppSettings();
    settings.Load();

    settings.Settings.MarkerName = "Test";
    settings.Save();

    Assert.IsTrue(File.Exists(AppPaths.ConfigFile));
}
```

> Это уже **integration test**, не unit.

* * *

6\. Что **не** тестировать вне адаптера
---------------------------------------

❌ nanoCAD API  
❌ `Application.ShowNotification`  
❌ жизненный цикл плагина

Это тестируется **только в host**.

* * *

Итоговая схема
--------------

```text
Tests / Console
 └─ CoreRuntime (Core)

nanoCAD Adapter
 └─ CoreBootstrapper
     └─ CoreRuntime
```

* * *

Короткий ответ на вопрос
------------------------

> **Как отлаживать и тестировать CoreBootstrapper вне адаптера?**

**Никак — и не нужно.**  
Тестируется **CoreRuntime**, а `Bootstrapper` остаётся тонким glue-кодом.

* * *

Если нужно — могу:

*   показать минимальный `TestHost`
*   оформить шаблон unit/integration тестов
*   предложить DI-вариант без static

## Prompt:
CoreBootstrapper логически это сервис инфраструктура или еще что-то?
Как назвать каталог с этим классом в, проекте?

## Response:
### Классификация

**`CoreBootstrapper` — это не сервис и не бизнес-логика.**  
Логически это **Composition Root / Startup / Runtime Wiring**.

Он:

*   создаёт объекты
*   связывает зависимости
*   определяет порядок инициализации
*   живёт ровно в одной точке приложения

После старта **не участвует в работе системы**.

* * *

К какой категории он относится
------------------------------

| Категория | Подходит | Почему |
| --- | --- | --- |
| Сервис | ❌ | не предоставляет функциональность |
| Инфраструктура | ⚠ условно | использует инфраструктуру, но сам не её часть |
| Bootstrap / Startup | ✔ | точка сборки |
| Composition Root | ✔ | термин из DI |

**Правильный ментальный образ:**

> _«Место, где приложение собирается»_

* * *

Где он должен лежать (проект)
-----------------------------

**В адаптере nanoCAD**, не в Core.

* * *

Как назвать каталог
-------------------

### Лучшие варианты (по убыванию)

1.  **`Bootstrap`**
    ```text
    Adapter.NanoCad
     └─ Bootstrap
         └─ CoreBootstrapper.cs
    ```
2.  **`Startup`**
    ```text
    Adapter.NanoCad
     └─ Startup
         └─ CoreBootstrapper.cs
    ```
3.  **`Composition`** (если DI)
    ```text
    Adapter.NanoCad
     └─ Composition
         └─ CoreBootstrapper.cs
    ```

* * *

### Допустимо, но хуже

*   `Initialization`
*   `Runtime`
*   `Setup`

* * *

### ❌ Плохие варианты

*   `Services`
*   `Infrastructure`
*   `Core`
*   `Utils`

> Эти имена вводят в заблуждение о роли класса.

* * *

Пример финальной структуры
--------------------------

```text
SpecSPDS.NanoCad
 ├─ Bootstrap
 │   ├─ CoreBootstrapper.cs
 │   └─ LogBootstrapper.cs
 │
 ├─ Commands
 ├─ UI
 └─ Adapter
```

```text
SpecSPDS.Core
 ├─ Domain
 ├─ Services
 ├─ Settings
 └─ Runtime   (CoreRuntime)
```

* * *

Короткое правило
----------------

> Если класс **создаёт и связывает**, а не **работает** —  
> он живёт в `Bootstrap / Startup`.

* * *

Если хочешь — могу:

*   предложить нейминг без слова _Bootstrap_
*   показать аналогию с ASP.NET `Program.cs`
*   разобрать, где заканчивается `Bootstrapper` и начинается Core

## Prompt:
GetProductFromAssembly()
Где этот метод?

## Response:
Это **не встроенный метод**.  
`GetProductFromAssembly()` — это **утилита адаптера**, которую ты должен определить сам.

Ниже — корректное и минимальное место и реализация.

* * *

Где он должен быть
------------------

**В адаптере nanoCAD**, рядом с `CoreBootstrapper`.

```text
SpecSPDS.NanoCad
 └─ Bootstrap
     ├─ CoreBootstrapper.cs
     └─ AssemblyInfoHelper.cs
```

* * *

Реализация (рекомендуемая)
--------------------------

```csharp
using System.Reflection;

internal static class AssemblyInfoHelper
{
    internal static string GetProductFromAssembly(Assembly assembly)
    {
        return assembly
            .GetCustomAttribute<AssemblyProductAttribute>()?.Product
            ?? assembly.GetName().Name!;
    }
}
```

* * *

Использование в `CoreBootstrapper`
----------------------------------

```csharp
public static void Initialize()
{
    var product = AssemblyInfoHelper
        .GetProductFromAssembly(Assembly.GetExecutingAssembly());

    AppPaths.Initialize(product);
    AppPaths.Ensure();

    LogBootstrapper.Initialize(AppPaths.LogDir);

    var settings = new AppSettings();
    settings.Load();

    Runtime = new CoreRuntime(settings, product);

    settings.Save();
}
```

* * *

Почему **не** прямо в `CoreBootstrapper`
----------------------------------------

```csharp
var product = Assembly.GetExecutingAssembly()...
```

Можно, но:

*   ухудшается читаемость
*   сложнее переиспользовать
*   труднее тестировать

`AssemblyInfoHelper` — **узконаправленная ответственность**.

* * *

Почему не в Core
----------------

*   `Assembly` — инфраструктура хоста
*   Core не должен знать, откуда берётся `Product`

* * *

Альтернатива (если без helper)
------------------------------

```csharp
private static string GetProduct()
{
    var asm = Assembly.GetExecutingAssembly();
    return asm
        .GetCustomAttribute<AssemblyProductAttribute>()?.Product
        ?? asm.GetName().Name!;
}
```

Допустимо, если проект маленький.

* * *

Итог
----

*   `GetProductFromAssembly` — **метод адаптера**
*   не часть .NET
*   не часть Core
*   отвечает только за чтение атрибутов assembly

Если нужно — могу показать вариант с `AssemblyCompany`, или как защититься от `null` в nanoCAD.

## Prompt:
LogBootstrapper.Initialize(AppPaths.LogDir)
Напиши класс полностью

## Response:
Ниже — **полная, минимальная и безопасная реализация `LogBootstrapper`** под nanoCAD / NLog.  
Без лишней магии, с явными точками расширения.

* * *

Назначение
----------

`LogBootstrapper`:

*   инициализирует NLog **один раз**
*   принимает путь логов извне
*   загружает `nlog.config`
*   не зависит от Core

* * *

Реализация `LogBootstrapper`
----------------------------

```csharp
using System;
using System.IO;
using NLog;
using NLog.Config;

namespace SpecSPDS.NanoCad.Bootstrap
{
    internal static class LogBootstrapper
    {
        private static bool _initialized;

        public static void Initialize(string logDirectory)
        {
            if (_initialized)
                return;

            if (string.IsNullOrWhiteSpace(logDirectory))
                throw new ArgumentException(nameof(logDirectory));

            Directory.CreateDirectory(logDirectory);

            // Переменные NLog должны быть заданы ДО загрузки XML
            var config = new LoggingConfiguration();
            config.Variables["logDir"] = logDirectory;

            LogManager.Configuration = config;

            LoadConfiguration();

            _initialized = true;
        }

        private static void LoadConfiguration()
        {
            var baseDir = AppDomain.CurrentDomain.BaseDirectory;
            var configPath = Path.Combine(baseDir, "nlog.config");

            if (!File.Exists(configPath))
                throw new FileNotFoundException(
                    "nlog.config not found",
                    configPath);

            LogManager.Configuration =
                new XmlLoggingConfiguration(configPath);
        }
    }
}
```

* * *

Пример `nlog.config`
--------------------

```xml
<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">

  <variable name="logDir" value="${basedir}/logs"/>

  <targets>
    <target xsi:type="File"
            name="file"
            fileName="${var:logDir}/${shortdate}.log"
            layout="${longdate}|${level}|${logger}|${message}${exception:format=ToString}" />
  </targets>

  <rules>
    <logger name="*" minlevel="Info" writeTo="file" />
  </rules>
</nlog>
```

> `${var:logDir}` будет переопределён из кода.

* * *

Почему именно так
-----------------

| Решение | Причина |
| --- | --- |
| Передача `logDirectory` | нет жёсткой привязки |
| `_initialized` | защита от повторных вызовов |
| Отдельный `LoadConfiguration()` | читаемость |
| Без `Assembly` | чистый адаптер |

* * *

Что можно добавить (опционально)
--------------------------------

### Fail-safe (если config битый)

```csharp
try { LoadConfiguration(); }
catch
{
    LogManager.Setup()
        .LoadConfiguration(cfg =>
        {
            var file = new NLog.Targets.FileTarget("fallback")
            {
                FileName = Path.Combine(logDirectory, "fallback.log")
            };
            cfg.AddRule(LogLevel.Info, LogLevel.Fatal, file);
        });
}
```

* * *

Минимальное правило использования
---------------------------------

```csharp
LogBootstrapper.Initialize(AppPaths.LogDir);
var log = LogManager.GetCurrentClassLogger();
```

* * *

Итог
----

*   ✔ один вход
*   ✔ один путь
*   ✔ никаких зависимостей от Core
*   ✔ безопасно для nanoCAD

Если нужно — покажу async-вариант или интеграцию с `Application.ShowNotification()`.

## Prompt:
Оформи как решение

## Response:
Ниже — **оформление как архитектурное решение** (solution outline), пригодное для README / ADR / внутренней документации.

* * *

Решение: Инициализация Core, путей, настроек и логирования в nanoCAD-адаптере
=============================================================================

Цель
----

Обеспечить:

*   единый и предсказуемый старт приложения
*   независимость Core от nanoCAD
*   корректную работу с AppData, настройками и NLog
*   возможность тестирования Core вне адаптера

* * *

Контекст и ограничения
----------------------

*   Core — переиспользуемая библиотека
*   nanoCAD — host (адаптер)
*   пути, логирование, assembly metadata — ответственность host
*   настройки должны быть сериализуемыми и управляемыми явно
*   отсутствие DI-контейнера (static допустимы, но ограниченно)

* * *

Архитектурные роли
------------------

### Core

*   бизнес-логика
*   POCO-настройки
*   runtime-логика без знания host

### Адаптер nanoCAD

*   чтение `AssemblyProduct`
*   работа с файловой системой
*   инициализация логирования
*   точка сборки приложения

* * *

Ключевые компоненты
-------------------

### 1\. `AppPaths` (Core / Infrastructure helper)

**Назначение:**  
Единый источник путей, вычисляемых от `Product`.

**Ответственность:**

*   хранит `Product`
*   вычисляет `AppRoot`, `ConfigDir`, `LogDir`
*   _не_ выполняет IO автоматически

```csharp
public static class AppPaths
{
    private static string? _product;

    public static void Initialize(string product)
    {
        _product = product;
    }

    public static string AppRoot =>
        Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData),
            _product!);

    public static string ConfigDir => Path.Combine(AppRoot, "config");
    public static string LogDir    => Path.Combine(AppRoot, "logs");
    public static string ConfigFile =>
        Path.Combine(ConfigDir, $"{_product}.config");

    public static void Ensure()
    {
        Directory.CreateDirectory(ConfigDir);
        Directory.CreateDirectory(LogDir);
    }
}
```

* * *

### 2\. `ApplicationSettings` (Core)

**Назначение:**  
Контейнер данных, сериализуемый в XML.

**Принципы:**

*   никаких зависимостей
*   никаких значений `Product` по умолчанию
*   никаких побочных эффектов

```csharp
public class ApplicationSettings
{
    public string ApplicationName { get; set; } = string.Empty;
    public string Guid { get; set; } = "...";
    public string MarkerName { get; set; } = "Спецификация";
    public bool IsSpec { get; set; } = true;
    public FieldNameSettings FieldNames { get; set; } = new();
}
```

* * *

### 3\. `AppSettings` (Core)

**Назначение:**  
Загрузка / сохранение настроек.

**Принципы:**

*   явные `Load()` и `Save()`
*   сброс через создание нового объекта

* * *

### 4\. `CoreRuntime` (Core)

**Назначение:**  
Связывает настройки и бизнес-логику без знания host.

```csharp
public sealed class CoreRuntime
{
    public AppSettings Settings { get; }

    public CoreRuntime(AppSettings settings, string product)
    {
        Settings = settings;

        if (string.IsNullOrWhiteSpace(settings.Settings.ApplicationName))
            settings.Settings.ApplicationName = product;
    }
}
```

✔ тестируется вне nanoCAD  
✔ не знает про пути и логирование

* * *

### 5\. `LogBootstrapper` (nanoCAD adapter)

**Назначение:**  
Инициализация NLog.

**Особенности:**

*   принимает путь логов извне
*   задаёт переменные **до** загрузки `nlog.config`
*   защищён от повторного вызова

(реализация — см. предыдущий ответ)

* * *

### 6\. `CoreBootstrapper` (nanoCAD adapter)

**Назначение:**  
**Composition Root** — точка сборки приложения.

**Роль:**

*   получить `Product` из assembly
*   инициализировать пути
*   создать каталоги
*   инициализировать логирование
*   загрузить настройки
*   создать `CoreRuntime`

```csharp
public static class CoreBootstrapper
{
    public static CoreRuntime Runtime { get; private set; }

    public static void Initialize()
    {
        var product = AssemblyInfoHelper
            .GetProductFromAssembly(Assembly.GetExecutingAssembly());

        AppPaths.Initialize(product);
        AppPaths.Ensure();

        LogBootstrapper.Initialize(AppPaths.LogDir);

        var settings = new AppSettings();
        settings.Load();

        Runtime = new CoreRuntime(settings, product);

        settings.Save();
    }
}
```

* * *

Структура проектов
------------------

```text
SpecSPDS.Core
 ├─ Domain
 ├─ Services
 ├─ Settings
 │   ├─ ApplicationSettings.cs
 │   └─ AppSettings.cs
 └─ Runtime
     └─ CoreRuntime.cs

SpecSPDS.NanoCad
 ├─ Bootstrap
 │   ├─ CoreBootstrapper.cs
 │   ├─ LogBootstrapper.cs
 │   └─ AssemblyInfoHelper.cs
 ├─ Commands
 └─ UI
```

* * *

Тестирование и отладка
----------------------

### Unit-тесты

*   `CoreRuntime`
*   `ApplicationSettings`
*   бизнес-логика

### Integration-тесты

*   `AppPaths` + `AppSettings` (с файловой системой)

### Отладка вне nanoCAD

*   console / test host
*   прямое создание `CoreRuntime`

* * *

Принятые решения (summary)
--------------------------

| Вопрос | Решение |
| --- | --- |
| Где Bootstrapper | В адаптере nanoCAD |
| Как передаётся Product | Из host → параметром |
| Пути и IO | Через `AppPaths` |
| Логирование | Отдельный `LogBootstrapper` |
| Core знает про nanoCAD | ❌ |
| Settings автосохраняются | ❌ |

* * *

Итог
----

Это решение:

*   чётко разделяет ответственность
*   масштабируется
*   удобно тестируется
*   соответствует практике Composition Root

Если нужно — могу оформить это как **ADR**, **README.md** или **диаграмму зависимостей**.

## Prompt:
AppSettings (Core)
Напиши полный класс

## Response:
Ниже — **полный, законченный и корректный класс `AppSettings` для Core**, согласованный с предыдущей архитектурой.

*   без зависимостей от nanoCAD
*   без скрытых побочных эффектов
*   с явным жизненным циклом
*   готов к тестированию

* * *

`AppSettings` (Core)
--------------------

```csharp
using System;
using System.IO;
using System.Xml.Serialization;

namespace SpecSPDS.Core.Settings
{
    /// <summary>
    /// Отвечает за загрузку и сохранение ApplicationSettings.
    /// Не знает о host, логировании и жизненном цикле.
    /// </summary>
    public sealed class AppSettings
    {
        private static readonly XmlSerializer Serializer =
            new XmlSerializer(typeof(ApplicationSettings));

        private ApplicationSettings? _settings;

        /// <summary>
        /// Текущие настройки приложения.
        /// Доступны после Load().
        /// </summary>
        public ApplicationSettings Settings =>
            _settings ?? throw new InvalidOperationException(
                "Settings not loaded. Call Load() first.");

        /// <summary>
        /// Загружает настройки из файла или создаёт default.
        /// </summary>
        public void Load()
        {
            var path = AppPaths.ConfigFile;

            if (!File.Exists(path))
            {
                _settings = new ApplicationSettings();
                return;
            }

            try
            {
                using var stream = File.OpenRead(path);
                _settings = (ApplicationSettings)
                    Serializer.Deserialize(stream)!;
            }
            catch
            {
                // Повреждённый конфиг — безопасный fallback
                _settings = new ApplicationSettings();
            }
        }

        /// <summary>
        /// Сохраняет текущие настройки.
        /// </summary>
        public void Save()
        {
            if (_settings == null)
                throw new InvalidOperationException(
                    "Settings not loaded. Call Load() first.");

            var path = AppPaths.ConfigFile;
            var dir = Path.GetDirectoryName(path)!;

            Directory.CreateDirectory(dir);

            using var stream = File.Create(path);
            Serializer.Serialize(stream, _settings);
        }

        /// <summary>
        /// Сброс настроек к значениям по умолчанию.
        /// Product подставляется снаружи.
        /// </summary>
        public void ResetToDefault(string product)
        {
            _settings = new ApplicationSettings
            {
                ApplicationName = product
            };

            Save();
        }
    }
}
```

* * *

Ключевые свойства класса
------------------------

### ✔ Что он делает

*   читает / пишет XML
*   гарантирует валидное состояние
*   умеет сбрасываться в default

### ❌ Чего он не делает

*   не знает, что такое nanoCAD
*   не инициализирует пути
*   не читает assembly
*   не пишет логи

* * *

Контракт использования
----------------------

```csharp
var settings = new AppSettings();
settings.Load();

var cfg = settings.Settings;

cfg.MarkerName = "Спецификация";
settings.Save();
```

* * *

Почему так, а не иначе
----------------------

| Решение | Причина |
| --- | --- |
| `Settings` через property | защита от использования до Load |
| Нет автосохранения | контроль жизненного цикла |
| `ResetToDefault(product)` | нет скрытых зависимостей |
| `catch` без проброса | приложение должно стартовать |

* * *

Где лежит
---------

```text
SpecSPDS.Core
 └─ Settings
     ├─ AppSettings.cs
     └─ ApplicationSettings.cs
```

* * *

Итог
----

Этот `AppSettings`:

*   согласуется с `CoreRuntime`
*   работает в nanoCAD и вне его
*   легко тестируется
*   не создаёт архитектурных долгов

Если нужно — могу:

*   добавить версионирование схемы
*   показать async-вариант
*   оформить unit-тесты

## Prompt:
AppPaths.ConfigFile
Как он его получил?

## Response:
Коротко: **`AppPaths.ConfigFile` вычисляется, а не «получается»**.  
Он становится доступным **только после инициализации `AppPaths`**.

Ниже — разбор по шагам, без неявной магии.

* * *

1\. Откуда берётся `ConfigFile`
-------------------------------

```csharp
public static string ConfigFile =>
    Path.Combine(ConfigDir, $"{_product}.config");
```

Он зависит от:

*   `_product`
*   `ConfigDir`
*   `AppRoot`

Все три — **производные**.

* * *

2\. Ключевой момент: `Initialize(product)`
------------------------------------------

```csharp
AppPaths.Initialize(product);
```

Это **обязательный шаг**, который:

*   сохраняет `product` во внутреннее поле
*   делает возможным вычисление всех путей

Без этого шага:

```csharp
AppPaths.ConfigFile // ❌ InvalidOperation / NullReference
```

и это **правильно** — порядок нарушен.

* * *

3\. Полный жизненный цикл
-------------------------

```text
Host (nanoCAD)
   ↓
Assembly → Product
   ↓
AppPaths.Initialize(product)
   ↓
AppPaths.ConfigDir / LogDir / ConfigFile
```

* * *

4\. Минимальная реализация `AppPaths` (корректная)
--------------------------------------------------

```csharp
public static class AppPaths
{
    private static string? _product;

    public static void Initialize(string product)
    {
        if (string.IsNullOrWhiteSpace(product))
            throw new ArgumentException(nameof(product));

        _product = product;
    }

    private static string Product =>
        _product ?? throw new InvalidOperationException(
            "AppPaths not initialized");

    public static string AppRoot =>
        Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData),
            Product);

    public static string ConfigDir =>
        Path.Combine(AppRoot, "config");

    public static string ConfigFile =>
        Path.Combine(ConfigDir, $"{Product}.config");
}
```

* * *

5\. Кто и когда вызывает `Initialize`
-------------------------------------

**Только `CoreBootstrapper`**, один раз:

```csharp
AppPaths.Initialize(product);
```

Это и есть ответ на «как он его получил».

* * *

6\. Почему `AppSettings` не передаёт путь сам
---------------------------------------------

```csharp
new AppSettings(path)
```

❌ дублирование  
❌ нарушение единого источника правды  
❌ сложнее миграции

* * *

7\. Минимальное правило
-----------------------

> **Любой код, использующий `AppPaths.*`, обязан гарантировать,  
> что `Initialize()` уже был вызван.**

В проекте это делает **Bootstrapper**.

* * *

Итог
----

*   `ConfigFile` **не хранится**, а **вычисляется**
*   источник данных — `Product`
*   `Product` задаётся **из host**
*   порядок инициализации — критичен и контролируем

Если нужно — могу показать вариант с защитой от повторной инициализации или с lazy-путями.

## Prompt:
AppSettings откуда получает путь?
Он видит свойства в другой сборке о которой не знает?

## Response:
Короткий ответ:  
**`AppSettings` сам путь не «получает» и не «ищет»**.  
Он **использует инфраструктуру**, которая уже инициализирована ранее.

Длинный и правильный ответ — ниже.

* * *

1\. Важное разграничение ролей
------------------------------

### ❌ Неправильное ожидание

> AppSettings должен знать, откуда взять путь

### ✅ Правильная модель

> AppSettings **знает, ГДЕ взять путь**, но **не знает, КТО его задал**

* * *

2\. Почему AppSettings «видит» AppPaths
---------------------------------------

> **Он не видит другую сборку — он видит ссылку**

Если:

*   `AppSettings` находится в `Core`
*   `AppPaths` находится в `Core`

то **никакой зависимости от адаптера нет**.

```text
Adapter (nanoCAD)
   ↓ reference
Core
 ├─ AppPaths
 ├─ AppSettings
 └─ CoreBootstrapper
```

`Core` — единый уровень инфраструктуры.

* * *

3\. Как AppSettings получает путь фактически
--------------------------------------------

Пример корректной реализации:

```csharp
public sealed class AppSettings
{
    private readonly string _configPath;

    public AppSettings()
    {
        _configPath = AppPaths.ConfigFile;
        Load();
    }
}
```

**Что здесь важно:**

*   `AppSettings` не вычисляет путь
*   `AppSettings` не принимает `product`
*   `AppSettings` не знает про nanoCAD
*   он просто читает **уже инициализированный** `AppPaths`

* * *

4\. Где происходит связывание
-----------------------------

**Только в одном месте**:

```csharp
public static class CoreBootstrapper
{
    public static void Initialize(string product)
    {
        AppPaths.Initialize(product);
        AppPaths.Ensure();

        LogBootstrapper.Initialize(AppPaths.LogDir);
    }
}
```

Это:

*   точка входа
*   композиционный корень
*   место связывания

* * *

5\. Что будет, если порядок нарушен
-----------------------------------

```csharp
new AppSettings(); // ❌
AppPaths.Initialize(product);
```

Результат:

```text
InvalidOperationException: AppPaths not initialized
```

И это **правильное поведение**, а не ошибка дизайна.

* * *

6\. Почему AppSettings НЕ должен получать путь через конструктор
----------------------------------------------------------------

```csharp
new AppSettings(AppPaths.ConfigFile); // ❌
```

Проблемы:

*   дублирование инициализации
*   невозможно централизованно поменять структуру путей
*   ломается тестируемость инфраструктуры

* * *

7\. Как это выглядит логически
------------------------------

```text
Adapter (host)
   ↓
CoreBootstrapper.Initialize(product)
   ├─ AppPaths.Initialize(product)
   ├─ AppPaths.Ensure()
   └─ LogBootstrapper.Initialize(...)
          ↓
       AppSettings.Load()
```

* * *

8\. Ответ на прямой вопрос
--------------------------

> **Он видит свойства в другой сборке о которой не знает?**

**Нет.**

*   `AppSettings` знает только `Core`
*   `Core` знает про `AppPaths`
*   `product` приходит **один раз** сверху
*   дальше используется **через инфраструктуру**

* * *

Короткое правило
----------------

> **Настройки не инициализируют окружение.  
> Окружение инициализирует настройки.**

Если нужно — покажу схему для юнит-тестов Core без nanoCAD.

## Prompt:
AppPaths.Initialize(product) в адаптере?

## Response:
**Да.**  
`AppPaths.Initialize(product)` **должен вызываться в адаптере (nanoCAD)** — и только там.

Ниже — чёткое обоснование.

* * *

1\. Почему именно в адаптере
----------------------------

### Адаптер знает:

*   host-приложение (nanoCAD)
*   реальную сборку загрузки
*   `Product / AddonName / Version`

### Core **не знает**:

*   где он загружен
*   под каким именем
*   кто его хостит

Следовательно:

> **Всё, что зависит от окружения — задаётся в адаптере**

`product` — это часть окружения.

* * *

2\. Правильная схема инициализации
----------------------------------

```text
nanoCAD
  └─ Adapter
       └─ CoreBootstrapper.Initialize(product)
              ├─ AppPaths.Initialize(product)
              ├─ AppPaths.Ensure()
              ├─ LogBootstrapper.Initialize(...)
              └─ AppSettings.Load()
```

Адаптер — **точка входа**.

* * *

3\. Где физически лежит код
---------------------------

### В адаптере (nanoCAD):

```csharp
[CommandMethod("SpecSPDS_Init")]
public void Init()
{
    var product = ProductResolver.FromAssembly(typeof(Init).Assembly);
    CoreBootstrapper.Initialize(product);
}
```

* * *

### В Core:

```csharp
public static class CoreBootstrapper
{
    public static void Initialize(string product)
    {
        AppPaths.Initialize(product);
        AppPaths.Ensure();

        LogBootstrapper.Initialize(AppPaths.LogDir);
        AppSettings.Initialize();
    }
}
```

* * *

4\. Почему нельзя вызывать `AppPaths.Initialize` в Core напрямую
----------------------------------------------------------------

```csharp
// ❌ ПЛОХО
public static void Initialize()
{
    AppPaths.Initialize("SpecSPDS");
}
```

Проблемы:

*   жёсткая привязка к продукту
*   невозможно переиспользовать Core
*   нельзя тестировать Core вне nanoCAD
*   нарушается граница ответственности

* * *

5\. Можно ли сделать Initialize в Core без параметров?
------------------------------------------------------

**Нет**, если:

*   продукт определяется окружением
*   Core используется разными адаптерами
*   возможна загрузка под разными именами

* * *

6\. Минимальное правило
-----------------------

> **Адаптер передаёт контекст.  
> Core его использует, но не определяет.**

* * *

7\. Ответ кратко
----------------

| Вопрос | Ответ |
| --- | --- |
| `AppPaths.Initialize(product)` где? | **В адаптере** |
| Core знает product? | ❌ нет |
| Core хранит product? | ✔ через `AppPaths` |
| Core вызывает Initialize? | ✔ через `CoreBootstrapper` |
| Адаптер вызывает Bootstrapper? | ✔ обязательно |

* * *

Если нужно — покажу пример **инициализации без nanoCAD** (Console / UnitTest).

## Prompt:
Покажи

## Response:
Ниже — **полноценный пример инициализации Core без nanoCAD**.  
Два варианта: **Console** и **UnitTest**. Архитектура та же, что и для адаптера.

* * *

1\. Общая схема (одинакова везде)
=================================

```text
Host (Console / Test / nanoCAD)
   ↓
product
   ↓
CoreBootstrapper.Initialize(product)
   ├─ AppPaths.Initialize(product)
   ├─ AppPaths.Ensure()
   ├─ LogBootstrapper.Initialize(...)
   └─ AppSettings.Initialize()
```

Host всегда один:

*   nanoCAD
*   Console
*   UnitTest

* * *

2\. Core (без зависимостей от host)
===================================

CoreBootstrapper
----------------

```csharp
public static class CoreBootstrapper
{
    private static bool _initialized;

    public static void Initialize(string product)
    {
        if (_initialized)
            return;

        AppPaths.Initialize(product);
        AppPaths.Ensure();

        LogBootstrapper.Initialize(AppPaths.LogDir);

        AppSettings.Initialize();

        _initialized = true;
    }
}
```

* * *

AppPaths
--------

```csharp
public static class AppPaths
{
    private static string? _product;

    public static void Initialize(string product)
    {
        if (string.IsNullOrWhiteSpace(product))
            throw new ArgumentException(nameof(product));

        _product = product;
    }

    private static string Product =>
        _product ?? throw new InvalidOperationException("AppPaths not initialized");

    public static string AppRoot =>
        Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData),
            Product);

    public static string ConfigDir =>
        Path.Combine(AppRoot, "config");

    public static string LogDir =>
        Path.Combine(AppRoot, "logs");

    public static string ConfigFile =>
        Path.Combine(ConfigDir, $"{Product}.config");

    public static void Ensure()
    {
        Directory.CreateDirectory(ConfigDir);
        Directory.CreateDirectory(LogDir);
    }
}
```

* * *

AppSettings
-----------

```csharp
public static class AppSettings
{
    public static ApplicationSettings Current { get; private set; } = null!;

    public static void Initialize()
    {
        var path = AppPaths.ConfigFile;

        if (File.Exists(path))
        {
            using var fs = File.OpenRead(path);
            var serializer = new XmlSerializer(typeof(ApplicationSettings));
            Current = (ApplicationSettings)serializer.Deserialize(fs)!;
        }
        else
        {
            Current = new ApplicationSettings();
            Save();
        }
    }

    public static void Save()
    {
        using var fs = File.Create(AppPaths.ConfigFile);
        var serializer = new XmlSerializer(typeof(ApplicationSettings));
        serializer.Serialize(fs, Current);
    }

    public static void ResetToDefault()
    {
        Current = new ApplicationSettings();
        Save();
    }
}
```

* * *

3\. Инициализация в **Console**
===============================

```csharp
internal static class Program
{
    static void Main()
    {
        CoreBootstrapper.Initialize("SpecSPDS.Console");

        Console.WriteLine(AppPaths.ConfigFile);
        Console.WriteLine(AppSettings.Current.ApplicationName);
    }
}
```

Результат:

```
%APPDATA%\SpecSPDS.Console\config\SpecSPDS.Console.config
```

* * *

4\. Инициализация в **UnitTest**
================================

```csharp
[TestFixture]
public class CoreTests
{
    [OneTimeSetUp]
    public void Setup()
    {
        CoreBootstrapper.Initialize("SpecSPDS.Tests");
    }

    [Test]
    public void Settings_loaded()
    {
        Assert.IsNotNull(AppSettings.Current);
    }

    [Test]
    public void Can_reset_settings()
    {
        AppSettings.ResetToDefault();
        Assert.IsTrue(AppSettings.Current.IsSpec);
    }
}
```

Каждый test-run:

```
%APPDATA%\SpecSPDS.Tests\
```

Никакого nanoCAD.

* * *

5\. Инициализация в **nanoCAD** (для сравнения)
===============================================

```csharp
[CommandMethod("SPEC_INIT")]
public void Init()
{
    var product = ProductResolver.FromAssembly(typeof(Init).Assembly);
    CoreBootstrapper.Initialize(product);
}
```

* * *

6\. Ключевые выводы
===================

*   Core **одинаков** для всех host
*   product задаётся **снаружи**
*   AppSettings **никогда** не вычисляет путь
*   AppPaths — единый источник правды
*   Bootstrapper — композиционный корень

* * *

Короткое правило
----------------

> **Если Core можно инициализировать в Console — архитектура правильная.**

Если нужно — покажу вариант с `IHostContext` или с mock-путями для тестов.

## Prompt:
CoreBootstrapper.Initialize("SpecSPDS.Console")
Где в этом случае он лежит?

## Response:
Коротко:  
**он лежит там же, где и всегда — в `Core`**.  
Меняется **не место**, а **кто его вызывает**.

Ниже — разложено по полкам.

* * *

1\. Физическое расположение
---------------------------

```text
Solution
│
├─ SpecSPDS.Core          ← здесь лежит CoreBootstrapper
│   ├─ Infrastructure
│   │   ├─ CoreBootstrapper.cs
│   │   ├─ AppPaths.cs
│   │   └─ LogBootstrapper.cs
│   │
│   ├─ Settings
│   │   ├─ AppSettings.cs
│   │   └─ ApplicationSettings.cs
│   │
│   └─ Services
│
├─ SpecSPDS.NanoCad       ← адаптер
│   └─ Init.cs
│
├─ SpecSPDS.Console       ← тестовый host
│   └─ Program.cs
│
└─ SpecSPDS.Tests         ← unit-тесты
```

`CoreBootstrapper` **всегда** в `SpecSPDS.Core`.

* * *

2\. Кто его вызывает в разных сценариях
---------------------------------------

### Console

```csharp
using SpecSPDS.Core.Infrastructure;

class Program
{
    static void Main()
    {
        CoreBootstrapper.Initialize("SpecSPDS.Console");
    }
}
```

*   `SpecSPDS.Console` **имеет ссылку** на `SpecSPDS.Core`
*   больше ничего не нужно

* * *

### UnitTests

```csharp
[OneTimeSetUp]
public void Setup()
{
    CoreBootstrapper.Initialize("SpecSPDS.Tests");
}
```

*   тестовый проект **ссылается** на Core
*   никакого адаптера

* * *

### nanoCAD

```csharp
[CommandMethod("SPEC_INIT")]
public void Init()
{
    CoreBootstrapper.Initialize("SpecSPDS.NanoCad");
}
```

*   адаптер ссылается на Core
*   Core не знает, кто его вызвал

* * *

3\. Почему строка `"SpecSPDS.Console"` валидна
----------------------------------------------

Это **не имя сборки Core**.  
Это **контекст продукта**, переданный host’ом.

```text
product ≠ assembly name
product = logical app identity
```

Используется для:

*   `%APPDATA%\{product}\`
*   имён конфигов
*   логов
*   изоляции окружений

* * *

4\. Что было бы неправильно
---------------------------

```csharp
// ❌ В Core
CoreBootstrapper.Initialize("SpecSPDS.Core");
```

Почему:

*   Core не является продуктом
*   Core — библиотека
*   окружение задаёт host

* * *

5\. Как это выглядит логически
------------------------------

```text
[SpecSPDS.Console.exe]
        ↓
  CoreBootstrapper.Initialize("SpecSPDS.Console")
        ↓
     SpecSPDS.Core.dll
```

Core не переезжает.  
Переезжает **точка входа**.

* * *

6\. Ответ одним предложением
----------------------------

> **`CoreBootstrapper` всегда лежит в Core;  
> строка `"SpecSPDS.Console"` — это имя продукта, переданное host’ом, а не место кода.**

Если нужно — покажу, как автоматически формировать `product` из `Assembly` в Console и nanoCAD одинаково.

## Prompt:
CoreBootstrapper всегда лежит в Core;
В начале чата ты утверждал наоборот

## Response:
Ты прав — давай **зафиксируем и устранím противоречие**.

### Корректная формулировка (окончательная)

> **`CoreBootstrapper` всегда находится в сборке `Core`.**  
> **Вызывается он из адаптера (или другого host).**

Если раньше это прозвучало иначе — это было **неточное объяснение**, а не другая архитектурная позиция.

* * *

Где была путаница
-----------------

Смешались два разных вопроса:

| Вопрос | Правильный ответ |
| --- | --- |
| **Где лежит `CoreBootstrapper`?** | В `Core` |
| **Кто вызывает `Initialize`?** | Адаптер / host |

Когда говорилось _«в адаптере»_, имелось в виду **точка вызова**, а не **физическое расположение класса**.

* * *

Финальная схема (без двусмысленностей)
--------------------------------------

```text
SpecSPDS.Core (dll)
 └─ CoreBootstrapper   ← всегда здесь
 └─ AppPaths
 └─ AppSettings
 └─ LogBootstrapper

SpecSPDS.NanoCad (dll)
 └─ вызывает CoreBootstrapper.Initialize(product)

SpecSPDS.Console (exe)
 └─ вызывает CoreBootstrapper.Initialize(product)

SpecSPDS.Tests
 └─ вызывает CoreBootstrapper.Initialize(product)
```

* * *

Почему `CoreBootstrapper` НЕ должен быть в адаптере
---------------------------------------------------

Если бы он был в адаптере:

*   ❌ Core нельзя инициализировать без nanoCAD
*   ❌ Нельзя тестировать Core отдельно
*   ❌ Нарушается layering (инфраструктура в UI/host)

`CoreBootstrapper` — это **композиционный корень Core**, а не адаптера.

* * *

Почему `Initialize(product)` НЕ должен вызываться внутри Core автоматически
---------------------------------------------------------------------------

Потому что:

*   Core **не знает**, что такое `product`
*   Core **не знает**, где он загружен
*   Core **не выбирает** имя окружения

Это ответственность host’а.

* * *

Итоговое правило (одно, чёткое)
-------------------------------

> **Bootstrapper принадлежит слою, который он инициализирует.  
> Контекст передаёт слой выше.**

В нашем случае:

*   инициализируется Core → `CoreBootstrapper` в Core
*   контекст задаёт host → вызов из адаптера

* * *

Если хочешь, в следующем шаге можем:

*   формально разложить это по Clean Architecture слоям
*   или разобрать, где проходит граница между _Infrastructure_ и _Composition Root_ в твоём решении

## Prompt:
Рассортируй логически классы по каталогам в, сборках

## Response:
Ниже — **логически выверенная раскладка по каталогам и сборкам**, без привязки к nanoCAD и без смешения ролей.  
Это **итоговая схема**, к которой можно смело приводить решение.

* * *

1\. Общая структура Solution
============================

```text
SpecSPDS.sln
│
├─ SpecSPDS.Core
├─ SpecSPDS.Adapter.NanoCad
├─ SpecSPDS.Console        (опционально)
└─ SpecSPDS.Tests
```

* * *

2\. Сборка **SpecSPDS.Core**
============================

> Не знает про nanoCAD, UI, host  
> Содержит домен + инфраструктуру Core

```text
SpecSPDS.Core
│
├─ Domain
│   └─ ApplicationSettings.cs
│   └─ FieldNameSettings.cs
│
├─ Settings
│   └─ AppSettings.cs
│
├─ Infrastructure
│   ├─ AppPaths.cs
│   ├─ LogBootstrapper.cs
│   └─ FileSystemExtensions.cs (если нужен)
│
├─ Bootstrap
│   └─ CoreBootstrapper.cs
│
├─ Services
│   └─ MarkerCollector.cs
│   └─ SpecBuilder.cs
│
└─ Abstractions        (опционально)
    └─ ILogger.cs
```

### Комментарии

*   **Domain**
    *   чистые POCO
    *   без IO, без логирования
*   **Settings**
    *   загрузка/сохранение
    *   зависит от `Infrastructure.AppPaths`
*   **Infrastructure**
    *   файлы, пути, логирование
*   **Bootstrap**
    *   композиционный корень Core
*   **Services**
    *   бизнес-логика
*   **Abstractions**
    *   интерфейсы для адаптеров (если понадобятся)

* * *

3\. Сборка **SpecSPDS.Adapter.NanoCad**
=======================================

> Знает про nanoCAD  
> Знает, как получить `product`

```text
SpecSPDS.Adapter.NanoCad
│
├─ Commands
│   └─ InitCommand.cs
│   └─ SpecCommand.cs
│
├─ Bootstrap
│   └─ NanoCadBootstrapper.cs
│
├─ Host
│   └─ ProductResolver.cs
│   └─ NanoCadContext.cs
│
└─ References
    └─ SpecSPDS.Core
```

### Пример `InitCommand`

```csharp
[CommandMethod("SPEC_INIT")]
public void Init()
{
    NanoCadBootstrapper.Initialize();
}
```

* * *

### NanoCadBootstrapper

```csharp
public static class NanoCadBootstrapper
{
    public static void Initialize()
    {
        var product = ProductResolver.FromAssembly(typeof(NanoCadBootstrapper).Assembly);
        CoreBootstrapper.Initialize(product);
    }
}
```

* * *

4\. Сборка **SpecSPDS.Console**
===============================

> Минимальный host для отладки

```text
SpecSPDS.Console
│
└─ Program.cs
```

```csharp
static void Main()
{
    CoreBootstrapper.Initialize("SpecSPDS.Console");
}
```

* * *

5\. Сборка **SpecSPDS.Tests**
=============================

> Изолированная проверка Core

```text
SpecSPDS.Tests
│
├─ Bootstrap
│   └─ TestBootstrapper.cs
│
├─ Settings
│   └─ AppSettingsTests.cs
│
└─ Services
    └─ MarkerCollectorTests.cs
```

* * *

6\. Куда НЕ класть
==================

| Класс | Почему |
| --- | --- |
| `CoreBootstrapper` в Adapter | ломает тестируемость |
| `AppPaths` в Adapter | Core теряет автономность |
| `ApplicationSettings` в Infrastructure | это домен |
| `ProductResolver` в Core | Core не знает host |

* * *

7\. Быстрый чек-лист
====================

*   Core можно загрузить в Console → ✔
*   Core не содержит ссылок на nanoCAD → ✔
*   product приходит сверху → ✔
*   пути централизованы → ✔
*   настройки не инициализируют окружение → ✔

* * *

Итоговое правило
----------------

> **Каталог отражает роль, а не удобство доступа.**

Если хочешь, дальше можем:

*   упростить структуру под один адаптер
*   или разложить это по Clean Architecture / Onion диаграмме

## Prompt:
Helper assembly в какой каталог?

## Response:
Короткий ответ: **зависит от того, _чьи_ это helper’ы**.  
Ниже — строгая классификация, без «общих свалок».

* * *

1\. Главный принцип
-------------------

> **Helper кладётся туда, чей уровень абстракции он обслуживает.**  
> Не существует «просто helper».

* * *

2\. Варианты и правильные места
-------------------------------

### 2.1. Общие утилиты без зависимостей

(строки, коллекции, `Guard`, `Result`, `TryParse`)

```text
SpecSPDS.Core
 └─ Common
     └─ Guard.cs
     └─ EnumerableExtensions.cs
```

**Правила**

*   нет IO
*   нет логирования
*   нет nanoCAD
*   чистые extension / static

* * *

### 2.2. Helper’ы для инфраструктуры

(файлы, пути, окружение, retry, locking)

```text
SpecSPDS.Core
 └─ Infrastructure
     └─ FileSystemHelpers.cs
     └─ PathHelpers.cs
```

Если сильно разрастается:

```text
SpecSPDS.Core.Infrastructure   (отдельная сборка)
```

* * *

### 2.3. Helper’ы, завязанные на nanoCAD

```text
SpecSPDS.Adapter.NanoCad
 └─ Helpers
     └─ TransactionHelper.cs
     └─ EditorHelper.cs
```

**Никогда** в Core.

* * *

### 2.4. Helper’ы для тестов

```text
SpecSPDS.Tests
 └─ TestHelpers
     └─ TempFolder.cs
     └─ FakeSettings.cs
```

* * *

3\. Когда helper заслуживает отдельной сборки
---------------------------------------------

Создавай **отдельную assembly**, если:

*   используется **в Core и в Adapter**
*   не знает ни про nanoCAD, ни про домен
*   потенциально переиспользуем

```text
SpecSPDS.Shared
 ├─ Guard.cs
 ├─ Result.cs
 └─ Extensions
```

> Это **Shared**, не **Utils**.

* * *

4\. Чего делать нельзя
----------------------

| Ошибка | Почему плохо |
| --- | --- |
| `Helpers` в корне | теряется смысл |
| Один helper для всего | нарушение границ |
| nanoCAD helpers в Core | ломает независимость |
| File IO helpers в Domain | домен загрязняется |

* * *

5\. Быстрое решение (дерево выбора)
-----------------------------------

```
Helper использует nanoCAD?
 ├─ да → Adapter/Helpers
 └─ нет
     ├─ чистый код → Core/Common
     └─ IO / env → Core/Infrastructure
```

* * *

6\. Ответ одним предложением
----------------------------

> **Helper assembly кладётся в тот слой, зависимостью которого он является;  
> если не можешь определить слой — helper спроектирован неправильно.**

Если хочешь — могу разобрать **конкретный helper-класс** и сказать, где ему место.

## Prompt:
Helper product из сборки адаптера

## Response:
Рассматриваем **конкретный случай**:  
**helper, который извлекает `product` из сборки адаптера**.

Это однозначная ситуация.

* * *

1\. Что это за helper по роли
-----------------------------

`product` определяется:

*   из `Assembly`
*   из атрибутов
*   из имени плагина
*   с учётом nanoCAD

Следовательно, helper:

*   **знает про host**
*   **работает с адаптером**
*   **не может быть в Core**

* * *

2\. Правильное место
--------------------

### ✅ Только в адаптере

```text
SpecSPDS.Adapter.NanoCad
 └─ Host
     └─ ProductResolver.cs
```

или, если проще:

```text
SpecSPDS.Adapter.NanoCad
 └─ Helpers
     └─ ProductHelper.cs
```

Предпочтительнее `Host`, потому что это **контекст хоста**, а не утилита общего назначения.

* * *

3\. Минимальная реализация
--------------------------

```csharp
public static class ProductResolver
{
    public static string FromAssembly(Assembly assembly)
    {
        // приоритет: атрибут → Product → Name
        var product =
            assembly.GetCustomAttribute<AssemblyProductAttribute>()?.Product
            ?? assembly.GetName().Name;

        if (string.IsNullOrWhiteSpace(product))
            throw new InvalidOperationException("Cannot resolve product");

        return product;
    }
}
```

* * *

4\. Как используется
--------------------

```csharp
public static class NanoCadBootstrapper
{
    public static void Initialize()
    {
        var product = ProductResolver.FromAssembly(
            typeof(NanoCadBootstrapper).Assembly);

        CoreBootstrapper.Initialize(product);
    }
}
```

* * *

5\. Почему нельзя вынести в Core
--------------------------------

| Причина | Объяснение |
| --- | --- |
| Core не знает host | assembly — деталь загрузки |
| Core теряет переносимость | разные адаптеры — разные правила |
| Ломается тестирование | Core начинает зависеть от среды |

* * *

6\. Ответ кратко
----------------

> **Helper получения `product` из сборки адаптера — это часть host-контекста и должен находиться в сборке адаптера, в каталоге `Host` (или `Helpers`).**

Если нужно — можем расширить `ProductResolver` под версии (`SpecSPDS.NanoCad.26`) и алиасы.

## Prompt:
Надо вычислить путь до nlog.config , который лежит рядом с адаптером.
И добавить вbootstrap?

## Response:
Коротко: **да, нужно вычислять путь в адаптере и передавать его в bootstrap**,  
но **не в `CoreBootstrapper` напрямую**, а через **лог-bootstrap**.

Ниже — корректная схема.

* * *

1\. Почему путь к `nlog.config` — не Core
-----------------------------------------

`nlog.config`, лежащий рядом с адаптером:

*   зависит от способа загрузки nanoCAD
*   зависит от physical location сборки
*   является **деталью хоста**

Следовательно:

*   ❌ Core не должен искать этот файл
*   ❌ Core не должен знать про Assembly.Location адаптера

* * *

2\. Где вычислять путь
----------------------

### ✅ В адаптере

```text
SpecSPDS.Adapter.NanoCad
 └─ Host
     └─ NLogConfigResolver.cs
```

* * *

3\. Helper для пути к `nlog.config`
-----------------------------------

```csharp
public static class NLogConfigResolver
{
    public static string Resolve(Assembly adapterAssembly)
    {
        var dir = Path.GetDirectoryName(adapterAssembly.Location)
                  ?? throw new InvalidOperationException("Assembly location not found");

        var path = Path.Combine(dir, "nlog.config");

        if (!File.Exists(path))
            throw new FileNotFoundException("nlog.config not found", path);

        return path;
    }
}
```

* * *

4\. Как передать в bootstrap
----------------------------

### Адаптерский bootstrapper

```csharp
public static class NanoCadBootstrapper
{
    public static void Initialize()
    {
        var assembly = typeof(NanoCadBootstrapper).Assembly;

        var product = ProductResolver.FromAssembly(assembly);
        var nlogConfig = NLogConfigResolver.Resolve(assembly);

        CoreBootstrapper.Initialize(product, nlogConfig);
    }
}
```

* * *

5\. CoreBootstrapper (расширенный)
----------------------------------

```csharp
public static class CoreBootstrapper
{
    public static void Initialize(string product, string nlogConfigPath)
    {
        AppPaths.Initialize(product);
        AppPaths.Ensure();

        LogBootstrapper.Initialize(nlogConfigPath, AppPaths.LogDir);
        AppSettings.Initialize();
    }
}
```

* * *

6\. LogBootstrapper (Core)
--------------------------

```csharp
public static class LogBootstrapper
{
    public static void Initialize(string configPath, string logDir)
    {
        LogManager.Setup()
            .LoadConfigurationFromFile(configPath)
            .SetupInternalLogger(cfg =>
            {
                cfg.LogLevel = LogLevel.Warn;
                cfg.LogFile = Path.Combine(logDir, "nlog-internal.log");
            });
    }
}
```

* * *

7\. Альтернатива (если не хочешь менять сигнатуру CoreBootstrapper)
-------------------------------------------------------------------

Менее предпочтительно, но допустимо:

```csharp
LogBootstrapper.InitializeExternalConfig(
    nlogConfigPath,
    AppPaths.LogDir);
```

* * *

8\. Итоговая схема
------------------

```text
nanoCAD
 └─ Adapter
     ├─ ProductResolver
     ├─ NLogConfigResolver
     └─ NanoCadBootstrapper
              ↓
SpecSPDS.Core
 ├─ CoreBootstrapper
 ├─ LogBootstrapper
 ├─ AppPaths
 └─ AppSettings
```

* * *

Итоговое правило
----------------

> **Физические пути, зависящие от размещения плагина, вычисляются в адаптере  
> и передаются в Core как данные, а не как логика.**

Если нужно — покажу вариант, где `nlog.config` копируется в `%APPDATA%` и дальше живёт автономно.

## Prompt:
CoreBootstrapper конфигурирууем nlog

CoreBootstrapper конфигурирууем logmanaher
Ты говорил что core о нем не знает?

## Response:
Хороший вопрос — здесь важно **чётко разделить уровни знания**, иначе легко запутаться.  
Разберём аккуратно и зафиксируем **единственную корректную модель**.

* * *

1\. Противоречие — кажущееся, не реальное
-----------------------------------------

Ты слышал два утверждения:

1.  **«Core не знает про NLog / LogManager»**
2.  **«CoreBootstrapper конфигурирует логирование»**

Оба могут быть верны **одновременно**, если правильно разделены роли.

* * *

2\. Что на самом деле «знает» Core
----------------------------------

### Core знает:

*   что **логирование нужно**
*   что его нужно **инициализировать**
*   что для этого есть **LogBootstrapper**

### Core НЕ знает:

*   **откуда взялся `nlog.config`**
*   **где лежит сборка адаптера**
*   **как host загружается**
*   **какой это host (nanoCAD / Console / Tests)**

* * *

3\. Где проходит граница знания
-------------------------------

### ❌ Неправильно

```csharp
// Core
var path = Assembly.GetExecutingAssembly().Location;
LogManager.LoadConfiguration(path);
```

Почему плохо:

*   Core начинает знать про физическое размещение
*   привязка к host
*   невозможно тестировать

* * *

### ✅ Правильно

```csharp
// CoreBootstrapper
LogBootstrapper.Initialize(configPath, logDir);
```

```csharp
// LogBootstrapper (Core)
LogManager.Setup()
          .LoadConfigurationFromFile(configPath);
```

Core **использует** NLog, но **не определяет контекст**.

* * *

4\. Почему Core МОЖЕТ знать про LogManager
------------------------------------------

`LogManager` — это:

*   библиотечная зависимость
*   инфраструктурный компонент
*   **не host-специфичный**

Поэтому:

> **Использовать NLog в Core — нормально.  
> Вычислять пути — нет.**

* * *

5\. Роль CoreBootstrapper
-------------------------

`CoreBootstrapper` — это:

*   композиционный корень Core
*   место связывания инфраструктуры
*   допустимое место для вызова `LogManager`

```csharp
public static class CoreBootstrapper
{
    public static void Initialize(string product, string nlogConfigPath)
    {
        AppPaths.Initialize(product);
        AppPaths.Ensure();

        LogBootstrapper.Initialize(nlogConfigPath, AppPaths.LogDir);
        AppSettings.Initialize();
    }
}
```

* * *

6\. Если хочешь строже (опционально)
------------------------------------

Можно изолировать NLog ещё сильнее:

```csharp
public interface ILogConfigurator
{
    void Configure(string configPath, string logDir);
}
```

Но на практике для плагина это избыточно.

* * *

7\. Итоговая формула
--------------------

> **Core знает, _что_ логирование нужно и _как_ его включить.  
> Core не знает, _где_ лежит конфиг и _кто_ его предоставил.**

Это не противоречие, а нормальная граница ответственности.

* * *

Краткий ответ
-------------

*   Да, `CoreBootstrapper` может конфигурировать `LogManager`
*   Нет, Core не должен вычислять пути и читать окружение
*   Контекст (пути) всегда приходит извне

Если хочешь, дальше можем разобрать **минимальный Core без NLog**, где логирование полностью опционально.

## Prompt:
NanoCadBootstrapper
У нанокад, тестов и консоли у каждого свой?
Или можно общий

## Response:
Коротко: **Bootstrapper верхнего уровня может быть общий по форме,  
но конкретная реализация — своя для каждого host.**

Ниже — чёткая, непротиворечивая модель.

* * *

1\. Почему не один на всех
--------------------------

`NanoCadBootstrapper` делает вещи, которые:

*   используют `Assembly` конкретного host
*   знают, **где лежит плагин**
*   знают, **как стартует host**

Это различается для:

*   nanoCAD
*   Console
*   UnitTests

Следовательно:

> **Один общий bootstrapper «на всё» будет либо условным, либо грязным.**

* * *

2\. Правильная схема
--------------------

### У каждого host — свой bootstrapper

```text
SpecSPDS.Core
 └─ CoreBootstrapper

SpecSPDS.Adapter.NanoCad
 └─ NanoCadBootstrapper

SpecSPDS.Console
 └─ ConsoleBootstrapper   (или прямо Program)

SpecSPDS.Tests
 └─ TestBootstrapper
```

* * *

3\. Что при этом можно переиспользовать
---------------------------------------

### Общая логика — да

```csharp
public static class HostBootstrapper
{
    public static void Initialize(
        string product,
        string nlogConfigPath)
    {
        CoreBootstrapper.Initialize(product, nlogConfigPath);
    }
}
```

Но **вычисление параметров** — всегда в host.

* * *

4\. Примеры
-----------

### NanoCad

```csharp
public static class NanoCadBootstrapper
{
    public static void Initialize()
    {
        var asm = typeof(NanoCadBootstrapper).Assembly;

        var product = ProductResolver.FromAssembly(asm);
        var nlog = NLogConfigResolver.Resolve(asm);

        CoreBootstrapper.Initialize(product, nlog);
    }
}
```

* * *

### Console

```csharp
static void Main()
{
    var asm = Assembly.GetExecutingAssembly();

    CoreBootstrapper.Initialize(
        product: asm.GetName().Name!,
        nlogConfigPath: "nlog.console.config");
}
```

* * *

### Tests

```csharp
[OneTimeSetUp]
public void Setup()
{
    CoreBootstrapper.Initialize(
        product: "SpecSPDS.Tests",
        nlogConfigPath: TestPaths.NLogConfig);
}
```

* * *

5\. Почему так правильно
------------------------

*   Core остаётся чистым
*   host-логика изолирована
*   тесты не тянут nanoCAD
*   конфигурации независимы

* * *

6\. Ответ кратко
----------------

| Вопрос | Ответ |
| --- | --- |
| Один bootstrapper на всех? | ❌ нет |
| CoreBootstrapper общий? | ✔ да |
| Host-bootstrapper общий? | ❌ нет |
| Повторяемость кода? | минимальная и допустимая |

* * *

Финальное правило
-----------------

> **Bootstrapper принадлежит host’у,  
> а CoreBootstrapper принадлежит Core.**

Если хочешь, в следующем шаге можем **свести дублирование host-bootstrapper’ов к 3–5 строкам** без потери чистоты.

## Prompt:
Почему ты везде используешь static?

## Response:
Короткий ответ: **потому что в текущей архитектуре это оправдано**,  
но это **осознанный компромисс**, а не единственно верный путь.

Ниже — разбор без лозунгов.

* * *

1\. Почему `static` здесь вообще уместен
----------------------------------------

Мы говорим про:

*   `AppPaths`
*   `AppSettings`
*   `CoreBootstrapper`
*   `LogBootstrapper`
*   host-bootstrapper’ы

Это **процессные синглтоны**, а не бизнес-объекты.

### Их свойства:

*   существуют в единственном экземпляре на процесс
*   не имеют смысла в нескольких копиях
*   инициализируются один раз
*   используются «везде»

Для таких вещей `static` — **простейший и честный вариант**.

* * *

2\. Почему не DI-контейнер
--------------------------

Можно, но:

*   у тебя плагин, не сервис
*   один процесс nanoCAD
*   нет жизненных циклов `Scoped`
*   DI добавляет шум, а не ценность

```text
AppPaths → один раз
AppSettings → один раз
LogManager → один раз
```

DI здесь не решает проблему, он её усложняет.

* * *

3\. Почему static именно у bootstrapper’ов
------------------------------------------

Bootstrapper — это:

*   не объект предметной области
*   не сервис
*   не зависимость
*   **точка входа**

У него нет состояния, кроме «инициализирован / нет».

```csharp
CoreBootstrapper.Initialize(...)
```

Создавать экземпляр:

```csharp
new CoreBootstrapper().Initialize(...)
```

— не даёт никакого выигрыша.

* * *

4\. Где `static` НЕ должен появляться
-------------------------------------

Важно:

| Где | Почему |
| --- | --- |
| Domain / Services | ломает тестирование |
| Бизнес-логика | скрытые зависимости |
| Алгоритмы | усложняет переиспользование |

Там — обычные классы и интерфейсы.

* * *

5\. Цена `static` (ты прав, она есть)
-------------------------------------

*   глобальное состояние
*   порядок инициализации критичен
*   параллельные тесты сложнее

Поэтому:

> `static` допустим **только на границе инфраструктуры**

* * *

6\. Альтернатива (если захочешь уйти от static)
-----------------------------------------------

Минимальный шаг без DI-фреймворков:

```csharp
public sealed class CoreRuntime
{
    public AppPaths Paths { get; }
    public AppSettings Settings { get; }

    public CoreRuntime(string product, string nlogConfig)
    {
        Paths = new AppPaths(product);
        Settings = new AppSettings(Paths);
    }
}
```

Но это **другая архитектура**.

* * *

7\. Итог
--------

> **`static` используется не потому что «так проще»,  
> а потому что это процессная инфраструктура с единственным состоянием.**

Если цель:

*   плагин
*   один процесс
*   простая инициализация

→ `static` оправдан.

Если хочешь — можем в следующем шаге **переписать один компонент без `static`** и сравнить сложность.

## Prompt:
В init я выполнил bootstrap, настройки загружены
Как из других классов, методов получить доступ к settings?

## Response:
Это ключевой вопрос.  
Ответ зависит от **того, какой уровень допуска к инфраструктуре ты считаешь приемлемым**.  
Ниже — **три допустимых варианта**, в порядке архитектурной строгости.

* * *

Вариант 1 (рекомендуемый в твоей архитектуре)
=============================================

**Процессный доступ через `AppSettings.Current`**
-------------------------------------------------

Ты уже выбрал `static`\-инфраструктуру → используй её честно.

### AppSettings (Core)

```csharp
public static class AppSettings
{
    public static ApplicationSettings Current { get; private set; } = null!;

    public static void Initialize()
    {
        // загрузка из файла
        Current = Load();
    }
}
```

### Использование в любом месте Core

```csharp
if (AppSettings.Current.IsSpec)
{
    ...
}
```

### Почему это нормально

*   `Settings` — инфраструктура, не домен
*   единый экземпляр
*   читаемо
*   без DI-шума

⚠️ Ограничение:  
**не использовать в Domain-классах** (POCO).

* * *

Вариант 2 (строже)
==================

**Передача через конструктор (предпочтительно для сервисов)**
-------------------------------------------------------------

### Сервис

```csharp
public class MarkerCollector
{
    private readonly ApplicationSettings _settings;

    public MarkerCollector(ApplicationSettings settings)
    {
        _settings = settings;
    }
}
```

### Создание

```csharp
var collector = new MarkerCollector(AppSettings.Current);
```

### Плюсы

*   явные зависимости
*   лучше тестируется

### Минус

*   больше кода
*   нужен composition root

* * *

Вариант 3 (максимально строгий)
===============================

**Интерфейс `ISettingsProvider`**
---------------------------------

```csharp
public interface ISettingsProvider
{
    ApplicationSettings Current { get; }
}
```

```csharp
public sealed class AppSettingsProvider : ISettingsProvider
{
    public ApplicationSettings Current => AppSettings.Current;
}
```

Используется редко, обычно избыточно для плагина.

* * *

Что НЕ делать
=============

| Плохо | Почему |
| --- | --- |
| `new AppSettings()` | сломаешь единое состояние |
| `Load()` в каждом классе | IO везде |
| static в Domain | скрытые зависимости |

* * *

Практическая рекомендация
=========================

Для твоего решения (плагин nanoCAD):

*   **Infrastructure / Services** → `AppSettings.Current`
*   **Domain** → без настроек
*   **Тесты** → `AppSettings.ResetToDefault()` или подмена

* * *

Короткое правило
----------------

> **Настройки — процессный контекст.  
> Они читаются, а не создаются.**

Если хочешь — в следующем шаге покажу **как безопасно читать settings в многопоточном коде nanoCAD**.

## Prompt:
Как получить доступ к установленным в apppatch  путям?

## Response:
Коротко: **точно так же, как к settings** — через централизованный процессный API.  
Если `AppPaths` уже инициализирован в bootstrap, **дальше его просто читают**.

* * *

Базовый вариант (рекомендуемый)
-------------------------------

### `AppPaths` (Core)

```csharp
public static class AppPaths
{
    public static string AppRoot { get; private set; } = null!;
    public static string ConfigDir { get; private set; } = null!;
    public static string LogDir { get; private set; } = null!;
    public static string ConfigFile { get; private set; } = null!;

    public static void Initialize(string product)
    {
        AppRoot = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData),
            product);

        ConfigDir  = Path.Combine(AppRoot, "config");
        LogDir     = Path.Combine(AppRoot, "logs");
        ConfigFile = Path.Combine(ConfigDir, $"{product}.config");
    }

    public static void Ensure()
    {
        Directory.CreateDirectory(ConfigDir);
        Directory.CreateDirectory(LogDir);
    }
}
```

* * *

### Использование **из любого кода после bootstrap**

```csharp
var logPath = AppPaths.LogDir;
var configPath = AppPaths.ConfigFile;
```

Никаких параметров.  
Никакой повторной инициализации.

* * *

Защита от неправильного использования (рекомендуется)
-----------------------------------------------------

Чтобы ловить ошибки порядка инициализации:

```csharp
private static void EnsureInitialized()
{
    if (AppRoot == null)
        throw new InvalidOperationException("AppPaths not initialized");
}
```

И вызывать в каждом getter.

* * *

Где это допустимо использовать
------------------------------

| Слой | Можно |
| --- | --- |
| Infrastructure | ✔ |
| Services | ✔ |
| Adapter | ✔ |
| Domain | ❌ |

`Domain` не должен знать про файловую систему.

* * *

Альтернатива (строже)
---------------------

Передача путей через конструктор:

```csharp
public class FileExporter
{
    private readonly string _outputDir;

    public FileExporter(string outputDir)
    {
        _outputDir = outputDir;
    }
}
```

Создание:

```csharp
new FileExporter(AppPaths.LogDir);
```

Используется для тестируемых сервисов.

* * *

Типовая ошибка
--------------

```csharp
new AppPaths() // ❌
AppPaths.Initialize(...) // ❌ повторно
```

`AppPaths` — **не объект**, а контекст процесса.

* * *

Короткое правило
----------------

> **`AppPaths` инициализируется один раз,  
> дальше используется как read-only контекст.**

Если нужно — могу показать вариант, где `AppPaths` умеет работать в `Temp`\-режиме для unit-тестов.

## Prompt:
В инит пути и настройки инициализированы
Из любого командного метода nanoCad они будут видны?
Дай пример инициализации при загрузке, и использования настроек в другом командном методе

## Response:
Коротко: **да**.  
Если bootstrap выполнен **один раз при загрузке плагина**, то:

*   `AppPaths`
*   `AppSettings`

будут доступны **из любого командного метода nanoCAD в этом процессе**.

Ниже — **канонический пример**.

* * *

1\. Инициализация при загрузке плагина nanoCAD
==============================================

### Класс инициализации (адаптер)

```csharp
public class PluginInit : IExtensionApplication
{
    public void Initialize()
    {
        NanoCadBootstrapper.Initialize();
    }

    public void Terminate()
    {
        // опционально: LogManager.Shutdown();
    }
}
```

> `Initialize()` вызывается nanoCAD **один раз при загрузке сборки**.

* * *

NanoCadBootstrapper
-------------------

```csharp
public static class NanoCadBootstrapper
{
    private static bool _initialized;

    public static void Initialize()
    {
        if (_initialized)
            return;

        var asm = typeof(NanoCadBootstrapper).Assembly;

        var product = ProductResolver.FromAssembly(asm);
        var nlogConfig = NLogConfigResolver.Resolve(asm);

        CoreBootstrapper.Initialize(product, nlogConfig);

        _initialized = true;
    }
}
```

* * *

2\. Использование настроек в любом командном методе
===================================================

### Командный класс

```csharp
public class SpecCommands
{
    [CommandMethod("SPEC_BUILD")]
    public void BuildSpec()
    {
        // Настройки уже загружены
        var settings = AppSettings.Current;

        if (!settings.IsSpec)
        {
            Application.ShowNotification("Спецификация отключена в настройках");
            return;
        }

        var markerName = settings.MarkerName;

        // Пути тоже доступны
        var logDir = AppPaths.LogDir;

        // бизнес-логика
        ...
    }
}
```

* * *

3\. Почему это работает
=======================

*   nanoCAD загружает плагин **в один AppDomain**
*   `static` поля живут весь процесс
*   `Initialize()` вызывается до первого командного метода

* * *

4\. Что будет, если забыть инициализацию
========================================

```text
InvalidOperationException: AppPaths not initialized
```

И это правильно — ошибка порядка запуска.

* * *

5\. Рекомендации
================

### Защитись от повторной инициализации

```csharp
if (_initialized) return;
```

### Не инициализируй в командных методах

```csharp
[CommandMethod]
public void Cmd()
{
    NanoCadBootstrapper.Initialize(); // ❌
}
```

Инициализация — **один раз**, не по команде.

* * *

Короткий ответ
--------------

> **Да. Если bootstrap выполнен при загрузке плагина,  
> настройки и пути доступны из любого CommandMethod.**

Если нужно — могу показать пример **ленивой инициализации**, если nanoCAD загружает сборку без `IExtensionApplication`.

## Prompt:
Насколько это хороший паттерн держать все в памяти?

## Response:
Коротко: **для плагина nanoCAD — это нормальный и ожидаемый паттерн**,  
но **не универсальный**. Ниже — взвешенная оценка, без крайностей.

* * *

1\. Что значит «держать всё в памяти» в твоём случае
----------------------------------------------------

Речь идёт о:

*   `ApplicationSettings` (несколько десятков полей)
*   строках путей (`AppPaths`)
*   конфигурации логирования

Это:

*   **не данные пользователя**
*   **не большие коллекции**
*   **не кэш предметной области**

А **процессный контекст**.

* * *

2\. Когда это хороший паттерн
-----------------------------

### ✔ Подходит, если:

*   один процесс (nanoCAD)
*   один пользователь
*   плагин живёт долго
*   настройки читаются часто
*   запись редкая

Это **классический Application Context**.

* * *

3\. Когда это станет плохим паттерном
-------------------------------------

### ❌ Не подходит, если:

*   много пользователей в одном процессе
*   hot-reload настроек обязателен
*   разные команды требуют разных конфигураций
*   данные изменяются конкурентно
*   Core должен жить в ASP.NET / сервисе

Тогда нужен другой уровень абстракции.

* * *

4\. Почему это нормально архитектурно
-------------------------------------

`AppSettings.Current` и `AppPaths` — это:

*   **не домен**
*   **не сервис**
*   **не состояние модели**

Это **environment state**.

Большинство desktop-приложений делают так же:

*   AutoCAD
*   Revit
*   Visual Studio extensions

* * *

5\. Основные риски и как их минимизировать
------------------------------------------

### 5.1. Риск: рассинхронизация с файлом

**Решение**

*   читать один раз
*   явно вызывать `Reload()`

```csharp
AppSettings.Reload();
```

* * *

### 5.2. Риск: изменение из разных потоков

**Решение**

*   immutable settings
*   или `lock` при записи

* * *

### 5.3. Риск: скрытые зависимости

**Решение**

*   Domain-классы не читают `AppSettings`
*   только Services / Infrastructure

* * *

6\. Альтернатива (когда понадобится)
------------------------------------

```text
SettingsProvider
   ↓
Cache (in-memory)
   ↓
File
```

Но это **избыточно** для текущей задачи.

* * *

7\. Краткое сравнение
---------------------

| Подход | Оценка |
| --- | --- |
| In-memory singleton | ✔ оправдан |
| Чтение с диска каждый раз | ❌ медленно |
| DI + Scoped settings | ❌ лишнее |
| Статик без инициализации | ❌ опасно |

* * *

Итог
----

> **Держать настройки и пути в памяти — хороший и практичный паттерн для desktop-плагина с одним процессом.**

Он становится проблемой **только если меняется контекст выполнения**.

Если хочешь — могу показать **как аккуратно добавить hot-reload без слома архитектуры**.

## Prompt:
Если bootstrap при инициализации завершился с ошибкой, каталог не создан, ошибка доступа, невалидный путь
То что?

## Response:
Нужно разделить **что делать технически** и **что это значит архитектурно**.  
Если коротко: **bootstrap не должен «частично инициализироваться»**.

* * *

1\. Главное правило
-------------------

> **Bootstrap либо завершается успешно, либо приложение считается неинициализированным.**

Состояние «что-то создали, что-то нет» — худшее из возможных.

* * *

2\. Что делать при ошибке bootstrap
-----------------------------------

### Возможные ошибки

*   каталог не создан (нет прав)
*   невалидный путь
*   недоступен диск
*   не загружается `nlog.config`

Это **фатальные инфраструктурные ошибки**.

* * *

3\. Архитектурная модель поведения
----------------------------------

### ✔ Правильная схема

```
Bootstrap()
 ├─ InitPaths()
 ├─ EnsureDirectories()
 ├─ LoadSettings()
 ├─ ConfigureLogging()
 └─ MarkInitialized()
```

❌ Если **любой шаг упал** → bootstrap **не завершён**.

* * *

4\. Как это выражается в коде
-----------------------------

### 4.1. Явное состояние bootstrap

```csharp
public static class CoreBootstrapper
{
    public static bool IsInitialized { get; private set; }

    public static void Initialize(string product)
    {
        if (IsInitialized)
            return;

        try
        {
            AppPaths.Initialize(product);
            AppPaths.Ensure();

            AppSettings.Load();

            LogBootstrapper.Initialize(AppPaths.LogDir);

            IsInitialized = true;
        }
        catch
        {
            IsInitialized = false;
            throw;
        }
    }
}
```

* * *

5\. Что делать вызывающему коду (адаптеру)
------------------------------------------

### В nanoCAD

```csharp
try
{
    CoreBootstrapper.Initialize("SpecSPDS.NanoCAD");
}
catch (Exception ex)
{
    Application.ShowNotification(
        "Ошибка инициализации плагина.\n" + ex.Message);

    return;
}
```

После этого:

*   **команды не должны регистрироваться**
*   или должны сразу писать «плагин не инициализирован»

* * *

6\. А если ошибка не критична?
------------------------------

Разделяй ошибки на **fatal** и **recoverable**.

### Пример

*   ❌ нет каталога данных → fatal
*   ⚠ не удалось создать каталог логов → можно продолжить

```csharp
try
{
    Directory.CreateDirectory(AppPaths.LogDir);
}
catch (Exception ex)
{
    // логирование отключаем
    LogBootstrapper.Disable();
}
```

Но:

*   решение должно быть **явным**
*   не «проглатывать» исключения молча

* * *

7\. Чего НЕ делать
------------------

### ❌ Продолжать работу

```csharp
catch
{
    // ну и ладно
}
```

### ❌ Оставлять частично инициализированные статики

```csharp
AppPaths.BaseDir = "...";
AppPaths.ConfigDir = null;
```

Это приводит к **непредсказуемым падениям позже**.

* * *

8\. Где хранить информацию об ошибке
------------------------------------

Минимум:

```csharp
public static Exception? InitializationError { get; private set; }
```

```csharp
catch (Exception ex)
{
    InitializationError = ex;
    throw;
}
```

Это удобно для UI и диагностики.

* * *

9\. Краткое резюме
------------------

*   Bootstrap = **атомарная операция**
*   Ошибка → **инициализация считается проваленной**
*   Частично инициализированное состояние запрещено
*   Решение об «игнорировании» ошибки — **явное**
*   Ответственность за реакцию — у адаптера (nanoCAD / console)

* * *

Если хочешь, следующим шагом можем:

*   ввести `BootstrapResult`
*   или сделать «мягкий bootstrap» для console / tests

## Prompt:
команды не должны регистрирова
Как это реализовать?

## Response:
В nanoCAD это решается **на уровне точки входа плагина**, а не внутри команд.  
Ключевая идея: **команды регистрируются только после успешного bootstrap**.

Ниже — строгая, рабочая схема.

* * *

1\. Где вообще регистрируются команды
-------------------------------------

Обычно:

*   `IExtensionApplication.Initialize()`
*   или метод, вызываемый из `Init()` адаптера

**Именно там** принимается решение: регистрировать команды или нет.

* * *

2\. Базовый шаблон инициализации nanoCAD
----------------------------------------

```csharp
public class SpecSpdsPlugin : IExtensionApplication
{
    public void Initialize()
    {
        try
        {
            CoreBootstrapper.Initialize("SpecSPDS.NanoCAD");

            CommandRegistrar.RegisterAll();
        }
        catch (Exception ex)
        {
            Application.ShowNotification(
                "SpecSPDS не загружен.\n" + ex.Message);
        }
    }

    public void Terminate()
    {
    }
}
```

**Если bootstrap упал — `RegisterAll()` не вызывается.**

* * *

3\. Регистрация команд — отдельный шаг
--------------------------------------

❌ Плохо:

```csharp
[CommandMethod("SPEC")]
public void SpecCommand()
{
}
```

Команда будет зарегистрирована **всегда**.

* * *

### ✔ Правильный вариант — централизованный регистратор

```csharp
public static class CommandRegistrar
{
    public static void RegisterAll()
    {
        Register(typeof(SpecCommands));
    }

    private static void Register(Type type)
    {
        foreach (var method in type.GetMethods())
        {
            var attr = method.GetCustomAttribute<CommandMethodAttribute>();
            if (attr == null)
                continue;

            CommandManager.RegisterCommand(
                attr.Name,
                () => method.Invoke(null, null));
        }
    }
}
```

> Механизм регистрации зависит от nanoCAD API, но принцип один:  
> **явная регистрация после bootstrap**.

* * *

4\. Если nanoCAD регистрирует команды автоматически
---------------------------------------------------

(как AutoCAD через `[CommandMethod]`)

Тогда **физически запретить регистрацию нельзя**, но можно:

### 4.1. Блокировать выполнение команд

```csharp
[CommandMethod("SPEC")]
public void SpecCommand()
{
    if (!CoreBootstrapper.IsInitialized)
    {
        Application.ShowNotification(
            "SpecSPDS не инициализирован");
        return;
    }

    // нормальная работа
}
```

Это **минимальный допустимый вариант**, но не идеальный.

* * *

5\. Лучшее решение для nanoCAD
------------------------------

### 5.1. Адаптер = хозяин команд

```
SpecSPDS.Core        — логика, сервисы, bootstrap
SpecSPDS.NanoCAD     — команды и UI
```

*   команды **живут только в адаптере**
*   адаптер решает, регистрировать их или нет
*   Core не знает о командах

* * *

6\. Архитектурный принцип
-------------------------

| Вопрос | Ответ |
| --- | --- |
| Кто решает, можно ли работать | Bootstrapper |
| Кто регистрирует команды | Адаптер |
| Где ловятся ошибки | Адаптер |
| Core знает о nanoCAD | ❌ нет |
| nanoCAD знает о Core | ✔ да |

* * *

7\. Резюме
----------

1.  Команды регистрируются **после успешного bootstrap**
2.  Bootstrap вызывается **в Initialize плагина**
3.  Если bootstrap упал → команды не регистрируются
4.  Если API не позволяет — команды проверяют `IsInitialized`
5.  Регистрация команд — ответственность адаптера

* * *

Если хочешь, дальше можем:

*   разобрать конкретный nanoCAD API регистрации команд
*   сделать `CommandGuard`
*   или показать схему для console / unit tests

## Prompt:
Bootstrap это сервис, инфраструктура или ....

## Response:
Коротко: **bootstrap — это не сервис и не бизнес-логика**.  
Это **механизм инициализации инфраструктуры приложения**.

Ниже — точная классификация без размытых формулировок.

* * *

1\. Что такое Bootstrap по сути
-------------------------------

**Bootstrap** — это:

> **координатор старта приложения**, который подготавливает инфраструктурную среду для работы Core.

Он:

*   не предоставляет функциональность
*   не используется в ходе работы приложения
*   выполняется **один раз**
*   управляет порядком инициализации

* * *

2\. Чёткая классификация
------------------------

### ❌ Не сервис

Сервис:

*   живёт всё время работы
*   имеет API
*   используется многократно

Bootstrap:

*   выполняется один раз
*   не вызывается из бизнес-кода
*   не участвует в логике

* * *

### ❌ Не инфраструктура напрямую

Инфраструктура — это:

*   `AppPaths`
*   `Settings`
*   `Logging`
*   `Persistence`

Bootstrap **не инфраструктура**, а **инициализатор инфраструктуры**.

* * *

### ✔ Правильный термин

**Bootstrapper / Composition Root**

> **Composition Root** — место, где создаются, связываются и конфигурируются все инфраструктурные элементы приложения.

В .NET архитектуре это устоявшийся термин.

* * *

3\. Роль Bootstrap в слоях
--------------------------

```
[ Adapter / Host ]
        |
        v
[ Bootstrapper ]   ← orchestration
        |
        v
[ Infrastructure ]
        |
        v
[ Core / Domain ]
```

Bootstrap стоит **между хостом и Core**.

* * *

4\. Что Bootstrap делает
------------------------

✔ допустимо:

*   вычислить product / environment
*   инициализировать пути
*   загрузить настройки
*   настроить логирование
*   зафиксировать состояние старта

❌ недопустимо:

*   выполнять бизнес-логику
*   содержать команды
*   обращаться к UI
*   хранить состояние работы

* * *

5\. Куда его относить в проекте
-------------------------------

### Каталог

```text
SpecSPDS.Core
 ├─ Bootstrap
 │   └─ CoreBootstrapper.cs
 ├─ Infrastructure
 │   ├─ AppPaths.cs
 │   ├─ AppSettings.cs
 │   └─ Logging
 │       └─ LogBootstrapper.cs
```

**Не**:

*   `Services`
*   `Helpers`
*   `Utils`

* * *

6\. Почему Bootstrap — отдельная сущность
-----------------------------------------

Потому что он:

*   знает **слишком много**
*   нарушает DI-чистоту (и это нормально)
*   существует только при старте
*   не должен «протекать» в остальной код

* * *

7\. Ответ в одной строке
------------------------

> **Bootstrap — это Composition Root / Initializer инфраструктуры, а не сервис и не часть Core-логики.**

Если нужно — дальше можно:

*   сопоставить с DDD
*   разобрать DI vs static bootstrap
*   показать вариант с `IHost` / `GenericHost`

## Prompt:
Bootstrap
Полный код, все что было выше

## Response:
Ниже — **цельный, согласованный набор классов**, без противоречий, ровно по тем решениям, которые мы обсуждали.  
Это **минимально достаточная, архитектурно корректная реализация Bootstrap** для Core + nanoCAD-адаптера.

* * *

1\. Core — Bootstrap
====================

`Core/Bootstrap/CoreBootstrapper.cs`
------------------------------------

```csharp
using System;

namespace SpecSPDS.Core.Bootstrap
{
    /// <summary>
    /// Composition Root Core.
    /// Инициализирует инфраструктуру Core.
    /// </summary>
    public static class CoreBootstrapper
    {
        public static bool IsInitialized { get; private set; }
        public static Exception InitializationError { get; private set; }

        public static void Initialize(string product)
        {
            if (IsInitialized)
                return;

            try
            {
                AppPaths.Initialize(product);
                AppPaths.Ensure();

                AppSettings.Initialize(AppPaths.ConfigFile);

                LogBootstrapper.Initialize(
                    AppPaths.LogDir,
                    AppPaths.NLogConfigFile);

                IsInitialized = true;
            }
            catch (Exception ex)
            {
                InitializationError = ex;
                IsInitialized = false;
                throw;
            }
        }
    }
}
```

* * *

2\. Core — Infrastructure / Paths
=================================

`Core/Infrastructure/AppPaths.cs`
---------------------------------

```csharp
using System;
using System.IO;

namespace SpecSPDS.Core
{
    public static class AppPaths
    {
        private static bool _initialized;

        public static string Product { get; private set; }

        public static string BaseDir { get; private set; }
        public static string ConfigDir { get; private set; }
        public static string LogDir { get; private set; }

        public static string ConfigFile => Path.Combine(ConfigDir, "app.config");
        public static string NLogConfigFile => Path.Combine(BaseDir, "nlog.config");

        public static void Initialize(string product)
        {
            if (_initialized)
                return;

            if (string.IsNullOrWhiteSpace(product))
                throw new ArgumentException(nameof(product));

            Product = product;

            BaseDir = Path.Combine(
                Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData),
                product);

            ConfigDir = Path.Combine(BaseDir, "config");
            LogDir = Path.Combine(BaseDir, "logs");

            _initialized = true;
        }

        public static void Ensure()
        {
            EnsureInitialized();

            Directory.CreateDirectory(BaseDir);
            Directory.CreateDirectory(ConfigDir);
            Directory.CreateDirectory(LogDir);
        }

        private static void EnsureInitialized()
        {
            if (!_initialized)
                throw new InvalidOperationException("AppPaths not initialized");
        }
    }
}
```

* * *

3\. Core — Infrastructure / Settings
====================================

`Core/Infrastructure/AppSettings.cs`
------------------------------------

```csharp
using System.IO;
using System.Xml.Serialization;

namespace SpecSPDS.Core
{
    public static class AppSettings
    {
        private static readonly XmlSerializer _serializer =
            new XmlSerializer(typeof(ApplicationSettings));

        private static string _configPath;

        public static ApplicationSettings Current { get; private set; }

        public static void Initialize(string configPath)
        {
            _configPath = configPath;
            Load();
        }

        public static void Load()
        {
            if (File.Exists(_configPath))
            {
                using var fs = File.OpenRead(_configPath);
                Current = (ApplicationSettings)_serializer.Deserialize(fs);
            }
            else
            {
                ResetToDefault();
            }

            Save(); // фиксация новых свойств
        }

        public static void Save()
        {
            var dir = Path.GetDirectoryName(_configPath);
            Directory.CreateDirectory(dir);

            using var fs = File.Create(_configPath);
            _serializer.Serialize(fs, Current);
        }

        public static void ResetToDefault()
        {
            Current = new ApplicationSettings();
        }
    }
}
```

* * *

`Core/Infrastructure/ApplicationSettings.cs`
--------------------------------------------

```csharp
namespace SpecSPDS.Core
{
    public class ApplicationSettings
    {
        public string ApplicationName { get; set; } = "SpecSPDS";

        public string Guid { get; set; } =
            "00000001-0014-aaaa-aaaa-050b00000000";

        public bool IsSpec { get; set; } = true;
    }
}
```

* * *

4\. Core — Infrastructure / Logging
===================================

`Core/Infrastructure/Logging/LogBootstrapper.cs`
------------------------------------------------

```csharp
using System.IO;
using NLog;
using NLog.Config;

namespace SpecSPDS.Core
{
    public static class LogBootstrapper
    {
        public static void Initialize(string logDir, string nlogConfigPath)
        {
            if (!File.Exists(nlogConfigPath))
                throw new FileNotFoundException("nlog.config not found", nlogConfigPath);

            LogManager.Configuration =
                new XmlLoggingConfiguration(nlogConfigPath, true);

            LogManager.Configuration.Variables["logDir"] = logDir;
            LogManager.ReconfigExistingLoggers();
        }
    }
}
```

* * *

5\. nanoCAD Adapter — Bootstrap entry point
===========================================

`SpecSPDS.NanoCAD/NanoCadBootstrapper.cs`
-----------------------------------------

```csharp
using SpecSPDS.Core.Bootstrap;

namespace SpecSPDS.NanoCAD
{
    public static class NanoCadBootstrapper
    {
        public static void Initialize()
        {
            CoreBootstrapper.Initialize("SpecSPDS.NanoCAD");
        }
    }
}
```

* * *

6\. nanoCAD Entry Point
=======================

```csharp
public class Plugin : IExtensionApplication
{
    public void Initialize()
    {
        try
        {
            NanoCadBootstrapper.Initialize();
            CommandRegistrar.RegisterAll();
        }
        catch (Exception ex)
        {
            Application.ShowNotification(
                "SpecSPDS не загружен:\n" + ex.Message);
        }
    }

    public void Terminate() { }
}
```

* * *

7\. Использование в любом месте Core / команд
=============================================

```csharp
var settings = AppSettings.Current;
var logDir = AppPaths.LogDir;
```

Никаких передач, DI или сервис-локаторов не требуется.

* * *

8\. Архитектурный итог
======================

| Элемент | Роль |
| --- | --- |
| `CoreBootstrapper` | Composition Root |
| `AppPaths` | Infrastructure |
| `AppSettings` | Infrastructure |
| `LogBootstrapper` | Infrastructure |
| `NanoCadBootstrapper` | Host-specific bootstrap |
| Команды | Только в адаптере |

* * *

Если хочешь дальше:

*   убрать `static` и показать DI-версию
*   добавить режим `Console / Tests`
*   разобрать hot-reload настроек

## Prompt:
Инициализацию для nanocad.23.0

## Response:
Ниже — **конкретная, приземлённая инициализация именно для nanoCAD 23.0**, без абстракций.

Будем считать:

*   сборка: `SpecSPDS.NanoCAD.23.0.dll`
*   `nlog.config` лежит **рядом с DLL адаптера**
*   Core уже реализован, как выше

* * *

1\. Где выполняется инициализация в nanoCAD 23
==============================================

В nanoCAD 23 используется стандартный вход:

```csharp
Autodesk.AutoCAD.Runtime.IExtensionApplication
```

(в nanoCAD namespace может отличаться, но контракт тот же).

* * *

2\. Entry point адаптера nanoCAD 23
===================================

`SpecSPDS.NanoCAD.23/Plugin.cs`
-------------------------------

```csharp
using Autodesk.AutoCAD.Runtime;
using SpecSPDS.Core.Bootstrap;

[assembly: ExtensionApplication(typeof(SpecSPDS.NanoCAD23.Plugin))]

namespace SpecSPDS.NanoCAD23
{
    public class Plugin : IExtensionApplication
    {
        public void Initialize()
        {
            try
            {
                NanoCad23Bootstrapper.Initialize();

                CommandRegistrar.RegisterAll();
            }
            catch (Exception ex)
            {
                Autodesk.AutoCAD.ApplicationServices
                    .Application.ShowNotification(
                        "SpecSPDS не загружен.\n" + ex.Message);
            }
        }

        public void Terminate()
        {
        }
    }
}
```

* * *

3\. Bootstrapper адаптера nanoCAD 23
====================================

`SpecSPDS.NanoCAD.23/NanoCad23Bootstrapper.cs`
----------------------------------------------

```csharp
using System.IO;
using System.Reflection;
using SpecSPDS.Core.Bootstrap;

namespace SpecSPDS.NanoCAD23
{
    /// <summary>
    /// Bootstrapper хоста nanoCAD 23.
    /// </summary>
    public static class NanoCad23Bootstrapper
    {
        public static void Initialize()
        {
            string product = "SpecSPDS.NanoCAD.23.0";

            string adapterDir = GetAdapterDirectory();

            // nlog.config лежит рядом с dll адаптера
            AppPaths.Initialize(product);
            AppPaths.Ensure();

            CopyNLogConfigIfNeeded(adapterDir);

            CoreBootstrapper.Initialize(product);
        }

        private static string GetAdapterDirectory()
        {
            return Path.GetDirectoryName(
                Assembly.GetExecutingAssembly().Location);
        }

        private static void CopyNLogConfigIfNeeded(string adapterDir)
        {
            string source = Path.Combine(adapterDir, "nlog.config");
            string target = AppPaths.NLogConfigFile;

            if (!File.Exists(source))
                throw new FileNotFoundException(
                    "nlog.config not found near adapter", source);

            if (!File.Exists(target))
                File.Copy(source, target);
        }
    }
}
```

> Обрати внимание:  
> **Core не знает, где лежит nlog.config** — это забота адаптера.

* * *

4\. Почему так, а не иначе
==========================

### ❌ Не в Core

*   Core не знает про файловую структуру nanoCAD
*   Core не знает про версии 23 / 26
*   Core не знает про расположение DLL

### ✔ В адаптере

*   адаптер знает свой `Assembly.Location`
*   адаптер знает версию хоста
*   адаптер знает, как развёрнут плагин

* * *

5\. Регистрация команд (только после bootstrap)
===============================================

```csharp
public static class CommandRegistrar
{
    public static void RegisterAll()
    {
        // регистрация команд nanoCAD
    }
}
```

Если `Initialize()` упал — **команды не регистрируются**.

* * *

6\. Использование в любой команде nanoCAD
=========================================

```csharp
[CommandMethod("SPEC")]
public void SpecCommand()
{
    var settings = AppSettings.Current;
    var logDir = AppPaths.LogDir;

    // нормальная работа
}
```

* * *

7\. Что в итоге происходит при старте nanoCAD 23
================================================

1.  nanoCAD загружает `SpecSPDS.NanoCAD.23.0.dll`
2.  Вызывается `Plugin.Initialize()`
3.  Выполняется `NanoCad23Bootstrapper.Initialize()`
4.  Настраиваются пути, логирование, настройки
5.  Регистрируются команды
6.  Плагин готов к работе

* * *

Коротко
-------

*   **Bootstrap всегда стартует из адаптера**
*   **Версия nanoCAD → свой bootstrapper**
*   Core остаётся чистым
*   `nlog.config` ищется рядом с DLL адаптера

Если нужно — могу показать:

*   вариант для nanoCAD 26
*   общий bootstrapper с параметром версии
*   fallback, если `nlog.config` отсутствует

## Prompt:
 В appaths logs нужен один раз для настройки логера, какой смысл делать его Статик?

## Response:
Хороший вопрос. Он как раз про **границу допустимого static**.

Коротко:  
**`AppPaths` статичен не из-за логгера, а из-за природы самих путей.**

Развернуто — ниже.

* * *

1\. Что такое `AppPaths` по смыслу
----------------------------------

`AppPaths` — это:

*   **детерминированная функция от `product`**
*   глобальная для процесса
*   неизменяемая после старта

```text
(product) → { BaseDir, ConfigDir, LogDir }
```

Это **не сервис**, а **константное окружение выполнения**.

* * *

2\. Почему static здесь оправдан
--------------------------------

### 2.1. Пути — не зависимость, а среда

Пути:

*   не имеют поведения
*   не имеют состояния жизненного цикла
*   не должны подменяться в рантайме

Это аналог:

*   `Environment.CurrentDirectory`
*   `AppContext.BaseDirectory`

Они **всегда глобальны**.

* * *

3\. “Но логгеру нужен LogDir только один раз”
---------------------------------------------

Верно.  
Но это **не аргумент против static**, потому что:

*   логгер — _потребитель_
*   `AppPaths` — _источник истины_

`LogDir` может понадобиться:

*   логгеру
*   дампам
*   экспорту
*   диагностике
*   UI («открыть папку логов»)

* * *

4\. Альтернатива: не-static (и почему хуже)
-------------------------------------------

### Вариант без static

```csharp
class AppPaths
{
    public string LogDir { get; }
}
```

Тогда нужно:

*   хранить экземпляр
*   передавать в каждый сервис
*   следить за временем жизни
*   защищаться от `null`

Для **неизменяемых глобальных значений** это избыточно.

* * *

5\. Когда static — плохая идея
------------------------------

Static — зло, когда:

| Ситуация | Почему |
| --- | --- |
| Данные меняются | race conditions |
| Есть несколько контекстов | тесты ломаются |
| Есть scoped lifetime | DI конфликт |
| Это бизнес-логика | нарушает SRP |

`AppPaths` не попадает ни в один пункт.

* * *

6\. Почему не положить LogDir прямо в LogBootstrapper
-----------------------------------------------------

Потому что:

*   логгер — частная инфраструктура
*   пути — общая инфраструктура
*   логгер **не должен быть источником путей**

```text
AppPaths → LogBootstrapper
      ↘ другие подсистемы
```

* * *

7\. Как сделать static «правильно»
----------------------------------

Ты уже близко к идеалу, но формализуем:

```csharp
public static class AppPaths
{
    public static bool IsInitialized { get; private set; }

    public static string LogDir { get; private set; }

    public static void Initialize(string product)
    {
        if (IsInitialized)
            return;

        // вычисление
        IsInitialized = true;
    }
}
```

*   инициализация **один раз**
*   после — только чтение
*   без сеттеров
*   без мутаций

* * *

8\. Короткий ответ
------------------

> **`AppPaths` статичен не ради логгера, а потому что пути — это глобальное, неизменяемое окружение приложения.**

Если хочешь:

*   покажу DI-версию и где она оправдана
*   покажу, как упростить `AppPaths` ещё сильнее
*   разберём, где static действительно вреден

## Prompt:
Я хочу для ui сообщений, логеров....  использовать асембли свойства сборки, продукт, описание, автор, 
Как это лучше сделать?

## Response:
Правильный подход — **читать metadata сборки один раз в адаптере** и дальше использовать **единый объект “ProductInfo”**.  
Не тянуть `Assembly` по всему коду и не читать атрибуты «на лету».

Ниже — архитектурно корректное решение.

* * *

1\. Что именно ты хочешь использовать
-------------------------------------

Из `Assembly`:

*   Product (`AssemblyProduct`)
*   Description (`AssemblyDescription`)
*   Company / Author
*   Version
*   Title

Это **идентичность продукта**, а не настройки.

* * *

2\. Где это должно жить
-----------------------

❌ Не в Core бизнес-логике  
❌ Не в UI  
❌ Не в логгере

✔ В инфраструктуре  
✔ Инициализируется в bootstrap

* * *

3\. Класс-модель: `ProductInfo`
-------------------------------

### Core / Infrastructure / Product

```csharp
namespace SpecSPDS.Core.Infrastructure.Product
{
    public sealed class ProductInfo
    {
        public string Product { get; init; }
        public string Title { get; init; }
        public string Description { get; init; }
        public string Company { get; init; }
        public string Version { get; init; }
    }
}
```

Immutable. Без логики.

* * *

4\. Получение из Assembly (в адаптере)
--------------------------------------

### nanoCAD адаптер знает свою сборку — **Core нет**

```csharp
using System.Reflection;
using SpecSPDS.Core.Infrastructure.Product;

internal static class ProductInfoFactory
{
    public static ProductInfo FromAssembly(Assembly assembly)
    {
        return new ProductInfo
        {
            Product = assembly.GetCustomAttribute<AssemblyProductAttribute>()?.Product,
            Title = assembly.GetCustomAttribute<AssemblyTitleAttribute>()?.Title,
            Description = assembly.GetCustomAttribute<AssemblyDescriptionAttribute>()?.Description,
            Company = assembly.GetCustomAttribute<AssemblyCompanyAttribute>()?.Company,
            Version = assembly.GetName().Version?.ToString()
        };
    }
}
```

* * *

5\. Передача в CoreBootstrapper
-------------------------------

### CoreBootstrapper — принимает данные, не добывает их

```csharp
public static class CoreBootstrapper
{
    public static ProductInfo ProductInfo { get; private set; }

    public static void Initialize(ProductInfo productInfo)
    {
        ProductInfo = productInfo 
            ?? throw new ArgumentNullException(nameof(productInfo));

        AppPaths.Initialize(productInfo.Product);
        AppPaths.Ensure();

        AppSettings.Initialize(AppPaths.ConfigFile);

        LogBootstrapper.Initialize(
            AppPaths.LogDir,
            AppPaths.NLogConfigFile);
    }
}
```

* * *

6\. Инициализация в nanoCAD
---------------------------

```csharp
public static class NanoCad23Bootstrapper
{
    public static void Initialize()
    {
        var productInfo =
            ProductInfoFactory.FromAssembly(
                Assembly.GetExecutingAssembly());

        CoreBootstrapper.Initialize(productInfo);
    }
}
```

* * *

7\. Использование в UI / логах
------------------------------

### UI

```csharp
var info = CoreBootstrapper.ProductInfo;

Application.ShowNotification(
    $"{info.Title}\n" +
    $"{info.Description}\n" +
    $"Версия: {info.Version}");
```

* * *

### NLog (`nlog.config`)

```xml
<variable name="product" value="${event-properties:item=product}" />
```

или программно:

```csharp
MappedDiagnosticsLogicalContext.Set(
    "product", CoreBootstrapper.ProductInfo.Product);
```

* * *

8\. Почему это лучше, чем читать Assembly везде
-----------------------------------------------

| Подход | Проблема |
| --- | --- |
| `Assembly.GetExecutingAssembly()` в Core | ломает тесты |
| Чтение атрибутов в логгере | скрытая зависимость |
| Static AssemblyInfo | трудно переиспользовать |

* * *

9\. Связь с AppPaths и Settings
-------------------------------

*   `ProductInfo.Product` → `AppPaths`
*   `ProductInfo` **не сохраняется в settings**
*   Settings — изменяемы
*   ProductInfo — идентичность сборки

* * *

10\. Итог
---------

**Лучший паттерн:**

```
Assembly (adapter)
   ↓
ProductInfoFactory
   ↓
CoreBootstrapper.Initialize(ProductInfo)
   ↓
Global read-only access
```

Это:

*   тестируемо
*   явно
*   без утечек зависимостей
*   масштабируется на nanoCAD 23 / 26 / Console

Если хочешь — могу:

*   связать это с NLog layout
*   добавить `ProductInfo` в exception-report
*   показать версию без static

## Prompt:
Логер настраивать в core или адаптере?

## Response:
Короткий ответ: **настраивать логер нужно в адаптере**, а **Core должен только пользоваться логированием**.

Ниже — строгое обоснование и правильная схема.

* * *

1\. Разделение ответственности
------------------------------

### Core

*   не знает, **где** лежит `nlog.config`
*   не знает, **какая** файловая система доступна
*   не знает, **в каком хосте** он запущен (nanoCAD / console / tests)
*   не должен зависеть от NLog как библиотеки (идеально)

### Адаптер (nanoCAD / console)

*   знает свою `Assembly`
*   знает расположение DLL
*   знает правила деплоя
*   знает требования хоста

➡ **Поэтому конфигурация логгера — ответственность адаптера**

* * *

2\. Что именно делает адаптер
-----------------------------

Адаптер:

1.  находит `nlog.config`
2.  решает, копировать ли его в AppData
3.  вызывает конфигурацию логгера
4.  передаёт Core уже готовое окружение

* * *

3\. Как тогда быть с `LogBootstrapper` в Core?
----------------------------------------------

### Правильная роль `LogBootstrapper` в Core

`LogBootstrapper` **не должен знать про файлы и Assembly**.

Он может:

*   принять уже подготовленную конфигурацию
*   или вообще не существовать

### Вариант A (рекомендуемый)

**Вся настройка NLog — в адаптере**

```csharp
// NanoCAD adapter
LogManager.Configuration =
    new XmlLoggingConfiguration(nlogConfigPath);
```

Core просто:

```csharp
private static readonly Logger Log =
    LogManager.GetCurrentClassLogger();
```

* * *

### Вариант B (допустимый компромисс)

Core содержит `LogBootstrapper`,  
но **адаптер передаёт ему всё необходимое**:

```csharp
LogBootstrapper.Initialize(new LogInitOptions
{
    ConfigFile = nlogConfigPath,
    LogDir = AppPaths.LogDir,
    Product = productInfo.Product
});
```

Core **не вычисляет** пути.

* * *

4\. Почему нельзя конфигурировать логер в Core
----------------------------------------------

### 4.1. Core становится зависимым от среды

```csharp
Assembly.GetExecutingAssembly() // ❌
Environment.SpecialFolder       // ❌
```

Это:

*   ломает тесты
*   мешает консольному хосту
*   делает Core не переиспользуемым

* * *

### 4.2. Невозможно иметь разные политики логирования

| Хост | Логи |
| --- | --- |
| nanoCAD | AppData |
| Console | ./logs |
| Tests | InMemory |

Если логер настраивает Core — все хосты одинаковые.

* * *

5\. Правильная схема (рекомендованная)
--------------------------------------

```
nanoCAD Adapter
 ├─ Resolve ProductInfo
 ├─ Resolve AppPaths
 ├─ Configure NLog
 └─ CoreBootstrapper.Initialize(...)
```

```
Core
 ├─ AppSettings
 ├─ AppPaths (данные)
 └─ Business logic (LogManager.GetLogger)
```

* * *

6\. Как Core логирует, не зная про NLog
---------------------------------------

Минимум допустимого:

```csharp
using NLog;

internal static class Log
{
    public static Logger For<T>() =>
        LogManager.GetLogger(typeof(T).FullName);
}
```

Или даже интерфейс, если пойдёшь дальше.

* * *

7\. Короткий итог
-----------------

> **Логгер конфигурирует хост (адаптер),  
> Core — только пишет логи.**

Это:

*   соответствует Clean Architecture
*   масштабируется
*   не ломает тестирование

Если хочешь — могу:

*   показать полную схему для nanoCAD 26
*   убрать NLog из Core совсем
*   или сделать fallback-логгер

## Prompt:
Но ведь логер не зависит от адаптера, как то когда тестировать без cad?

## Response:
Это ключевой вопрос.  
Ответ не «да/нет», а **чёткое разделение уровней зависимости**.

* * *

Коротко
-------

*   **Логирование как концепция** — не зависит от адаптера
*   **Конфигурация конкретного логгера (NLog)** — зависит от хоста
*   **Core должен уметь работать без CAD и без NLog**

* * *

1\. Правильная формула зависимости
----------------------------------

> **Core зависит от абстракции логирования,  
> адаптер — от конкретной реализации (NLog).**

Это классическое правило Clean Architecture.

* * *

2\. Что это значит на практике
------------------------------

### Core:

*   не знает про `nlog.config`
*   не знает про файлы
*   не знает про nanoCAD
*   **может логировать**

### Адаптер / Tests / Console:

*   решает _как_ логировать
*   решает _куда_ логировать
*   подключает NLog / Serilog / Memory

* * *

3\. Минимальная абстракция логирования в Core
---------------------------------------------

### Core / Abstractions / Logging

```csharp
namespace SpecSPDS.Core.Logging
{
    public interface IAppLogger
    {
        void Info(string message);
        void Warn(string message);
        void Error(Exception ex, string message);
    }
}
```

* * *

4\. Использование в Core (без NLog)
-----------------------------------

```csharp
public class SpecService
{
    private readonly IAppLogger _log;

    public SpecService(IAppLogger log)
    {
        _log = log;
    }

    public void Run()
    {
        _log.Info("Start");
    }
}
```

* * *

5\. Реализация для NLog (в адаптере)
------------------------------------

### SpecSPDS.NanoCAD / Logging

```csharp
using NLog;
using SpecSPDS.Core.Logging;

internal sealed class NLogLogger : IAppLogger
{
    private readonly Logger _logger;

    public NLogLogger(string name)
    {
        _logger = LogManager.GetLogger(name);
    }

    public void Info(string message) =>
        _logger.Info(message);

    public void Warn(string message) =>
        _logger.Warn(message);

    public void Error(Exception ex, string message) =>
        _logger.Error(ex, message);
}
```

* * *

6\. А где взять `IAppLogger`?
-----------------------------

### В bootstrap адаптера

```csharp
var logger = new NLogLogger("SpecSPDS");
CoreBootstrapper.Initialize(productInfo, logger);
```

* * *

7\. А для тестов?
-----------------

### Тестовый логгер без CAD и без NLog

```csharp
public sealed class TestLogger : IAppLogger
{
    public readonly List<string> Messages = new();

    public void Info(string message) =>
        Messages.Add(message);
}
```

```csharp
CoreBootstrapper.Initialize(productInfo, new TestLogger());
```

* * *

8\. Если не хочешь DI
---------------------

Допустимый компромисс:

```csharp
public static class Log
{
    public static IAppLogger Current { get; set; }
}
```

Адаптер задаёт:

```csharp
Log.Current = new NLogLogger("SpecSPDS");
```

Core использует:

```csharp
Log.Current.Info("...");
```

* * *

9\. Почему так лучше, чем «логер в Core»
----------------------------------------

| Вариант | Проблема |
| --- | --- |
| Core настраивает NLog | ломает тесты |
| Core знает про файлы | зависит от ОС |
| Core знает про CAD | нарушает слои |
| Абстракция | масштабируется |

* * *

10\. Итог в одной строке
------------------------

> **Логирование — кросс-срез,  
> Core знает интерфейс,  
> хост (адаптер / тесты / консоль) — реализацию.**

Если хочешь, следующим шагом можем:

*   связать это с твоим текущим `NLog.GetLogger`
*   показать, как внедрить без DI-контейнера
*   сделать fallback, если логгер не передан

## Prompt:
1

## Response:
Ок. **Вариант 1 — связать с твоим текущим `NLog.GetLogger()`**, без DI-контейнера и без переписывания Core.

Ниже — **минимальный, практичный паттерн**, который:

*   позволяет тестировать Core без CAD
*   не тащит NLog внутрь Core-логики
*   не ломает привычное `LogManager.GetLogger(...)`

* * *

1\. Абстракция в Core (тонкая)
------------------------------

### `Core/Logging/AppLog.cs`

```csharp
namespace SpecSPDS.Core.Logging
{
    public interface IAppLog
    {
        void Info(string message);
        void Warn(string message);
        void Error(string message);
        void Error(System.Exception ex, string message);
    }
}
```

* * *

2\. Глобальная точка доступа (контролируемый static)
----------------------------------------------------

### `Core/Logging/Log.cs`

```csharp
namespace SpecSPDS.Core.Logging
{
    /// <summary>
    /// Глобальный логгер Core.
    /// Инициализируется хостом.
    /// </summary>
    public static class Log
    {
        public static IAppLog Current { get; private set; }

        public static void Initialize(IAppLog logger)
        {
            Current = logger ?? new NullLog();
        }

        private sealed class NullLog : IAppLog
        {
            public void Info(string message) { }
            public void Warn(string message) { }
            public void Error(string message) { }
            public void Error(System.Exception ex, string message) { }
        }
    }
}
```

➡ Core **никогда не падает**, даже если логер не задан.

* * *

3\. Использование в Core (как ты привык)
----------------------------------------

```csharp
using SpecSPDS.Core.Logging;

public class SpecService
{
    public void Run()
    {
        Log.Current.Info("Start SpecService");
    }
}
```

Без `Assembly`, без `NLog`, без CAD.

* * *

4\. Реализация через NLog (в адаптере)
--------------------------------------

### `SpecSPDS.NanoCAD/Logging/NLogAppLog.cs`

```csharp
using NLog;
using SpecSPDS.Core.Logging;

internal sealed class NLogAppLog : IAppLog
{
    private readonly Logger _logger;

    public NLogAppLog(string name)
    {
        _logger = LogManager.GetLogger(name);
    }

    public void Info(string message) =>
        _logger.Info(message);

    public void Warn(string message) =>
        _logger.Warn(message);

    public void Error(string message) =>
        _logger.Error(message);

    public void Error(System.Exception ex, string message) =>
        _logger.Error(ex, message);
}
```

* * *

5\. Инициализация в bootstrap адаптера
--------------------------------------

### `NanoCad23Bootstrapper`

```csharp
public static class NanoCad23Bootstrapper
{
    public static void Initialize()
    {
        // 1. Конфигурируем NLog (nlog.config)
        ConfigureNLog();

        // 2. Подключаем логгер в Core
        Log.Initialize(new NLogAppLog("SpecSPDS"));

        // 3. Core bootstrap
        CoreBootstrapper.Initialize(productInfo);
    }
}
```

* * *

6\. Тесты (без CAD, без NLog)
-----------------------------

```csharp
public sealed class TestLog : IAppLog
{
    public readonly List<string> Messages = new();

    public void Info(string message) => Messages.Add(message);
    public void Warn(string message) => Messages.Add("W: " + message);
    public void Error(string message) => Messages.Add("E: " + message);
    public void Error(Exception ex, string message) =>
        Messages.Add("E: " + message + " " + ex.Message);
}
```

```csharp
Log.Initialize(new TestLog());
CoreBootstrapper.Initialize(productInfo);
```

* * *

7\. Почему это **правильный компромисс**
----------------------------------------

| Критерий | Результат |
| --- | --- |
| Core не знает про NLog | ✔ |
| nanoCAD решает конфигурацию | ✔ |
| Тесты без CAD | ✔ |
| Без DI-контейнера | ✔ |
| Без магии | ✔ |

* * *

8\. Важный архитектурный вывод
------------------------------

> **Static допустим только как “глобальный порт”**,  
> но не как конкретная реализация.

`Log.Current` — порт  
`NLogAppLog` — реализация

* * *

Если хочешь дальше:

*   сделать `Log.For<T>()`
*   связать `ProductInfo` с логгером
*   убрать static полностью и показать DI-версию

## Prompt:
Если все инициализации путей, продукт инфо вынести в core,  а из адаптера только передавать, specspds итд

## Response:
Да, **это допустимо и логически корректно**, но при **строгом условии**:  
Core **не добывает данные**, а **только принимает их**.

Ниже — финальная, непротиворечивая модель.

* * *

1\. Ключевой принцип
--------------------

> **Core инициализирует инфраструктуру,  
> адаптер поставляет входные данные среды.**

Это ровно та граница, которую ты ищешь.

* * *

2\. Что остаётся в адаптере
---------------------------

Адаптер:

*   знает `Assembly`
*   знает версию nanoCAD
*   знает расположение файлов
*   формирует **входные параметры**

```csharp
var productInfo = ProductInfoFactory.FromAssembly(
    Assembly.GetExecutingAssembly());
```

Адаптер **ничего не инициализирует** сам.

* * *

3\. Что делает Core
-------------------

Core:

*   инициализирует `AppPaths`
*   инициализирует `AppSettings`
*   инициализирует `Log` (через переданный логгер)
*   фиксирует состояние `IsInitialized`

Но:

*   Core **не читает Assembly**
*   Core **не ищет файлы**
*   Core **не знает хост**

* * *

4\. Финальный контракт Bootstrap
--------------------------------

### `CoreBootstrapOptions`

```csharp
public sealed class CoreBootstrapOptions
{
    public ProductInfo ProductInfo { get; init; }
    public IAppLog Logger { get; init; }
    public string NLogConfigPath { get; init; } // опционально
}
```

* * *

### `CoreBootstrapper` (Core)

```csharp
public static class CoreBootstrapper
{
    public static ProductInfo ProductInfo { get; private set; }
    public static bool IsInitialized { get; private set; }

    public static void Initialize(CoreBootstrapOptions options)
    {
        if (IsInitialized)
            return;

        ProductInfo = options.ProductInfo
            ?? throw new ArgumentNullException(nameof(options.ProductInfo));

        Log.Initialize(options.Logger);

        AppPaths.Initialize(ProductInfo.Product);
        AppPaths.Ensure();

        AppSettings.Initialize(AppPaths.ConfigFile);

        IsInitialized = true;
    }
}
```

* * *

5\. Адаптер nanoCAD (тонкий)
----------------------------

```csharp
public static class NanoCad23Bootstrapper
{
    public static void Initialize()
    {
        var options = new CoreBootstrapOptions
        {
            ProductInfo = ProductInfoFactory.FromAssembly(
                Assembly.GetExecutingAssembly()),

            Logger = new NLogAppLog("SpecSPDS")
        };

        CoreBootstrapper.Initialize(options);
    }
}
```

* * *

6\. Тесты без CAD
-----------------

```csharp
CoreBootstrapper.Initialize(new CoreBootstrapOptions
{
    ProductInfo = new ProductInfo
    {
        Product = "SpecSPDS.Tests",
        Version = "1.0"
    },
    Logger = new TestLog()
});
```

* * *

7\. Почему это **лучший баланс**
--------------------------------

| Критерий | Результат |
| --- | --- |
| Core не зависит от nanoCAD | ✔ |
| Core владеет инфраструктурой | ✔ |
| Адаптер минимальный | ✔ |
| Тесты простые | ✔ |
| Никаких скрытых зависимостей | ✔ |

* * *

8\. Ответ на твой вопрос напрямую
---------------------------------

> **Да, вынос инициализации в Core — правильный шаг**,  
> если адаптер **только передаёт данные**, а не содержит логику.

Это и есть **чистый Composition Root**.

* * *

Если хочешь:

*   ещё сильнее упростить API bootstrap
*   убрать static полностью
*   показать эволюцию в DI-хост



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)