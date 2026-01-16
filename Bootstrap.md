# Bootstrap
User
NanoCad
Класс инициализации nlog  в init или может лучше отдельный метод?
Загрузка nlog.config
Задать пути к логам appdata/addonName/logs
ChatGPT
Ниже — практичная схема для **nanoCAD-плагина** без избыточной архитектуры.

---

## 1. Где инициализировать NLog

### Рекомендация
**Отдельный статический класс + явный метод `Initialize()`**, вызываемый из `Init()` плагина.

**Почему не прямо в `Init()`**
- `Init()` должен быть минимальным
- логгер часто нужен **до** основной инициализации (ошибки конфигурации, пути, версии)
- удобно переиспользовать в тестах и других хостах

---

## 2. Структура

```text
Addon
 ├─ Logging
 │   └─ LogBootstrapper.cs
 ├─ Init.cs   (IExtensionApplication / CommandClass)
 └─ nlog.config (в ресурсах или рядом со сборкой)
```

---

## 3. Пример класса инициализации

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

---

## 4. Вызов из nanoCAD `Init()`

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

---

## 5. `nlog.config` с путём в AppData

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

---

## 6. Альтернатива: конфиг полностью из кода (редко нужно)

Используется, если:
- плагин поставляется без `nlog.config`
- нужна динамическая сборка targets

В nanoCAD обычно **избыточно**.

---

## 7. Частые ошибки

| Ошибка | Последствие |
|------|-------------|
| Задание переменных после загрузки `nlog.config` | Путь не применяется |
| Инициализация в каждом Command | Дублирование targets |
| Отсутствие `Shutdown()` | Потеря логов при async |
| Логи в `Program Files` | Нет прав записи |

---

## Итог

**Оптимальный вариант для nanoCAD**
- ✔ отдельный `LogBootstrapper`
- ✔ явный `Initialize()` из `Init()`
- ✔ путь: `%AppData%\<Addon>\logs`
- ✔ переменные задать **до** загрузки `nlog.config`

Если нужно — покажу вариант:
- под nanoCAD 23 / 26
- с async + fallback
- с выводом ошибок в `Application.ShowNotification()`
User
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
ChatGPT
Коротко: **разделить ответственность и пути**, но **иметь единый корень**.  
Использовать **один AppData-root**, от которого уже строятся *config* и *logs*.

---

## 1. Что сейчас не идеально

1. **Config и логи в одном файле/каталоге**
   - разные жизненные циклы
   - разные политики очистки
2. `SaveSettings()` вызывается в `LoadSettings()`
   - побочный эффект при чтении
3. Путь «зашит» в `AppSettings`
   - трудно переиспользовать (NLog, кэш, temp)

---

## 2. Рекомендуемая схема каталогов

```text
%AppData%
 └─ SpecSPDS
     ├─ config
     │   └─ app.config
     └─ logs
         └─ 2026-01-15.log
```

**Принцип**
- один корень → много подсистем
- никакой логики путей в бизнес-классах

---

## 3. Выделить единый `AppPaths`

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

---

## 4. Обновлённый `AppSettings` (корректная ответственность)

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
- нет логики путей внутри класса
- `Load()` **не имеет побочных эффектов**
- `Save()` вызывается осознанно

---

## 5. Использование того же пути в NLog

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

---

## 6. Итоговая рекомендация

| Вопрос | Ответ |
|------|------|
Один путь для всего? | ❌ нет |
Один корень AppData? | ✔ да |
Пути в `Settings`? | ❌ |
Отдельный `AppPaths`? | ✔ |
Использовать и для NLog? | ✔ |

---

## Минимальное правило
> **AppSettings — только данные**  
> **AppPaths — только пути**  
> **Init — только сборка системы**

Если нужно — покажу:
- версию с `Lazy<AppSettings>`
- потокобезопасный вариант
- авто-миграцию старого `SpecSPDS.config` без логов
User
Path.Combine(
                Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData),
                "SpecSPDS");
SpecSPDS заменить на Product из assembly
public static string ConfigFile =>
    Path.Combine(ConfigDir, "app.config");
app то же самое
ChatGPT
Решение корректное: **брать имя продукта из `Assembly`**, а не хардкодить строки. Ниже — практичный и устойчивый вариант.

---

## 1. Имя продукта из assembly (правильный источник)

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

---

## 2. Универсальный `AppPaths`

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

---

## 3. Что указать в `.csproj`

```xml
<PropertyGroup>
  <Product>SpecSPDS</Product>
</PropertyGroup>
```

или (если уже есть)

```xml
<AssemblyProduct>SpecSPDS</AssemblyProduct>
```

---

## 4. Почему **не** `Assembly.GetName().Name`

| Причина | Комментарий |
|------|-------------|
Версионность | `SpecSPDS.NCAD.26.0` |
Переименование DLL | ломает пути |
Тесты | другое имя сборки |

---

## 5. Замена `app.config`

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

---

## 6. Если несколько плагинов одного продукта

```csharp
Path.Combine(
    Environment.GetFolderPath(Environment.SpecialFolder.ApplicationData),
    AssemblyInfo.Product,
    Assembly.GetExecutingAssembly().GetName().Name);
```

---

## Итог

- ✔ `Product` — из `AssemblyProduct`
- ✔ единый корень `%AppData%\{Product}`
- ✔ имя конфига = имя продукта
- ❌ никаких строк `"SpecSPDS"` и `"app.config"` в коде

Если нужно — покажу вариант с `AssemblyCompany` или multi-product layout.
User
этот  код мы выполняем из core, а product в основной сборке
ChatGPT
Это нормальная ситуация. **Core не должен зависеть от основной сборки**, но **данные о продукте можно передать или корректно определить**. Ниже — варианты по возрастанию архитектурной чистоты.

---

## Вариант 1. Передать `Product` в Core при инициализации (**рекомендуется**)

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
- Core полностью независим
- легко тестировать
- нет reflection внутри Core

---

## Вариант 2. Передать `Assembly` (допустимо)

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

---

## Вариант 3. `GetEntryAssembly()` (**не рекомендую для nanoCAD**)

```csharp
Assembly.GetEntryAssembly()
```

❌ в плагинах часто `null`  
❌ хост — nanoCAD.exe, а не ваш продукт

---

## Вариант 4. Атрибут в Core (**плохая идея**)

Дублировать `<Product>` в Core-проекте —  
❌ рассинхронизация  
❌ ошибки при переименовании

---

## Минимально корректная архитектура

```text
Host (nanoCAD)
 ├─ знает Product
 ├─ вызывает Core.Initialize(product)
 │
Core
 ├─ не знает про nanoCAD
 └─ использует переданное имя
```

---

## Практический вывод

**Правильный ответ на ваш вопрос:**

> Код выполняется в Core, а Product в основной сборке  
→ **Product передаётся из основной сборки в Core при старте**

Это единственный вариант без скрытых зависимостей.

Если нужно — покажу:
- потокобезопасную инициализацию
- защиту от повторного вызова
- DI-вариант без static
User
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
ChatGPT
Ключевой момент: **`ApplicationSettings` — это данные**, он **не должен сам узнавать Product**.  
`Product` передаётся **снаружи** при инициализации и используется как **default**, а не как жёсткое значение.

---

## Правильная модель

- `ApplicationName` — **настройка**, сериализуемая в config
- `Product` — **идентичность приложения**, приходит из host-сборки
- связь: *при первом запуске* `ApplicationName = Product`

---

## 1. `ApplicationSettings` — без логики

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

---

## 2. Передача `Product` при старте (host → core)

### Init в основной сборке

```csharp
var product =
    Assembly.GetExecutingAssembly()
            .GetCustomAttribute<AssemblyProductAttribute>()!
            .Product;

CoreBootstrapper.Initialize(product);
```

---

## 3. `CoreBootstrapper` (одно место инициализации)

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

---

## 4. Почему именно так

| Вопрос | Ответ |
|-----|-----|
Почему не в конструкторе `ApplicationSettings` | Побочный эффект + сериализация |
Почему не static | Тестируемость |
Почему не всегда перезаписывать | Пользователь мог изменить |
Почему не тянуть `Assembly` | Core не знает про host |

---

## 5. Поведение по сценариям

| Сценарий | ApplicationName |
|-------|----------------|
Первый запуск | `Product` из assembly |
Обновление | сохранённое значение |
Переименование продукта | остаётся старое (осознанно) |
Сброс конфига | снова подставится `Product` |

---

## Минимальное правило

> **Product → передаётся**  
> **Settings → хранятся**  
> **Bootstrapper → связывает**

Если нужно — покажу вариант:
- с миграцией имени продукта
- с защитой от разных GUID
- с поддержкой нескольких хостов nanoCAD
User
Как сбросить settings на default?
ChatGPT
Ниже — **чёткая и безопасная схема сброса настроек** без скрытых эффектов.

---

## 1. Что считать “default”

**Default = новое состояние `ApplicationSettings`**,  
плюс обязательные значения, приходящие от host (`Product`, `Guid` и т.п.).

> Default **не** = “как в файле после первого запуска”.

---

## 2. Базовый способ (рекомендуемый)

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
- гарантированно чистое состояние
- файл сразу пересоздаётся
- логика в одном месте

---

## 3. Полный сброс (включая файл)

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
- менялась схема XML
- есть битые значения
- нужно «как с нуля»

---

## 4. Через `DefaultSettings` (если нужен шаблон)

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

---

## 5. Почему **не** так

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

---

## 6. Где вызывать сброс

| Сценарий | Место |
|------|------|
Кнопка «Сбросить» | UI / Command |
Ошибка десериализации | `catch` в `Load()` |
Миграция версии | Bootstrapper |

---

## 7. Минимальный контракт

```csharp
ResetToDefault(product)
```

> **Всегда передавать `product` извне**  
> Core сам его не вычисляет.

---

## Итог

**Правильный сброс**:
- создаёт новый `ApplicationSettings`
- подставляет `Product`
- пересохраняет файл

Если нужно — покажу:
- reset без сохранения
- reset с backup старого конфига
- reset по версии схемы
User
public static class AppPaths
Может product лучше в этом классе сделать публичным свойством?
Чтобы не передавать в ApplicationSettings?
ChatGPT
Коротко: **нет, не лучше**.  
Публичный `Product` в `AppPaths` — это **скрытая глобальная зависимость**.

Ниже — аргументация и корректная альтернатива.

---

## Почему **не стоит** делать `AppPaths.Product` публичным

### 1. Неявная связь
```csharp
settings.ApplicationName = AppPaths.Product;
```

- `ApplicationSettings` начинает **зависеть от инфраструктуры**
- невозможно понять, откуда пришло значение
- порядок инициализации становится критичным

---

### 2. Проблемы тестирования
```csharp
AppPaths.Initialize("SpecSPDS");
```
обязателен **в каждом тесте**, даже если тестируешь настройки.

---

### 3. Нарушение слоёв

```text
Settings (data)
 ↑
Infrastructure (paths)
```

Это обратная зависимость. Core «течёт» вверх.

---

### 4. Сложная эволюция
Сегодня `Product` = строка  
Завтра:
- multi-product
- разные host’ы
- профиль пользователя

С public static всё это ломается.

---

## Когда публичное свойство допустимо

Только если:

- это **чисто инфраструктурная информация**
- используется **только инфраструктурой**
- не влияет на бизнес-логику

`Product` этому **не соответствует** — это идентичность приложения.

---

## Правильная модель (чётко разделённая)

### 1. `AppPaths` — ТОЛЬКО пути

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

---

### 2. `CoreBootstrapper` — связывает

```csharp
settings.ApplyDefaults(product);
```

---

### 3. `ApplicationSettings` — ничего не знает про пути

```csharp
public void ApplyDefaults(string product)
{
    if (string.IsNullOrWhiteSpace(ApplicationName))
        ApplicationName = product;
}
```

---

## Если очень хочется избежать передачи параметра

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

---

## Итог (жёстко)

- ❌ `public static AppPaths.Product`
- ✔ `product` передаётся явно
- ✔ связывание в одном месте (`Bootstrapper`)
- ✔ Core остаётся предсказуемым

> Если убрать один параметр — появятся **10 неявных зависимостей**.

Если нужно — покажу DI-вариант или схему для нескольких плагинов одного Core.
User
связывание в одном месте (Bootstrapper)
В нем задаем пути и получаем настройки?
Или пути получаем независимо при инициализации?
ChatGPT
Короткий ответ: **да, в одном месте**, и **строго в правильном порядке**.  
`Bootstrapper` — это **точка сборки среды выполнения**.

---

## Роль `Bootstrapper`

`Bootstrapper` **не содержит логики**, он:
1. принимает данные от host
2. инициализирует инфраструктуру
3. связывает инфраструктуру и данные

---

## Правильный порядок инициализации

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

---

## Что именно делает `Bootstrapper`

### ✔ Делает
- инициализирует `AppPaths`
- гарантирует существование каталогов
- загружает настройки
- применяет значения по умолчанию (Product и т.п.)
- решает: сохранять или нет

### ❌ Не делает
- не хранит состояние
- не предоставляет глобальный доступ
- не используется после старта

---

## Пример `Bootstrapper`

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

---

## Почему **не** получать пути «независимо»

### ❌ Плохо
```csharp
var path = AppPaths.LogDir;
```
без `Initialize()` → неявная ошибка

### ✔ Хорошо
```csharp
Bootstrapper.Initialize(product);
```

- один вход
- один порядок
- один контракт

---

## Если разделять инициализацию

Допустимо **только** так:

```text
Init()
 ├─ AppPaths.Initialize(product)
 ├─ LogBootstrapper.Initialize()
 └─ CoreBootstrapper.InitializeSettings(product)
```

Но это хуже:
- выше риск нарушения порядка
- больше точек ответственности

---

## Минимальное правило

> **Все singletons и statics инициализируются в Bootstrapper**  
> **После — только используются**

---

## Итог

- ✔ Пути и настройки инициализируются **в одном Bootstrapper**
- ✔ Пути получаются **после** `AppPaths.Initialize`
- ❌ Никаких «самоинициализаций» внутри классов

Если нужно — могу нарисовать минимальную диаграмму зависимостей или показать вариант без static.
User
Как использовать Settings?
ChatGPT
Ниже — **чёткая и рабочая модель использования `Settings`** без расползания зависимостей.

---

## 1. Единственная точка жизни `Settings`

`Settings` **создаётся и загружается один раз** в `Bootstrapper`.

```csharp
CoreBootstrapper.Initialize(product);
```

После этого — **только чтение / осознанные изменения**.

---

## 2. Доступ к настройкам

### Вариант A (простой, допустим)

```csharp
var settings = CoreBootstrapper.Settings.Settings;
```

Использовать:
- в командах
- в сервисах Core
- в логике сбора данных

**Ограничение**: не вызывать до `Initialize`.

---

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

---

## 3. Чтение (основной сценарий)

```csharp
if (settings.IsSpec)
{
    CollectSpecMarkers(settings.MarkerName);
}
```

✔ без побочных эффектов  
✔ без сохранения

---

## 4. Изменение настроек

### Только через явный Save

```csharp
settings.MarkerName = "Спецификация (новая)";
CoreBootstrapper.Settings.Save();
```

> **Никогда не сохранять автоматически** при каждом изменении.

---

## 5. Когда сохранять

| Сценарий | Save |
|------|------|
UI «ОК» | ✔ |
UI «Применить» | ✔ |
Каждая команда | ❌ |
Чтение | ❌ |
Initialize | ✔ (один раз) |

---

## 6. Чего **не делать**

### ❌ Создавать `new AppSettings()`
— получишь второй конфиг.

### ❌ Хранить `ApplicationSettings` в static
— потеря контроля сохранения.

### ❌ Менять `Settings` в середине инициализации
— трудно отлаживать.

---

## 7. Минимальный контракт

```csharp
var cfg = CoreBootstrapper.Settings.Settings;
```

> **Один источник правды**.

---

## 8. Пример использования в команде nanoCAD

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

---

## Итог

- ✔ `Settings` живёт в `Bootstrapper`
- ✔ загружается один раз
- ✔ читается везде
- ✔ сохраняется явно

Если нужно — покажу:
- thread-safe вариант
- immutable snapshot
- передачу в сервисы без static
User
AppPaths.Initialize(product);
        AppPaths.Ensure();
Почему б не вызвать ensure из initialize?
ChatGPT
Короткий ответ: **можно**, но **по умолчанию лучше не делать**.  
Это вопрос **контракта и побочных эффектов**.

---

## Почему `Ensure()` обычно **не вызывают** из `Initialize()`

### 1. `Initialize()` должен быть *чистым*
```csharp
AppPaths.Initialize(product);
```

Смысл:
- зафиксировать **идентичность приложения**
- подготовить вычисляемые значения

**Без IO.**  
Создание каталогов = побочный эффект.

---

### 2. Не всегда нужны все каталоги
Примеры:
- тесты
- headless-режим
- утилиты миграции
- запуск без логирования

`Ensure()` создаёт **всё сразу**, даже если не используется.

---

### 3. Контроль порядка
```text
Initialize → вычисление путей
Ensure     → решение "где и когда писать"
```

Например:
- сначала изменить `LogDir`
- потом создать каталог
- потом инициализировать NLog

---

### 4. Повторные вызовы
`Initialize()` вызывается **один раз**.  
`Ensure()` может вызываться:
- условно
- повторно
- частично

Смешивание ломает эту модель.

---

## Когда **можно** объединить

Если соблюдены все условия:
- один host
- всегда нужен диск
- нет тестов без файловой системы

Тогда допустим упрощённый вариант:

```csharp
public static void Initialize(string product)
{
    _product = product;
    Ensure();
}
```

---

## Компромиссный вариант (часто лучший)

```csharp
public static void Initialize(string product, bool ensureDirectories)
{
    _product = product;

    if (ensureDirectories)
        Ensure();
}
```

Но это усложняет контракт.

---

## Рекомендованная практика

```csharp
// Bootstrapper
AppPaths.Initialize(product);
AppPaths.Ensure();

LogBootstrapper.Initialize(AppPaths.LogDir);
```

**Чётко читается**:
- что инициализация
- где IO
- в каком порядке

---

## Минимальное правило

> `Initialize()` — **настройка**  
> `Ensure()` — **побочный эффект**

Смешивать можно, но только осознанно.

---

## Итог

- ❌ автоматически вызывать `Ensure()` из `Initialize()` — не универсально
- ✔ держать `Ensure()` отдельным — безопаснее и тестируемее
- ✔ вызывать оба из `Bootstrapper`

Если хочешь — покажу вариант с lazy-созданием каталогов или с логированием ошибок IO.
User
CoreBootstrapper в сборке Core или адаптера nanoCad?
ChatGPT
Коротко: **`CoreBootstrapper` — в адаптере nanoCAD**, не в Core.

Ниже — строгое объяснение.

---

## Принципиальное правило

> **Core не знает, *где* и *как* он будет запущен**

nanoCAD — это **host**.  
Инициализация среды выполнения — ответственность host-адаптера.

---

## Почему `CoreBootstrapper` **не** должен быть в Core

### 1. Core становится зависим от среды
`CoreBootstrapper`:
- знает про файловую систему
- знает про NLog
- знает про жизненный цикл nanoCAD

Это **инфраструктура**, а не бизнес-логика.

---

### 2. Ограничение переиспользования Core
Завтра:
- консольная утилита
- unit-тест
- другой CAD

С `CoreBootstrapper` в Core — всё тянется с собой.

---

### 3. Чёткое разделение слоёв

```text
nanoCAD Adapter
 ├─ CoreBootstrapper   ← здесь
 │
 └─ Core
     ├─ Services
     ├─ Domain
     └─ Settings (POCO)
```

---

## Что тогда остаётся в Core

✔ `ApplicationSettings`  
✔ `AppSettings` (как хранилище / сериализация)  
✔ сервисы и бизнес-логика  
✔ интерфейсы (если нужны)

❌ пути  
❌ логирование  
❌ знание о host

---

## Как это выглядит на практике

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

---

## А если очень хочется в Core?

Только если переименовать и упростить:

```text
CoreInitializer
```

И он:
- не знает про nanoCAD
- принимает всё параметрами
- не трогает IO

Но это уже **другой класс**.

---

## Итог (жёстко)

| Вопрос | Ответ |
|-----|-----|
Где `CoreBootstrapper` | **В адаптере nanoCAD** |
Знает ли Core о host | ❌ |
Кто управляет жизненным циклом | Host |
Кто связывает всё вместе | Bootstrapper |

Если нужно — могу показать диаграмму зависимостей или минимальный шаблон адаптера под nanoCAD 23/26.
User
CoreBootstrapper как вести отладку и тестировать вне адаптера?
ChatGPT
Ниже — **практичная схема**, как **отлаживать и тестировать Core вне nanoCAD**, не ломая архитектуру.

---

## Ключевая идея

**CoreBootstrapper остаётся в адаптере**,  
но **вся логика инициализации выносится в переиспользуемый Core-класс**  
→ адаптер только *поставляет данные*.

---

## 1. Разделить «оркестрацию» и «логику»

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

---

## 2. В адаптере — только сборка среды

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

---

## 3. Как тестировать Core **без адаптера**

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

---

## 4. Как отлаживать Core вручную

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
- для пошаговой отладки
- для экспериментов с логикой
- для проверки миграций

---

## 5. Как тестировать с файлами (интеграционные тесты)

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

---

## 6. Что **не** тестировать вне адаптера

❌ nanoCAD API  
❌ `Application.ShowNotification`  
❌ жизненный цикл плагина  

Это тестируется **только в host**.

---

## Итоговая схема

```text
Tests / Console
 └─ CoreRuntime (Core)

nanoCAD Adapter
 └─ CoreBootstrapper
     └─ CoreRuntime
```

---

## Короткий ответ на вопрос

> **Как отлаживать и тестировать CoreBootstrapper вне адаптера?**

**Никак — и не нужно.**  
Тестируется **CoreRuntime**, а `Bootstrapper` остаётся тонким glue-кодом.

---

Если нужно — могу:
- показать минимальный `TestHost`
- оформить шаблон unit/integration тестов
- предложить DI-вариант без static
User
CoreBootstrapper логически это сервис инфраструктура или еще что-то?
Как назвать каталог с этим классом в, проекте?
ChatGPT
### Классификация

**`CoreBootstrapper` — это не сервис и не бизнес-логика.**  
Логически это **Composition Root / Startup / Runtime Wiring**.

Он:
- создаёт объекты
- связывает зависимости
- определяет порядок инициализации
- живёт ровно в одной точке приложения

После старта **не участвует в работе системы**.

---

## К какой категории он относится

| Категория | Подходит | Почему |
|---------|---------|-------|
Сервис | ❌ | не предоставляет функциональность |
Инфраструктура | ⚠ условно | использует инфраструктуру, но сам не её часть |
Bootstrap / Startup | ✔ | точка сборки |
Composition Root | ✔ | термин из DI |

**Правильный ментальный образ:**  
> *«Место, где приложение собирается»*

---

## Где он должен лежать (проект)

**В адаптере nanoCAD**, не в Core.

---

## Как назвать каталог

### Лучшие варианты (по убыванию)

1. **`Bootstrap`**  
   ```text
   Adapter.NanoCad
    └─ Bootstrap
        └─ CoreBootstrapper.cs
   ```

2. **`Startup`**  
   ```text
   Adapter.NanoCad
    └─ Startup
        └─ CoreBootstrapper.cs
   ```

3. **`Composition`** (если DI)
   ```text
   Adapter.NanoCad
    └─ Composition
        └─ CoreBootstrapper.cs
   ```

---

### Допустимо, но хуже

- `Initialization`
- `Runtime`
- `Setup`

---

### ❌ Плохие варианты

- `Services`
- `Infrastructure`
- `Core`
- `Utils`

> Эти имена вводят в заблуждение о роли класса.

---

## Пример финальной структуры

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

---

## Короткое правило

> Если класс **создаёт и связывает**, а не **работает** —  
> он живёт в `Bootstrap / Startup`.

---

Если хочешь — могу:
- предложить нейминг без слова *Bootstrap*
- показать аналогию с ASP.NET `Program.cs`
- разобрать, где заканчивается `Bootstrapper` и начинается Core
User
GetProductFromAssembly()
Где этот метод?
ChatGPT
Это **не встроенный метод**.  
`GetProductFromAssembly()` — это **утилита адаптера**, которую ты должен определить сам.

Ниже — корректное и минимальное место и реализация.

---

## Где он должен быть

**В адаптере nanoCAD**, рядом с `CoreBootstrapper`.

```text
SpecSPDS.NanoCad
 └─ Bootstrap
     ├─ CoreBootstrapper.cs
     └─ AssemblyInfoHelper.cs
```

---

## Реализация (рекомендуемая)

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

---

## Использование в `CoreBootstrapper`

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

---

## Почему **не** прямо в `CoreBootstrapper`

```csharp
var product = Assembly.GetExecutingAssembly()...
```

Можно, но:
- ухудшается читаемость
- сложнее переиспользовать
- труднее тестировать

`AssemblyInfoHelper` — **узконаправленная ответственность**.

---

## Почему не в Core

- `Assembly` — инфраструктура хоста
- Core не должен знать, откуда берётся `Product`

---

## Альтернатива (если без helper)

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

---

## Итог

- `GetProductFromAssembly` — **метод адаптера**
- не часть .NET
- не часть Core
- отвечает только за чтение атрибутов assembly

Если нужно — могу показать вариант с `AssemblyCompany`, или как защититься от `null` в nanoCAD.
User
LogBootstrapper.Initialize(AppPaths.LogDir)
Напиши класс полностью
ChatGPT
Ниже — **полная, минимальная и безопасная реализация `LogBootstrapper`** под nanoCAD / NLog.  
Без лишней магии, с явными точками расширения.

---

## Назначение

`LogBootstrapper`:
- инициализирует NLog **один раз**
- принимает путь логов извне
- загружает `nlog.config`
- не зависит от Core

---

## Реализация `LogBootstrapper`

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

---

## Пример `nlog.config`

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

---

## Почему именно так

| Решение | Причина |
|------|--------|
Передача `logDirectory` | нет жёсткой привязки |
`_initialized` | защита от повторных вызовов |
Отдельный `LoadConfiguration()` | читаемость |
Без `Assembly` | чистый адаптер |

---

## Что можно добавить (опционально)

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

---

## Минимальное правило использования

```csharp
LogBootstrapper.Initialize(AppPaths.LogDir);
var log = LogManager.GetCurrentClassLogger();
```

---

## Итог

- ✔ один вход
- ✔ один путь
- ✔ никаких зависимостей от Core
- ✔ безопасно для nanoCAD

Если нужно — покажу async-вариант или интеграцию с `Application.ShowNotification()`.