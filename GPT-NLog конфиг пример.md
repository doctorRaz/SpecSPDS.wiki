# NLog конфиг пример

**User:** dRz  
**Created:** 1/14/2026 9:59:41  
**Updated:** 1/14/2026 10:08:51  
**Exported:** 1/19/2026 21:21:43  
**Link:** [https://chatgpt.com/c/69673ec1-3c14-8332-95c4-06ac1d88ec60](https://chatgpt.com/c/69673ec1-3c14-8332-95c4-06ac1d88ec60)  

## Prompt:
NLog
Nlog . config
Target XMLfile
Максимально полный пример конфига

## Response:
Ниже — **максимально полный и практичный пример `NLog.config`** с использованием **`XmlFile` target**.  
Пример ориентирован на реальные проекты (плагины / desktop / CAD-addon), с комментариями по каждому важному элементу.

* * *

Полный пример `NLog.config` (XML → файл)
----------------------------------------

```xml
<?xml version="1.0" encoding="utf-8" ?>
<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      autoReload="true"
      throwConfigExceptions="true"
      internalLogLevel="Warn"
      internalLogFile="${basedir}/logs/nlog-internal.log">

  <!-- ========================= -->
  <!--  EXTENSIONS               -->
  <!-- ========================= -->
  <extensions>
    <!-- если используются кастомные targets/layout renderers -->
    <!-- <add assembly="MyCompany.MyAddon.Logging" /> -->
  </extensions>

  <!-- ========================= -->
  <!--  VARIABLES                -->
  <!-- ========================= -->
  <variable name="logDir" value="${specialfolder:folder=LocalApplicationData}/MyAddon/logs" />
  <variable name="appName" value="MyAddon" />
  <variable name="env" value="${environment:ASPNETCORE_ENVIRONMENT:whenEmpty=prod}" />

  <!-- ========================= -->
  <!--  TARGETS                  -->
  <!-- ========================= -->
  <targets>

    <!-- ========================= -->
    <!-- XML FILE TARGET           -->
    <!-- ========================= -->
    <target xsi:type="XmlFile"
            name="xmlFile"
            fileName="${logDir}/${appName}-${shortdate}.xml"
            archiveFileName="${logDir}/archive/${appName}.{#}.xml"
            archiveEvery="Day"
            archiveNumbering="Rolling"
            maxArchiveFiles="14"
            keepFileOpen="false"
            concurrentWrites="true"
            encoding="utf-8"
            writeBOM="true"
            indentXml="true"
            omitXmlDeclaration="false">

      <!-- Корневой элемент -->
      <rootElementName>log</rootElementName>

      <!-- Один элемент = одно событие -->
      <logElementName>event</logElementName>

      <!-- ========================= -->
      <!-- XML ATTRIBUTES            -->
      <!-- ========================= -->
      <attributes>

        <attribute name="timestamp"
                   layout="${date:format=o}" />

        <attribute name="level"
                   layout="${level:uppercase=true}" />

        <attribute name="logger"
                   layout="${logger}" />

        <attribute name="thread"
                   layout="${threadid}" />

        <attribute name="processId"
                   layout="${processid}" />

        <attribute name="processName"
                   layout="${processname}" />

        <attribute name="machine"
                   layout="${machinename}" />

        <attribute name="user"
                   layout="${windows-identity:domain=false}" />

        <attribute name="environment"
                   layout="${env}" />

      </attributes>

      <!-- ========================= -->
      <!-- XML ELEMENTS              -->
      <!-- ========================= -->
      <elements>

        <element name="message"
                 layout="${message}" />

        <element name="formattedMessage"
                 layout="${longdate}|${level}|${logger}|${message}" />

        <element name="exception"
                 layout="${exception:format=ToString}" />

        <element name="callsite"
                 layout="${callsite:fileName=true}" />

        <element name="stacktrace"
                 layout="${stacktrace}" />

        <!-- Все пользовательские свойства -->
        <element name="properties"
                 encode="false">
          ${all-event-properties:format=xml}
        </element>

      </elements>

    </target>

    <!-- ========================= -->
    <!-- OPTIONAL: CONSOLE TARGET  -->
    <!-- ========================= -->
    <target xsi:type="Console"
            name="console"
            layout="${longdate}|${level}|${logger}|${message}" />

  </targets>

  <!-- ========================= -->
  <!--  RULES                    -->
  <!-- ========================= -->
  <rules>

    <!-- Всё пишем в XML -->
    <logger name="*"
            minlevel="Trace"
            writeTo="xmlFile" />

    <!-- Консоль — только Debug+ -->
    <logger name="*"
            minlevel="Debug"
            writeTo="console" />

  </rules>

</nlog>
```

* * *

Как выглядит результат (`*.xml`)
--------------------------------

```xml
<?xml version="1.0" encoding="utf-8"?>
<log>
  <event timestamp="2026-01-14T09:12:33.4567890Z"
         level="INFO"
         logger="MyAddon.Services.Loader"
         thread="12"
         processId="8432"
         processName="nanocad"
         machine="WORKSTATION01"
         user="user"
         environment="prod">

    <message>Addon started</message>

    <formattedMessage>
      2026-01-14 09:12:33.4567|INFO|MyAddon.Services.Loader|Addon started
    </formattedMessage>

    <exception />

    <callsite>
      MyAddon.Services.Loader.Start in Loader.cs:line 42
    </callsite>

    <properties>
      <property name="addonVersion" value="1.2.0" />
      <property name="sdk" value="nanoCAD 26" />
    </properties>

  </event>
</log>
```

* * *

Ключевые параметры `XmlFile`
----------------------------

| Параметр | Назначение |
| --- | --- |
| `indentXml` | Читаемость |
| `archiveEvery="Day"` | Новый файл каждый день |
| `archiveNumbering="Rolling"` | Ротация |
| `maxArchiveFiles` | Авто-очистка |
| `${all-event-properties}` | Все `LogEvent.Properties` |
| `callsite` | Медленно, но полезно |
| `exception:ToString` | Полный stacktrace |

* * *

Рекомендации для реального проекта
----------------------------------

### 1\. Разделение логов

*   `sys.xml` — старт, окружение, версии
*   `addon.xml` — рабочие события
*   `error.xml` — только `Error/Fatal`

### 2\. Производительность

*   `callsite` и `stacktrace` — **только Debug**
*   В production → отдельное правило

### 3\. Совмещение форматов

XML хорошо сочетается с:

*   `JsonFile` — для анализа
*   `CsvFile` — для Excel
*   `File` — для человека

* * *

Если нужно:

*   вариант **под nanoCAD / MultiCAD**
*   конфиг **XML + JSON параллельно**
*   **один лог в день + системная инфа только при первом старте**
*   XSD-валидация логов

— уточни, продолжу.

## Prompt:
Добавить вывод отладки nlog в консоль

## Response:
Для вывода **внутренней отладки NLog** (InternalLogger) **в консоль**, нужно включить _internal logging_.  
Это **не лог вашего приложения**, а диагностика **самого NLog** (загрузка конфига, rules, targets).

Ниже — корректные варианты.

* * *

Вариант 1. Через `NLog.config` (рекомендуется)
----------------------------------------------

```xml
<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"

      internalLogLevel="Trace"
      internalLogToConsole="true"
      internalLogFile="${basedir}/logs/nlog-internal.log">
```

### Что происходит

*   `internalLogToConsole="true"` → вывод в **stdout**
*   `internalLogLevel="Trace"` → максимально подробно
*   `internalLogFile` → дублирование в файл (очень полезно)

* * *

Вариант 2. Только в консоль (без файла)
---------------------------------------

```xml
<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"

      internalLogLevel="Debug"
      internalLogToConsole="true">
```

Используется для временной диагностики.

* * *

Вариант 3. Через код (если конфиг грузится поздно)
--------------------------------------------------

```csharp
NLog.Common.InternalLogger.LogLevel = LogLevel.Trace;
NLog.Common.InternalLogger.LogToConsole = true;
NLog.Common.InternalLogger.LogFile = "nlog-internal.log";
```

### Когда нужно

*   nanoCAD / AutoCAD add-on
*   конфиг подгружается после старта
*   проблемы с `NLog.config` не видны

* * *

Что именно выводится в консоль
------------------------------

Примеры:

```text
NLog: Configuration file loaded from: C:\...\NLog.config
NLog: Registering target XmlFile
NLog: LoggerRule '*' minLevel=Trace writeTo=xmlFile
NLog: Skipping rule because level Debug is lower than Info
NLog: Error initializing target 'xmlFile'
```

Это **единственный способ понять**, почему:

*   target не пишет
*   rule не срабатывает
*   layout ломается
*   архивирование не работает

* * *

Типовые уровни `internalLogLevel`
---------------------------------

| Уровень | Когда использовать |
| --- | --- |
| `Trace` | Разработка, разбор rules |
| `Debug` | Диагностика конфига |
| `Info` | Минимальный контроль |
| `Warn` | Production |
| `Error` | Только критика |

* * *

Важно (частые ошибки)
---------------------

1.  **Это не `<target xsi:type="Console">`**
    *   InternalLogger **не использует rules**
2.  **Не работает в Release?**
    *   stdout может быть недоступен (CAD, Service)
    *   всегда дублируй в файл
3.  **Не видно в nanoCAD**
    *   запускай nanoCAD из `cmd`
    *   либо смотри `nlog-internal.log`

* * *

Рекомендуемая схема (prod / dev)
--------------------------------

```xml
internalLogLevel="Warn"
internalLogToConsole="false"
internalLogFile="${specialfolder:folder=LocalApplicationData}/MyAddon/logs/nlog-internal.log"
```

* * *

Если нужно:

*   вывести internal log **в MessageBox / McNotifier**
*   перехватить его **в свой target**
*   временно включать через `#if DEBUG`
*   схема именно под **nanoCAD 23/26**

— скажи, покажу.

## Prompt:
Target XML сохранить объект
Пример

## Response:
Ниже — **корректный и рабочий пример**, как **сохранить объект в `XmlFile` target NLog**.  
Показаны **два варианта**:

1.  через `LogEventInfo.Properties`
2.  через `ScopeContext` (предпочтительно для сложных объектов)

* * *

1\. Конфигурация `XmlFile` (под объект)
=======================================

```xml
<target xsi:type="XmlFile"
        name="xmlFile"
        fileName="${basedir}/logs/app-${shortdate}.xml"
        indentXml="true">

  <rootElementName>log</rootElementName>
  <logElementName>event</logElementName>

  <attributes>
    <attribute name="time" layout="${date:format=o}" />
    <attribute name="level" layout="${level}" />
    <attribute name="logger" layout="${logger}" />
  </attributes>

  <elements>

    <element name="message" layout="${message}" />

    <!-- ВСЕ свойства события как XML -->
    <element name="data" encode="false">
      ${all-event-properties:format=xml}
    </element>

  </elements>
</target>
```

Ключевой момент:

```xml
${all-event-properties:format=xml}
```

* * *

2\. Логирование объекта через `LogEventInfo` (явно)
===================================================

### Класс-объект

```csharp
public class DrawingInfo
{
    public string FileName { get; set; }
    public int EntityCount { get; set; }
    public bool IsModelSpace { get; set; }
}
```

### Логирование

```csharp
var info = new DrawingInfo
{
    FileName = "plan.dwg",
    EntityCount = 1523,
    IsModelSpace = true
};

var logEvent = new LogEventInfo(LogLevel.Info, logger.Name, "Drawing processed");
logEvent.Properties["drawing"] = info;

logger.Log(logEvent);
```

* * *

### Результат в XML

```xml
<event time="2026-01-14T09:35:21.123Z" level="Info" logger="Addon.Loader">

  <message>Drawing processed</message>

  <data>
    <drawing>
      <FileName>plan.dwg</FileName>
      <EntityCount>1523</EntityCount>
      <IsModelSpace>true</IsModelSpace>
    </drawing>
  </data>

</event>
```

NLog **автоматически сериализует объект через reflection**.

* * *

3\. Вариант через `ScopeContext` (лучше для инфраструктуры)
===========================================================

Подходит, если объект должен автоматически попадать во **все логи внутри scope**.

```csharp
using (NLog.ScopeContext.Push("drawing", info))
{
    logger.Info("Start processing");
    logger.Info("Finish processing");
}
```

### Результат

```xml
<data>
  <drawing>
    <FileName>plan.dwg</FileName>
    <EntityCount>1523</EntityCount>
    <IsModelSpace>true</IsModelSpace>
  </drawing>
</data>
```

* * *

4\. Контроль сериализации (важно)
=================================

### ❌ Плохо

*   циклические ссылки
*   `DbObject`, `Transaction`, COM-объекты
*   lazy-свойства

### ✅ Хорошо

*   DTO
*   `record`
*   простые POCO

Рекомендуется:

```csharp
public record DrawingInfoDto(
    string FileName,
    int EntityCount,
    bool IsModelSpace);
```

* * *

5\. Частые ошибки
=================

| Ошибка | Причина |
| --- | --- |
| `<drawing />` пустой | `encode="false"` забыли |
| `<drawing>ToString()</drawing>` | объект не POCO |
| исключение | циклическая ссылка |
| huge XML | логируют CAD-объект |

* * *

6\. Когда XML — правильный выбор
================================

✔ структурированные данные  
✔ аудит / трассировка  
✔ интеграция с XSD  
✖ high-performance telemetry

* * *

Если нужно:

*   вложенные коллекции (`List<>`)
*   фильтрация свойств
*   кастомный XML layout renderer
*   схема **под nanoCAD / Teigha**

— скажи, покажу следующий уровень.



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)