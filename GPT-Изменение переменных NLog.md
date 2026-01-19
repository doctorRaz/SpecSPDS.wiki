# Изменение переменных NLog

**User:** dRz  
**Created:** 1/14/2026 11:26:11  
**Updated:** 1/14/2026 11:34:29  
**Exported:** 1/19/2026 21:21:49  
**Link:** [https://chatgpt.com/c/696752cd-da54-8333-af5b-eeb2d374c9ba](https://chatgpt.com/c/696752cd-da54-8333-af5b-eeb2d374c9ba)  

## Prompt:
Nlog
Nlog.config
Variable
Какие способы изменять  из кода Variable

## Response:
Ниже — **основные способы изменения `NLog` Variables из кода**. Примеры ориентированы на `NLog.config` + C#.

* * *

1\. `LogManager.Configuration.Variables`
----------------------------------------

**Базовый и рекомендуемый способ**.

### NLog.config

```xml
<nlog>
  <variable name="logDir" value="logs" />
</nlog>
```

### Код

```csharp
var config = LogManager.Configuration;

config.Variables["logDir"] = @"D:\MyLogs";

LogManager.ReconfigExistingLoggers();
```

### Особенности

*   Работает **после загрузки конфигурации**
*   Требуется `ReconfigExistingLoggers()`
*   Подходит для путей, флагов, режимов работы

* * *

2\. `LogManager.Configuration.Variables["x"] = Layout`
------------------------------------------------------

Переменная может быть **layout**, а не просто строка.

```csharp
config.Variables["sessionId"] = "${guid}";
LogManager.ReconfigExistingLoggers();
```

Использование в конфиге:

```xml
${var:sessionId}
```

* * *

3\. `SimpleConfigurator` (редко, но возможно)
---------------------------------------------

Используется, если конфиг строится **целиком из кода**.

```csharp
var config = new LoggingConfiguration();
config.Variables["env"] = "DEV";

LogManager.Configuration = config;
```

⚠ Обычно **не применяется**, если есть `NLog.config`.

* * *

4\. `GlobalDiagnosticsContext (GDC)`
------------------------------------

Глобальные переменные уровня AppDomain.

```csharp
GlobalDiagnosticsContext.Set("appMode", "Debug");
```

Использование:

```xml
${gdc:item=appMode}
```

### Когда применять

*   Значение одно для всего процесса
*   Не требуется `ReconfigExistingLoggers`

* * *

5\. `MappedDiagnosticsContext (MDC)`
------------------------------------

Переменные уровня **потока**.

```csharp
MappedDiagnosticsContext.Set("userId", "42");
```

```xml
${mdc:item=userId}
```

⚠ Не подходит для путей файлов

* * *

6\. `MappedDiagnosticsLogicalContext (MDLC)`
--------------------------------------------

Асинхронно-безопасный MDC (рекомендуется).

```csharp
MappedDiagnosticsLogicalContext.Set("requestId", Guid.NewGuid());
```

```xml
${mdlc:item=requestId}
```

* * *

7\. `Environment variables`
---------------------------

Можно связать `variable` с переменной окружения.

```xml
<variable name="rootDir" value="${environment:MY_LOG_DIR}" />
```

Из кода:

```csharp
Environment.SetEnvironmentVariable(
    "MY_LOG_DIR",
    @"D:\Logs",
    EnvironmentVariableTarget.Process);
```

* * *

8\. Изменение Target напрямую (без variables)
---------------------------------------------

Иногда лучше менять **свойство target**, а не variable.

```csharp
var fileTarget = LogManager.Configuration
    .FindTargetByName<FileTarget>("file");

fileTarget.FileName = @"D:\Logs\app.log";

LogManager.ReconfigExistingLoggers();
```

* * *

Сравнение способов
------------------

| Способ | Scope | Reconfig | Типичные задачи |
| --- | --- | --- | --- |
| Configuration.Variables | Глобальный | ✅ | Пути, режимы |
| Layout variable | Глобальный | ✅ | Динамические значения |
| GDC | Процесс | ❌ | Флаги, режим |
| MDC | Поток | ❌ | User / операция |
| MDLC | Async | ❌ | Request / task |
| Env vars | Процесс | ❌ | DevOps / deploy |
| Target напрямую | Target | ✅ | Переопределение путей |

* * *

Рекомендация для плагинов nanoCAD / AutoCAD
-------------------------------------------

Практика, которая хорошо себя показывает:

```csharp
config.Variables["PluginName"] = "MyAddon";
config.Variables["SessionId"]  = Guid.NewGuid().ToString("N");
config.Variables["LogRoot"]    = GetPluginLogDir();

LogManager.ReconfigExistingLoggers();
```

* * *

Если нужно:

*   изменить variable **до загрузки NLog.config**
*   менять variable **на лету без Reconfig**
*   сделать **read-only переменные**
*   централизовать Variables для нескольких плагинов

скажи — разберём конкретный кейс.

## Prompt:
изменить variable до загрузки NLog.config

## Response:
Ниже — **корректные способы задать / изменить `NLog` variable ДО загрузки `NLog.config`**. Без «костылей».

* * *

Ключевой факт
-------------

`<variable>` из `NLog.config` читаются **в момент загрузки конфигурации**.  
Если нужно подставить значения **раньше**, это делается **до первого обращения к `LogManager`**.

* * *

1\. `LogManager.Setup().SetupVariables(...)` ✅ **рекомендуется**
----------------------------------------------------------------

Работает **до загрузки `NLog.config`**.

```csharp
LogManager.Setup()
    .SetupVariables(vars =>
    {
        vars["LogRoot"]   = @"D:\Logs";
        vars["Plugin"]    = "MyAddon";
        vars["SessionId"] = Guid.NewGuid().ToString("N");
    })
    .LoadConfigurationFromFile();
```

### В `NLog.config`

```xml
${var:LogRoot}/${var:Plugin}.log
```

### Плюсы

*   До парсинга `NLog.config`
*   Без `ReconfigExistingLoggers`
*   Без побочных эффектов

* * *

2\. `LogManager.LoadConfiguration(...)` с ручной установкой Variables
---------------------------------------------------------------------

Если конфигурация грузится явно.

```csharp
var config = new XmlLoggingConfiguration("NLog.config");
config.Variables["LogRoot"] = @"D:\Logs";

LogManager.Configuration = config;
```

⚠ Работает **только если вы сами загружаете конфиг**  
⚠ Не должно быть предыдущих вызовов `LogManager.GetLogger()`

* * *

3\. Переменные окружения (pre-bootstrap)
----------------------------------------

Самый ранний способ.

```csharp
Environment.SetEnvironmentVariable(
    "LOG_ROOT",
    @"D:\Logs",
    EnvironmentVariableTarget.Process);
```

```xml
<variable name="LogRoot" value="${environment:LOG_ROOT}" />
```

### Когда нужно

*   Нельзя контролировать точку инициализации
*   Хост (nanoCAD / AutoCAD) грузит плагины хаотично

* * *

4\. `InternalLogger` + `SetupVariables` (для отладки)
-----------------------------------------------------

Можно включить отладку **ещё до конфига**.

```csharp
InternalLogger.LogToConsole = true;
InternalLogger.LogLevel = LogLevel.Trace;

LogManager.Setup()
    .SetupVariables(v => v["LogRoot"] = @"D:\Logs")
    .LoadConfigurationFromFile();
```

* * *

5\. Что **НЕ** работает
-----------------------

❌ `LogManager.Configuration.Variables[...]`  
— конфиг уже загружен

❌ `GDC / MDC / MDLC`  
— это runtime-контекст, не bootstrap

❌ `ReconfigExistingLoggers()`  
— поздно

* * *

Типовой bootstrap для плагина CAD
---------------------------------

```csharp
public static void InitLogging()
{
    LogManager.Setup()
        .SetupVariables(v =>
        {
            v["Plugin"]  = "PowerTools";
            v["LogRoot"] = Path.Combine(
                Environment.GetFolderPath(
                    Environment.SpecialFolder.LocalApplicationData),
                "nanoCAD", "Logs");
        })
        .LoadConfigurationFromFile();
}
```

⚠ Вызывать **до любого `GetLogger()`**

* * *

Краткая таблица
---------------

| Способ | До NLog.config | Контроль | Рекомендация |
| --- | --- | --- | --- |
| SetupVariables | ✅ | Полный | ⭐⭐⭐ |
| XmlLoggingConfiguration | ✅ | Ручной | ⭐⭐ |
| Environment vars | ✅ | Внешний | ⭐⭐ |
| Configuration.Variables | ❌ | Поздно | — |

* * *

Если хочешь — могу:

*   собрать **единый bootstrap** для нескольких плагинов
*   показать, как защититься от **двойной инициализации**
*   разобрать кейс, когда nanoCAD сам подгружает NLog

Скажи, в каком хосте (23 / 26) и как инициализируется плагин.



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)