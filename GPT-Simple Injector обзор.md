# Simple Injector обзор

**User:** dRz  
**Created:** 1/19/2026 20:17:29  
**Updated:** 1/19/2026 20:18:10  
**Exported:** 1/19/2026 21:24:36  
**Link:** [https://chatgpt.com/c/696e6711-d9dc-8330-86e3-6e9c29c9b7fa](https://chatgpt.com/c/696e6711-d9dc-8330-86e3-6e9c29c9b7fa)  

## Prompt:
SimpleInjector
Что это для чего как пользоваться
Для начала обзор

## Response:
Simple Injector — обзор
-----------------------

**Simple Injector** — это контейнер внедрения зависимостей (Dependency Injection, DI) для .NET.  
Назначение: **управлять созданием объектов и их зависимостей** централизованно и предсказуемо.

Контейнер решает проблему ручного `new` по всему коду и жёстких связей между классами.

* * *

Зачем нужен DI-контейнер
------------------------

Без DI:

```csharp
class ReportService
{
    private readonly Logger _logger = new Logger();
    private readonly Repository _repo = new Repository();
}
```

Проблемы:

*   жёсткие зависимости;
*   сложно тестировать;
*   невозможно подменять реализации;
*   сложно управлять временем жизни объектов.

С DI:

```csharp
class ReportService
{
    public ReportService(ILogger logger, IRepository repo)
    {
        _logger = logger;
        _repo = repo;
    }
}
```

Контейнер:

*   знает **что** создавать;
*   знает **когда** создавать;
*   знает **сколько живёт объект**.

* * *

Почему именно Simple Injector
-----------------------------

Особенности:

*   **строгий** (ловит ошибки конфигурации на старте);
*   **быстрый**;
*   минималистичный API;
*   ориентирован на **чистую архитектуру**;
*   хорошо подходит для:
    *   desktop (WinForms / WPF / nanoCAD),
    *   плагинов,
    *   сервисов,
    *   библиотек.

В отличие от `Microsoft.Extensions.DependencyInjection`:

*   меньше «магии»;
*   больше проверок;
*   сложнее сконфигурировать неправильно.

* * *

Базовые понятия
---------------

### Контейнер

```csharp
var container = new Container();
```

Это корень DI-графа.

* * *

### Регистрация зависимостей

Сообщаем контейнеру:

> _интерфейс → конкретная реализация_

```csharp
container.Register<ILogger, FileLogger>();
container.Register<IRepository, SqlRepository>();
```

* * *

### Время жизни (Lifestyle)

*   `Transient` — каждый раз новый объект (по умолчанию)
*   `Singleton` — один объект на весь контейнер
*   `Scoped` — один объект на область (scope)

```csharp
container.Register<ILogger, FileLogger>(Lifestyle.Singleton);
```

Для nanoCAD / плагинов чаще:

*   `Singleton` — логер, конфигурация
*   `Transient` — команды, сервисы

* * *

### Создание объектов

**Никогда не используем `new` вручную**, только через контейнер:

```csharp
var service = container.GetInstance<ReportService>();
```

Контейнер сам:

*   создаст `ReportService`;
*   создаст и внедрит все зависимости;
*   проверит корректность графа.

* * *

Пример минимального использования
---------------------------------

### Интерфейсы

```csharp
public interface ILogger
{
    void Log(string message);
}
```

### Реализация

```csharp
public class FileLogger : ILogger
{
    public void Log(string message) { }
}
```

### Сервис

```csharp
public class AppService
{
    private readonly ILogger _logger;

    public AppService(ILogger logger)
    {
        _logger = logger;
    }
}
```

### Конфигурация контейнера

```csharp
var container = new Container();

container.Register<ILogger, FileLogger>(Lifestyle.Singleton);
container.Register<AppService>();

container.Verify(); // обязательно
```

### Использование

```csharp
var app = container.GetInstance<AppService>();
```

* * *

Verify — ключевая фича
----------------------

```csharp
container.Verify();
```

Контейнер:

*   проверит, что **все зависимости зарегистрированы**;
*   найдёт циклы;
*   проверит Lifestyle mismatch.

👉 В Simple Injector это **обязательный шаг**.

* * *

Где обычно настраивают контейнер
--------------------------------

Один раз при старте:

*   `Bootstrap`
*   `EntryPoint`
*   `Loader` (как у тебя в nanoCAD)

```csharp
public static Container BuildContainer()
{
    var container = new Container();
    // Register...
    container.Verify();
    return container;
}
```

Дальше контейнер **живёт до закрытия хоста**.

* * *

Типовая архитектура
-------------------

```text
EntryPoint / Loader
   ↓
Bootstrap (DI, логер, пути, конфиг)
   ↓
Core (сервисы, логика, интерфейсы)
   ↓
Adapter (nanoCAD, UI, команды)
```

*   **Core** — не знает про Simple Injector
*   **Adapter** — знает
*   **Container** — только на границе

* * *

Когда НЕ нужен Simple Injector
------------------------------

*   очень маленький утилитный код;
*   1–2 класса без зависимостей;
*   скрипты / throwaway-код.

* * *

Итог
----

**Simple Injector**:

*   строгий DI-контейнер для .NET;
*   помогает держать архитектуру под контролем;
*   особенно хорошо подходит для плагинов и долгоживущих хостов (nanoCAD).

* * *

Если нужно, дальше могу:

*   разобрать **scopes**;
*   показать **интеграцию с nanoCAD**;
*   сравнить с `MS.DI`;
*   показать **антипаттерны** (Service Locator, static).



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)