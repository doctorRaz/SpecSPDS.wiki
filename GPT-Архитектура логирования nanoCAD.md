# Архитектура логирования nanoCAD

**User:** dRz  
**Created:** 1/14/2026 18:45:24  
**Updated:** 1/14/2026 18:46:07  
**Exported:** 1/19/2026 21:22:15  
**Link:** [https://chatgpt.com/c/6967b9a5-d198-832a-bbe7-033a60137711](https://chatgpt.com/c/6967b9a5-d198-832a-bbe7-033a60137711)  

## Prompt:
Архитектура приложения
Адаптер для nanoCad
Core логика и сервисы
Используется nloger
Вопрос для сборок это один процесс или два разных?
Т. Е. Останавливать и настраивать можно из любой?

## Response:
Коротко: **один процесс**, но **несколько доменов ответственности**.  
Отсюда и правила инициализации/остановки.

* * *

1\. Процесс и сборки
--------------------

### Факты для nanoCAD плагинов

*   nanoCAD = **один процесс** (`nanocad.exe`)
*   Все загруженные плагины (`.dll`) работают:
    *   в **одном процессе**
    *   в **одном AppDomain** (в .NET Framework)
*   Core, Adapter, UI — это **разные сборки**, но **не разные процессы**

➡️ **NLog, статические синглтоны, thread pool, file locks — общие**

* * *

2\. Что это значит для NLog
---------------------------

### NLog — глобален на процесс

*   `LogManager` — **процессный синглтон**
*   `LogManager.Configuration` — **одна на весь процесс**
*   Targets (File, Async, etc.) — **общие**

```text
Adapter.dll
Core.dll
AnotherPlugin.dll
        ↓
    LogManager (1 шт.)
```

* * *

3\. Можно ли конфигурировать из любой сборки?
---------------------------------------------

### Технически — да

Любая сборка может вызвать:

```csharp
LogManager.Configuration = config;
LogManager.Shutdown();
LogManager.ReconfigExistingLoggers();
```

### Архитектурно — **НЕТ**

Это **антипаттерн**.

* * *

4\. Правильное разделение ответственности
-----------------------------------------

### 4.1. Кто инициализирует логирование

**Только Adapter (nanoCAD entry-point)**

```text
nanoCAD
 └── Adapter (Init / Terminate)
      └── LoggingBootstrap
           └── NLog config
```

Пример:

```csharp
public static class LoggingBootstrap
{
    public static void Init()
    {
        LogManager.Setup()
                  .LoadConfigurationFromFile("nlog.config");
    }

    public static void Shutdown()
    {
        LogManager.Shutdown();
    }
}
```

Вызывается:

*   `Init()` — при загрузке плагина
*   `Shutdown()` — при `Terminate()`

* * *

### 4.2. Core-слой

**Core ничего не знает о nanoCAD и о жизненном цикле**

Допустимо:

```csharp
private static readonly Logger Log =
    LogManager.GetCurrentClassLogger();
```

Запрещено в Core:

*   `LogManager.Shutdown()`
*   изменение `Configuration`
*   загрузка `nlog.config`

Core **пишет**, но **не управляет**

* * *

5\. Что будет если «останавливать из любой сборки»
--------------------------------------------------

### Реальные проблемы

| Сценарий | Последствие |
| --- | --- |
| `Shutdown()` из Core | Потеря логов других плагинов |
| `ReconfigExistingLoggers()` | Непредсказуемое поведение |
| Смена FileTarget | file lock / IO errors |
| AsyncWrapper | потеря очереди |

➡️ особенно опасно при **нескольких плагинах**

* * *

6\. Рекомендуемая архитектура
-----------------------------

```text
[ nanoCAD process ]
        |
        v
+-------------------+
| Adapter           |  ← владелец жизненного цикла
| - Init / Terminate|
| - LoggingBootstrap|
+-------------------+
        |
        v
+-------------------+
| Core              |  ← бизнес-логика
| - Services        |
| - Calculations    |
| - No nanoCAD refs |
+-------------------+
        |
        v
+-------------------+
| Infrastructure    |  ← NLog, FS, env
| - Logging Abstractions
+-------------------+
```

* * *

7\. Практическое правило (коротко)
----------------------------------

> **NLog живёт столько же, сколько nanoCAD процесс.**  
> Управляет им **один владелец** — Adapter.

Если нужно:

*   разные файлы
*   разные форматы
*   разные уровни

➡️ решается **через правила и LoggerName**, а не через разные конфиги.

* * *

Если хочешь — дальше могу показать:

*   шаблон `ILogContext` для Core
*   multi-plugin-safe NLog конфиг
*   как защититься от повторной инициализации
*   как жить, если плагин грузится/выгружается несколько раз

Скажи, что из этого нужно.



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)