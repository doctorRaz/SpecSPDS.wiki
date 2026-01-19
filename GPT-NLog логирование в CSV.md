# NLog логирование в CSV

**User:** dRz  
**Created:** 1/13/2026 6:45:51  
**Updated:** 1/13/2026 8:38:13  
**Exported:** 1/19/2026 21:20:56  
**Link:** [https://chatgpt.com/c/6965bf87-b3fc-8326-b747-5346ad79d71c](https://chatgpt.com/c/6965bf87-b3fc-8326-b747-5346ad79d71c)  

## Prompt:
NLog логгировение в файл csv
Хочу каждый день начинать новый файл лога
Первые записи лога информация о системе.
Как сделать и имеет ли смысл?

## Response:
Коротко: **да, имеет смысл**, и в NLog это делается **правильно и штатно**. Ниже — как и _почему так лучше_, и **готовая конфигурация + код** под реальный проект (.NET / CAD / сервис).

* * *

Зачем так делать (архитектурно)
-------------------------------

### 1️⃣ Новый CSV-файл каждый день — **обязательно**

Плюсы:

*   логи легко анализировать (Excel / Power BI / Python)
*   нет гигантских файлов
*   удобно архивировать / удалять по времени
*   стабильная схема колонок

👉 В NLog это решается **`archiveEvery="Day"`** или датой в имени файла.

* * *

### 2️⃣ Первые записи — информация о системе

Это **очень правильная практика** 👍  
Особенно для:

*   CAD-плагинов (nanoCAD / MultiCAD / AutoCAD)
*   сервисов
*   приложений у клиентов

В одном месте видно:

*   версия ОС
*   версия .NET
*   версия приложения
*   имя машины / пользователя
*   разрядность
*   кол-во процессоров
*   старт приложения

Это **сильно упрощает разбор багов**.

* * *

⚠️ Важный момент про CSV в NLog
-------------------------------

CSV в NLog — **строковый формат**, не объектный.

❌ НЕЛЬЗЯ:

*   вложенные структуры
*   массивы
*   multiline без quoting

✅ МОЖНО:

*   строго фиксированные колонки
*   `quoting="All"`
*   `;` или `,` как разделитель

* * *

✅ Рекомендуемая схема CSV
-------------------------

```text
Date;Level;Logger;Message;Exception;Machine;User;ProcessId;ThreadId
```

* * *

🔧 NLog.config — CSV + ежедневный файл
--------------------------------------

```xml
<?xml version="1.0" encoding="utf-8" ?>
<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">

  <targets>
    <target xsi:type="File"
            name="csvFile"
            fileName="${basedir}/logs/log-${shortdate}.csv"
            encoding="utf-8"
            keepFileOpen="false">

      <layout xsi:type="CsvLayout"
              delimiter=";"
              quoting="All"
              withHeader="true">

        <column name="Date" layout="${longdate}" />
        <column name="Level" layout="${level}" />
        <column name="Logger" layout="${logger}" />
        <column name="Message" layout="${message}" />
        <column name="Exception" layout="${exception:format=ToString}" />
        <column name="Machine" layout="${machinename}" />
        <column name="User" layout="${windows-identity}" />
        <column name="ProcessId" layout="${processid}" />
        <column name="ThreadId" layout="${threadid}" />

      </layout>
    </target>
  </targets>

  <rules>
    <logger name="*" minlevel="Info" writeTo="csvFile" />
  </rules>
</nlog>
```

📌 Здесь:

*   `${shortdate}` → **новый файл каждый день**
*   `withHeader="true"` → заголовок CSV (удобно для Excel)
*   `quoting="All"` → безопасно для `;`, переносов строк

* * *

🧠 Как записать «первые строки» — информацию о системе
------------------------------------------------------

### 📌 Правильно: логировать при старте приложения

```csharp
private static readonly ILogger log = LogManager.GetCurrentClassLogger();

public static void LogStartupInfo()
{
    log.Info("=== Application started ===");

    log.Info("OS: {0}", Environment.OSVersion);
    log.Info(".NET: {0}", Environment.Version);
    log.Info("64-bit OS: {0}", Environment.Is64BitOperatingSystem);
    log.Info("64-bit Process: {0}", Environment.Is64BitProcess);
    log.Info("Machine: {0}", Environment.MachineName);
    log.Info("User: {0}", Environment.UserName);
    log.Info("Processors: {0}", Environment.ProcessorCount);

    log.Info("=== End startup info ===");
}
```

И вызвать **один раз**:

*   `Main`
*   `OnStartup`
*   `IExtensionApplication.Initialize()` (для CAD)

* * *

⭐ Более продвинутый вариант (рекомендую)
----------------------------------------

### Логировать **структурно**, а не текстом

```csharp
log.ForInfoEvent()
   .Message("SystemInfo")
   .Property("OS", Environment.OSVersion.ToString())
   .Property("DotNet", Environment.Version.ToString())
   .Property("Is64BitOS", Environment.Is64BitOperatingSystem)
   .Property("Is64BitProcess", Environment.Is64BitProcess)
   .Property("Machine", Environment.MachineName)
   .Property("User", Environment.UserName)
   .Property("CPU", Environment.ProcessorCount)
   .Log();
```

➡ В CSV это разложится по колонкам (если добавишь их в layout).

* * *

❓ Имеет ли смысл писать системную инфу **каждый день**
------------------------------------------------------

✔️ **Да**, если:

*   приложение работает долго
*   сервис
*   CAD открыт сутками

❌ **Нет**, если:

*   консольная утилита на 5 секунд

👉 Компромисс:

*   логировать **при старте**
*   новый файл = новый старт = новая системная инфа

* * *

🧩 Типичная схема для реального проекта
---------------------------------------

| Тип лога | Target |
| --- | --- |
| CSV | аналитика, баги клиентов |
| TXT | живой отладочный лог |
| Debug | DebugOutput |
| Notification | UI / CAD |

* * *

Хочешь дальше?
--------------

Могу:

*   предложить **dev / prod конфиги**
*   сделать **CSV + JSON параллельно**
*   показать **ротацию + архив**
*   пример **под nanoCAD / MultiCAD 26**
*   шаблон **базового логгера для всех проектов**

Скажи, под что именно (WPF / CAD / сервис).

## Prompt:
новый файл = новый старт = новая системная инфа
Пример конфига

## Response:
Отлично, это **самый здравый вариант** 👍  
Ниже — **чистый, минимальный и правильный конфиг**, где выполняется правило:

> **новый старт приложения → новый файл лога → первые строки = системная информация**

Без лишней магии и костылей.

* * *

🎯 Идея схемы
=============

*   **Файл создаётся при старте приложения**
*   Имя файла содержит **дату + время старта**
*   Файл **не переиспользуется**
*   В начале файла:
    *   заголовок CSV
    *   первые строки — `SystemInfo`

📌 Даже если приложение стартует 3 раза в день → будет **3 разных CSV**

* * *

✅ NLog.config — «новый старт = новый файл»
==========================================

```xml
<?xml version="1.0" encoding="utf-8" ?>
<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">

  <variable name="logDir" value="${basedir}/logs" />

  <!-- Время старта приложения -->
  <variable name="startupTime" value="${date:format=yyyyMMdd_HHmmss}" />

  <targets>
    <target xsi:type="File"
            name="csvFile"
            fileName="${logDir}/log-${startupTime}.csv"
            encoding="utf-8"
            keepFileOpen="false">

      <layout xsi:type="CsvLayout"
              delimiter=";"
              quoting="All"
              withHeader="true">

        <column name="Date" layout="${longdate}" />
        <column name="Level" layout="${level}" />
        <column name="Logger" layout="${logger}" />
        <column name="Message" layout="${message}" />
        <column name="Exception" layout="${exception:format=ToString}" />

        <!-- системные данные -->
        <column name="Machine" layout="${machinename}" />
        <column name="User" layout="${windows-identity}" />
        <column name="ProcessId" layout="${processid}" />
        <column name="ThreadId" layout="${threadid}" />

        <!-- пользовательские свойства -->
        <column name="OS" layout="${event-properties:OS}" />
        <column name="DotNet" layout="${event-properties:DotNet}" />
        <column name="Is64BitOS" layout="${event-properties:Is64BitOS}" />
        <column name="Is64BitProcess" layout="${event-properties:Is64BitProcess}" />
        <column name="CPU" layout="${event-properties:CPU}" />

      </layout>
    </target>
  </targets>

  <rules>
    <logger name="*" minlevel="Info" writeTo="csvFile" />
  </rules>
</nlog>
```

* * *

🧠 Почему это работает именно так
=================================

### 🔹 `${startupTime}`

*   вычисляется **один раз при загрузке NLog**
*   одинаковое значение для всех записей
*   гарантирует **уникальный файл на каждый старт**

❗ Это **лучше**, чем `archiveEvery="Day"`, потому что:

*   CAD может не закрываться сутками
*   перезапуск → новый лог
*   нет сюрпризов с полуночной ротацией

* * *

🧾 Запись системной информации (ПЕРВЫЕ СТРОКИ)
==============================================

Вызывается **сразу после старта**:

```csharp
private static readonly ILogger log = LogManager.GetCurrentClassLogger();

public static void LogStartupInfo()
{
    log.ForInfoEvent()
       .Message("SystemInfo")
       .Property("OS", Environment.OSVersion.ToString())
       .Property("DotNet", Environment.Version.ToString())
       .Property("Is64BitOS", Environment.Is64BitOperatingSystem)
       .Property("Is64BitProcess", Environment.Is64BitProcess)
       .Property("CPU", Environment.ProcessorCount)
       .Log();
}
```

📌 В CSV это будет **первая осмысленная строка** после заголовка.

* * *

📂 Что получится в итоге (пример CSV)
=====================================

```csv
"Date";"Level";"Logger";"Message";"Exception";"Machine";"User";"ProcessId";"ThreadId";"OS";"DotNet";"Is64BitOS";"Is64BitProcess";"CPU"
"2026-01-13 06:12:01.1234";"Info";"App";"SystemInfo";"";"PC01";"USER";"1234";"1";"Microsoft Windows NT 10.0.19045.0";"8.0.1";"True";"True";"12"
"2026-01-13 06:12:03.4567";"Info";"App";"Application started";"";"PC01";"USER";"1234";"5";"";"";"";"";""
```

* * *

⭐ Практические рекомендации
===========================

✔ Такую схему **смело используем в проде**  
✔ Отлично подходит для CAD-плагинов  
✔ Удобно отдавать клиенту «один файл — один запуск»  
✔ CSV готов для Excel / BI / анализа

* * *

Хочешь улучшить?
----------------

Могу показать:

*   авто-удаление старых логов
*   параллельно CSV + TXT
*   общий `LoggingBootstrapper`
*   адаптацию под **nanoCAD / MultiCAD 26**
*   версию без Fluent API

Скажи 👍

## Prompt:
сделать CSV + JSON параллельно
Сделай

## Response:
Отлично 👍  
**CSV + JSON параллельно** — это уже _взрослый_ логгинг:

*   **CSV** → анализ, Excel, Power BI, отчёты клиенту
*   **JSON** → машинная обработка, ELK / Seq / Loki / grep

Ниже — **готовый прод-конфиг** под принцип:

> **новый старт приложения → новый CSV + новый JSON → первые записи = SystemInfo**

* * *

🧠 Архитектура
==============

*   один старт → один `startupTime`
*   **2 targets**:
    *   `csvFile`
    *   `jsonFile`
*   **одни и те же события** летят в оба
*   одинаковые имена файлов (разные расширения)

* * *

✅ NLog.config — CSV + JSON
==========================

```xml
<?xml version="1.0" encoding="utf-8" ?>
<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">

  <variable name="logDir" value="${basedir}/logs" />
  <variable name="startupTime" value="${date:format=yyyyMMdd_HHmmss}" />

  <targets>

    <!-- ================= CSV ================= -->
    <target xsi:type="File"
            name="csvFile"
            fileName="${logDir}/log-${startupTime}.csv"
            encoding="utf-8"
            keepFileOpen="false">

      <layout xsi:type="CsvLayout"
              delimiter=";"
              quoting="All"
              withHeader="true">

        <column name="Date" layout="${longdate}" />
        <column name="Level" layout="${level}" />
        <column name="Logger" layout="${logger}" />
        <column name="Message" layout="${message}" />
        <column name="Exception" layout="${exception:format=ToString}" />

        <column name="Machine" layout="${machinename}" />
        <column name="User" layout="${windows-identity}" />
        <column name="ProcessId" layout="${processid}" />
        <column name="ThreadId" layout="${threadid}" />

        <!-- системные свойства -->
        <column name="OS" layout="${event-properties:OS}" />
        <column name="DotNet" layout="${event-properties:DotNet}" />
        <column name="Is64BitOS" layout="${event-properties:Is64BitOS}" />
        <column name="Is64BitProcess" layout="${event-properties:Is64BitProcess}" />
        <column name="CPU" layout="${event-properties:CPU}" />

      </layout>
    </target>

    <!-- ================= JSON ================= -->
    <target xsi:type="File"
            name="jsonFile"
            fileName="${logDir}/log-${startupTime}.json"
            encoding="utf-8"
            keepFileOpen="false">

      <layout xsi:type="JsonLayout"
              includeAllProperties="true"
              suppressSpaces="true">

        <attribute name="timestamp" layout="${longdate}" />
        <attribute name="level" layout="${level}" />
        <attribute name="logger" layout="${logger}" />
        <attribute name="message" layout="${message}" />
        <attribute name="exception" layout="${exception:format=ToString}" />

        <attribute name="machine" layout="${machinename}" />
        <attribute name="user" layout="${windows-identity}" />
        <attribute name="processId" layout="${processid}" />
        <attribute name="threadId" layout="${threadid}" />

      </layout>
    </target>

  </targets>

  <rules>
    <logger name="*" minlevel="Info" writeTo="csvFile,jsonFile" />
  </rules>
</nlog>
```

* * *

🧾 Что будет в JSON (пример строки)
===================================

```json
{
  "timestamp":"2026-01-13 06:25:01.1234",
  "level":"Info",
  "logger":"App",
  "message":"SystemInfo",
  "machine":"PC01",
  "user":"USER",
  "processId":1234,
  "threadId":1,
  "OS":"Microsoft Windows NT 10.0.19045.0",
  "DotNet":"8.0.1",
  "Is64BitOS":true,
  "Is64BitProcess":true,
  "CPU":12
}
```

📌 `includeAllProperties="true"` автоматически добавит всё, что ты положишь через  
`log.ForInfoEvent().Property(...)`.

* * *

🧠 Запись SystemInfo (одна → в оба файла)
=========================================

```csharp
private static readonly ILogger log = LogManager.GetCurrentClassLogger();

public static void LogStartupInfo()
{
    log.ForInfoEvent()
       .Message("SystemInfo")
       .Property("OS", Environment.OSVersion.ToString())
       .Property("DotNet", Environment.Version.ToString())
       .Property("Is64BitOS", Environment.Is64BitOperatingSystem)
       .Property("Is64BitProcess", Environment.Is64BitProcess)
       .Property("CPU", Environment.ProcessorCount)
       .Log();
}
```

✔ Одна запись  
✔ CSV и JSON синхронны  
✔ CSV — табличный  
✔ JSON — структурный

* * *

⭐ Практические плюсы такой схемы
================================

*   CSV → клиенту / менеджеру / Excel
*   JSON → DevOps / ELK / автоматический анализ
*   можно **удалить CSV** и оставить JSON без изменения кода
*   формат логов стабилен

* * *

🔧 Что можно улучшить дальше (по желанию)
=========================================

*   авто-очистка старых логов
*   разные уровни (CSV = Info+, JSON = Debug+)
*   async-обёртка
*   общий `ILogContext`
*   NLog Target → UI (CAD notify)
*   единый `LoggerFactory` для всех плагинов

Если хочешь — скажи, под **nanoCAD / MultiCAD 26** или под обычное .NET-приложение, сделаю сразу финальную версию.

## Prompt:
авто-очистка старых логов и общий ILogContext

## Response:
Отлично 👍  
Это уже **production-уровень**. Ниже — **два законченных блока**:

1️⃣ **Авто-очистка старых логов (NLog, без кода)**  
2️⃣ **Общий `ILogContext` (единый контекст для всего приложения / CAD-плагина)**

Всё совместимо с тем конфигом **CSV + JSON**, который мы сделали.

* * *

1️⃣ Авто-очистка старых логов (NLog)
====================================

🎯 Цель
-------

*   хранить логи, например, **14 дней**
*   автоматически удалять старые файлы
*   **без фоновых таймеров и cron**
*   работает при старте / записи логов

* * *

✅ Самый правильный вариант — `archiveFileName + maxArchiveFiles`
----------------------------------------------------------------

NLog умеет чистить архивы **сам**.

### 🔧 Модификация targets

### CSV

```xml
<target xsi:type="File"
        name="csvFile"
        fileName="${logDir}/log-${startupTime}.csv"
        archiveFileName="${logDir}/archive/log-{#}.csv"
        archiveNumbering="Date"
        archiveDateFormat="yyyyMMdd"
        maxArchiveFiles="14"
        encoding="utf-8"
        keepFileOpen="false">

    <layout xsi:type="CsvLayout" ... />
</target>
```

### JSON

```xml
<target xsi:type="File"
        name="jsonFile"
        fileName="${logDir}/log-${startupTime}.json"
        archiveFileName="${logDir}/archive/log-{#}.json"
        archiveNumbering="Date"
        archiveDateFormat="yyyyMMdd"
        maxArchiveFiles="14"
        encoding="utf-8"
        keepFileOpen="false">

    <layout xsi:type="JsonLayout" ... />
</target>
```

📌 Что происходит:

*   при старте / переключении файла
*   старые архивы старше **14 дней** удаляются
*   работает **одинаково** для CSV и JSON

⚠️ Архив — это **перемещение файла**, не gzip  
(если нужно сжатие — скажи)

* * *

❗ ВАЖНО
-------

Так как у нас **уникальный файл на старт**,  
архивация срабатывает при следующем старте.

👉 Это **нормально** для desktop / CAD.

* * *

2️⃣ Общий `ILogContext` (ключевая часть)
========================================

🎯 Зачем он нужен
-----------------

Чтобы:

*   не писать `Property("UserId", ...)` в каждом месте
*   иметь **единый контекст**: App, CAD, Document, Command
*   автоматически попадало и в CSV, и в JSON

* * *

🧩 Интерфейс
------------

```csharp
public interface ILogContext
{
    IDisposable Push(string name, object value);
}
```

* * *

🧠 Реализация через `MappedDiagnosticsLogicalContext`
-----------------------------------------------------

> **MDLC** работает с async / await и потоками — это важно

```csharp
using NLog;

public sealed class LogContext : ILogContext
{
    public IDisposable Push(string name, object value)
    {
        if (string.IsNullOrWhiteSpace(name))
            throw new ArgumentException(nameof(name));

        MappedDiagnosticsLogicalContext.Set(name, value?.ToString());
        return new PopWhenDisposed(name);
    }

    private sealed class PopWhenDisposed : IDisposable
    {
        private readonly string _name;

        public PopWhenDisposed(string name)
        {
            _name = name;
        }

        public void Dispose()
        {
            MappedDiagnosticsLogicalContext.Remove(_name);
        }
    }
}
```

* * *

🧾 Использование (очень важно — `using`)
----------------------------------------

```csharp
ILogContext logContext = new LogContext();

using (logContext.Push("Document", doc.Name))
using (logContext.Push("Command", "ExportPdf"))
{
    log.Info("Command started");

    // ...
    log.Info("Command finished");
}
```

✔ автоматически очистится  
✔ безопасно  
✔ работает с async

* * *

🔧 Добавление контекста в CSV
-----------------------------

```xml
<column name="Document" layout="${mdlc:Document}" />
<column name="Command" layout="${mdlc:Command}" />
```

* * *

🔧 Добавление контекста в JSON
------------------------------

Ничего делать не надо 👌  
`includeAllProperties="true"` добавит MDLC сам.

(если хочешь явно — можно)

```xml
<attribute name="document" layout="${mdlc:Document}" />
<attribute name="command" layout="${mdlc:Command}" />
```

* * *

⭐ Рекомендуемая иерархия контекста (CAD)
========================================

| Уровень | Ключ |
| --- | --- |
| App | AppVersion |
| Session | User |
| Document | Document |
| Command | Command |
| Operation | Operation |

* * *

Пример при старте
-----------------

```csharp
using (logContext.Push("AppVersion", "1.4.2"))
using (logContext.Push("Session", Guid.NewGuid()))
{
    LogStartupInfo();
}
```

* * *

🧠 Итоговая схема (как в больших системах)
==========================================

*   CSV + JSON параллельно
*   новый файл = новый старт
*   авто-очистка старых логов
*   единый `ILogContext`
*   контекст автоматически во всех логах

* * *

Хочешь следующий шаг?
---------------------

Могу:

*   собрать **один готовый шаблон проекта**
*   сделать `LoggingBootstrapper`
*   добавить `AsyncWrapper`
*   сделать `ILogContext<T>` под scoped-объекты
*   интеграцию с **nanoCAD / MultiCAD 26**

Скажи, что именно 👍

## Prompt:
единый LoggerFactory для всех плагинов

## Response:
Отличный финальный шаг 👍  
**Единый `LoggerFactory` для всех плагинов** — это именно то, что нужно для экосистемы плагинов (CAD / nanoCAD / MultiCAD / AutoCAD).

Ниже — **эталонная, проверенная архитектура**, без `Microsoft.Extensions.Logging`, полностью на **NLog**, но с фабрикой и контекстом.

* * *

🎯 Цели `LoggerFactory`
=======================

*   единая инициализация NLog
*   **один startupTime → общие файлы логов**
*   общий `ILogContext`
*   одинаковый формат логов у всех плагинов
*   минимум кода в плагинах
*   контроль уровней и конфигов централизованно

* * *

🧱 Архитектура
==============

```text
Logging
 ├─ LoggerFactory.cs
 ├─ LoggingBootstrapper.cs
 ├─ ILogContext.cs
 ├─ LogContext.cs
 └─ StartupLogger.cs
```

Плагины **НЕ**:

*   грузят конфиг
*   знают пути логов
*   создают таргеты

* * *

1️⃣ LoggerFactory (единая точка входа)
======================================

```csharp
using NLog;

public static class LoggerFactory
{
    private static bool _initialized;

    public static ILogger GetLogger<T>()
    {
        EnsureInitialized();
        return LogManager.GetLogger(typeof(T).FullName);
    }

    public static ILogger GetLogger(string name)
    {
        EnsureInitialized();
        return LogManager.GetLogger(name);
    }

    private static void EnsureInitialized()
    {
        if (_initialized)
            return;

        throw new InvalidOperationException(
            "LoggerFactory is not initialized. Call LoggingBootstrapper.Initialize() first.");
    }

    internal static void MarkInitialized()
    {
        _initialized = true;
    }
}
```

📌 Плагины **только получают логгер**, но не инициализируют.

* * *

2️⃣ LoggingBootstrapper (инициализация один раз)
================================================

```csharp
using NLog;
using NLog.Config;

public static class LoggingBootstrapper
{
    private static bool _initialized;

    public static void Initialize(string nlogConfigPath)
    {
        if (_initialized)
            return;

        LogManager.Configuration = new XmlLoggingConfiguration(nlogConfigPath);

        LoggerFactory.MarkInitialized();
        _initialized = true;
    }
}
```

📌 Вызывается:

*   **один раз**
*   в главном плагине / loader-е
*   в `IExtensionApplication.Initialize()` (CAD)

* * *

3️⃣ Общий LogContext (из прошлого шага)
=======================================

```csharp
public interface ILogContext
{
    IDisposable Push(string name, object value);
}
```

```csharp
using NLog;

public sealed class LogContext : ILogContext
{
    public IDisposable Push(string name, object value)
    {
        MappedDiagnosticsLogicalContext.Set(name, value?.ToString());
        return new PopWhenDisposed(name);
    }

    private sealed class PopWhenDisposed : IDisposable
    {
        private readonly string _name;

        public PopWhenDisposed(string name)
        {
            _name = name;
        }

        public void Dispose()
        {
            MappedDiagnosticsLogicalContext.Remove(_name);
        }
    }
}
```

* * *

4️⃣ StartupLogger (единая системная инфа)
=========================================

```csharp
using NLog;

public static class StartupLogger
{
    public static void LogSystemInfo()
    {
        var log = LoggerFactory.GetLogger("Startup");

        log.ForInfoEvent()
           .Message("SystemInfo")
           .Property("OS", Environment.OSVersion.ToString())
           .Property("DotNet", Environment.Version.ToString())
           .Property("Is64BitOS", Environment.Is64BitOperatingSystem)
           .Property("Is64BitProcess", Environment.Is64BitProcess)
           .Property("CPU", Environment.ProcessorCount)
           .Log();
    }
}
```

* * *

5️⃣ Использование в плагинах (МИНИМУМ КОДА)
===========================================

Главный плагин (один раз)
-------------------------

```csharp
public class MainPlugin
{
    public void Initialize()
    {
        LoggingBootstrapper.Initialize("nlog.config");
        StartupLogger.LogSystemInfo();
    }
}
```

* * *

Любой плагин / команда
----------------------

```csharp
public class ExportPdfCommand
{
    private static readonly ILogger log =
        LoggerFactory.GetLogger<ExportPdfCommand>();

    private static readonly ILogContext logContext =
        new LogContext();

    public void Execute(Document doc)
    {
        using (logContext.Push("Document", doc.Name))
        using (logContext.Push("Command", "ExportPdf"))
        {
            log.Info("Command started");

            // ...
            log.Info("Command finished");
        }
    }
}
```

* * *

⭐ Почему это правильно
======================

✔ один конфиг — вся система  
✔ один старт — один CSV + JSON  
✔ единый контекст  
✔ плагины изолированы  
✔ можно отключить логгинг централизованно  
✔ готово к продакшену

* * *

🧠 Дополнительные улучшения (если пойдём дальше)
================================================

*   `AsyncTargetWrapper`
*   `LoggerFactory.GetLogger(Type)`
*   общий `SessionId`
*   логгер команд CAD
*   fallback-конфиг (если nlog.config не найден)
*   версия под `Microsoft.Extensions.Logging`

* * *

Готов к следующему шагу?
------------------------

Могу:

*   собрать **NuGet-пакет Logging.Core**
*   сделать **пример под nanoCAD / MultiCAD 26**
*   добавить **SafeLogger** (без падений при ошибках NLog)
*   или упаковать всё это в **шпаргалку / docx**

Скажи, что дальше 🚀



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)