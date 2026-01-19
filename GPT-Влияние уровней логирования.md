# Влияние уровней логирования

**User:** dRz  
**Created:** 1/14/2026 14:06:20  
**Updated:** 1/14/2026 18:40:32  
**Exported:** 1/19/2026 21:22:08  
**Link:** [https://chatgpt.com/c/69677816-6148-8328-aa89-c2e8911e2b56](https://chatgpt.com/c/69677816-6148-8328-aa89-c2e8911e2b56)  

## Prompt:
Nlog

Log.Trace, info, debug
В коде
 Если
 Minlevel=Error
Влияют на скорость приложения?

## Response:
Коротко: **почти не влияют**, если `minlevel=Error` и ниже него события **не доходят до target’ов**.

Развернуто — по этапам.

* * *

1\. Что происходит при вызове `Log.Trace / Debug / Info`
--------------------------------------------------------

Даже при `minlevel=Error` выполняются следующие шаги:

1.  **Вызов метода логгера**
    ```csharp
    logger.Debug("text");
    ```
2.  **Проверка уровня**
    ```csharp
    if (!logger.IsDebugEnabled) return;
    ```

Если уровень отключён — на этом всё заканчивается.

* * *

2\. Что _не_ происходит при `minlevel=Error`
--------------------------------------------

❌ **Не создаётся `LogEventInfo`**  
❌ **Не форматируется сообщение**  
❌ **Не вычисляются layout’ы (`${longdate}`, `${callsite}` и т.д.)**  
❌ **Не выполняется I/O (файл, сеть, async queue)**  
❌ **Не захватывается stack trace**

Это критично: **самая дорогая часть логирования не выполняется**.

* * *

3\. Фактическое влияние на производительность
---------------------------------------------

| Сценарий | Влияние |
| --- | --- |
| `logger.Debug("text")`, уровень выключен | **минимальное** |
| 100k вызовов/сек | обычно < 1–2% CPU |
| Tight loop + лог без условий | может быть заметно |
| Лог с интерполяцией / ToString() | **может быть дорогим** |

* * *

4\. Опасный сценарий (частая ошибка)
------------------------------------

```csharp
logger.Debug($"Result: {HeavyCalculation()}");
```

Даже если `Debug` выключен:

*   `HeavyCalculation()` **выполнится**
*   строка **будет создана**

### Правильно

#### Вариант 1 — проверка уровня

```csharp
if (logger.IsDebugEnabled)
    logger.Debug($"Result: {HeavyCalculation()}");
```

#### Вариант 2 — параметры (рекомендуется)

```csharp
logger.Debug("Result: {result}", HeavyCalculation());
```

NLog **не вычисляет параметры**, если уровень отключён.

* * *

5\. Влияние async logging
-------------------------

Если `minlevel=Error`:

*   async-очередь **не используется**
*   блокировки отсутствуют
*   overhead тот же, что и у sync

Async начинает «стоить» только **после прохождения level-фильтра**.

* * *

6\. Практические рекомендации
-----------------------------

### Можно безопасно:

✔ Оставлять `Trace / Debug / Info` в коде  
✔ Использовать их для диагностики  
✔ Включать уровни только при отладке

### Нужно контролировать:

⚠ Логи в tight loops  
⚠ Интерполяцию строк  
⚠ `ToString()` у тяжёлых объектов  
⚠ `${callsite}` и `${stacktrace}` (дороги, но только если лог реально пишется)

* * *

7\. Итог
--------

**Ответ:**

> При `minlevel=Error` вызовы `Trace / Debug / Info` **практически не влияют** на скорость приложения,  
> **если не вычисляются данные до проверки уровня**.

Если хочешь — могу:

*   показать micro-benchmark
*   разобрать конкретный участок твоего кода
*   дать правила для high-performance CAD-плагинов (nanoCAD / Teigha)

## Prompt:
Log.ForDenugEvent()
. Message(" worked")
. Property("heavy", {heavy()}
. Log()
Если уровень error, метод heavy() Вызываться не должен

## Response:
Да. В приведённом виде **`heavy()` будет вызван**, даже если `minlevel=Error`.

Причина — **C# сначала вычисляет аргументы метода**, а уже потом вызывается сам метод логирования.

* * *

Почему `heavy()` вызывается
---------------------------

```csharp
Log.ForDebugEvent()
   .Message("worked")
   .Property("heavy", heavy()) // ← ВЫЗОВ ЗДЕСЬ
   .Log();
```

Порядок выполнения:

1.  `heavy()` **выполняется**
2.  Результат передаётся в `.Property(...)`
3.  NLog проверяет уровень
4.  Событие отбрасывается

➡ Проверка уровня происходит **слишком поздно**.

* * *

Правильные варианты
-------------------

### ✅ Вариант 1. Явная проверка уровня (надёжно)

```csharp
if (Log.IsDebugEnabled)
{
    Log.ForDebugEvent()
       .Message("worked")
       .Property("heavy", heavy())
       .Log();
}
```

*   `heavy()` **не вызывается**, если Debug отключён
*   Самый предсказуемый вариант

* * *

### ✅ Вариант 2. Ленивое вычисление (лучший стиль)

Если API поддерживает `Func<object>`:

```csharp
Log.ForDebugEvent()
   .Message("worked")
   .Property("heavy", () => heavy())
   .Log();
```

или

```csharp
.Property("heavy", Log.IsDebugEnabled ? heavy() : null)
```

➡ `heavy()` вызывается **только после проверки уровня**

⚠ Работает **только если** реализация `Property()` реально лениво вычисляет значение.

* * *

### ❌ Неправильный вариант

```csharp
.Property("heavy", heavy())
```

*   `heavy()` вызывается всегда
*   Неважно, включён уровень или нет

* * *

Рекомендованный паттерн для тяжёлых вычислений
----------------------------------------------

```csharp
if (Log.IsDebugEnabled)
{
    using (var evt = Log.ForDebugEvent())
    {
        evt.Message("worked");
        evt.Property("heavy", heavy());
        evt.Log();
    }
}
```

или (если поддерживается):

```csharp
Log.ForDebugEvent()
   .Message("worked")
   .Property("heavy", () => heavy())
   .Log();
```

* * *

Итог
----

| Подход | `heavy()` при `minlevel=Error` |
| --- | --- |
| `.Property("x", heavy())` | ❌ вызывается |
| `if (IsDebugEnabled)` | ✅ не вызывается |
| `.Property("x", () => heavy())` | ✅ не вызывается |
| Строковая интерполяция | ❌ вызывается |

**Ключевое правило:**

> Всё, что передаётся как аргумент метода — вычисляется **до** проверки уровня.

Если нужно — могу разобрать конкретно `ForDebugEvent()` (какой это логгер: NLog.Fluent, Serilog-style wrapper, свой extension) и сказать, поддерживает ли он ленивые свойства.

## Prompt:
Подставить в level значение макроса?

## Response:
Коротко: **да, можно**, но **зависит от того, где именно** — в _конфиге_ или _в коде_. В NLog это разные механизмы.

* * *

1\. В `nlog.config` — **можно через переменные**
------------------------------------------------

### Пример: уровень из переменной

```xml
<nlog>
  <variable name="minLevel" value="Error" />

  <rules>
    <logger name="*" minlevel="${var:minLevel}" writeTo="file" />
  </rules>
</nlog>
```

И затем из кода:

```csharp
LogManager.Configuration.Variables["minLevel"] = "Debug";
LogManager.ReconfigExistingLoggers();
```

✔ Работает  
✔ Без перезапуска  
⚠ Влияет на **rules**, не на отдельные вызовы

* * *

2\. Из окружения / CLI / CI
---------------------------

```xml
<variable name="minLevel" value="${environment:LOG_LEVEL:whenEmpty=Error}" />
```

или

```xml
<variable name="minLevel" value="${configsetting:name=LogLevel:default=Error}" />
```

* * *

3\. В коде — **нельзя передать “макрос” в `ForDebugEvent()`**
-------------------------------------------------------------

```csharp
Log.ForLevel("${var:minLevel}") // ❌ невозможно
```

`LogLevel` в коде — это **enum / объект**, не layout.

* * *

4\. Правильный вариант в коде
-----------------------------

### Вариант 1. Условный уровень

```csharp
var level = isVerbose ? LogLevel.Debug : LogLevel.Error;

Log.Log(level, "worked");
```

* * *

### Вариант 2. Проверка уровня

```csharp
if (Log.IsEnabled(LogLevel.Debug))
{
    Log.ForDebugEvent()
       .Message("worked")
       .Log();
}
```

* * *

### Вариант 3. Универсальный метод

```csharp
void LogWithLevel(LogLevel level, string message)
{
    if (!Log.IsEnabled(level))
        return;

    Log.Log(level, message);
}
```

* * *

5\. Что важно понимать концептуально
------------------------------------

| Где | Макросы `${}` | Когда вычисляются |
| --- | --- | --- |
| `nlog.config` | ✅ да | при логировании |
| `layout` | ✅ да | на target |
| `rules` | ⚠ частично | при загрузке |
| **код C#** | ❌ нет | compile/runtime |

**Макросы — это layout’ы**, они не существуют в C#.

* * *

6\. Итог
--------

*   ✔ В **конфиге** — можно подставлять уровень через переменные
*   ✔ Уровень можно менять из кода через `Variables + Reconfig`
*   ❌ В **коде логгера** макросы не работают
*   ✔ В коде — только `LogLevel` и `IsEnabled`

Если нужно:

*   единый `LOG_LEVEL` для **всех плагинов nanoCAD**
*   динамическое переключение без перезапуска
*   привязка к `DEBUG / RELEASE`

могу дать готовый шаблон.

## Prompt:
Targets async=true или
Xsi:type="asyncfile"
Что лучше?

## Response:
Короткий ответ: **`async=true` предпочтительнее**.  
`xsi:type="AsyncWrapper"` / `AsyncTargetWrapper` — современный и рекомендуемый вариант.  
`xsi:type="AsyncFile"` — устаревший и менее гибкий.

Ниже — детали без лишнего.

* * *

1\. Что это на самом деле
-------------------------

### `async="true"` у target’а

```xml
<target name="file"
        xsi:type="File"
        async="true"
        fileName="log.txt" />
```

Фактически NLog **автоматически оборачивает target в `AsyncTargetWrapper`**.

Эквивалентно:

```xml
<target name="file"
        xsi:type="AsyncWrapper">
  <target xsi:type="File"
          fileName="log.txt" />
</target>
```

* * *

### `xsi:type="AsyncFile"`

```xml
<target name="file"
        xsi:type="AsyncFile"
        fileName="log.txt" />
```

Это:

*   специализированный target
*   исторический артефакт
*   меньше настроек
*   хуже сопровождается

* * *

2\. Сравнение
-------------

| Критерий | `async="true"` | `AsyncFile` |
| --- | --- | --- |
| Поддержка | ✅ активная | ⚠ устаревшая |
| Гибкость | ✅ полная | ❌ ограниченная |
| OverflowAction | ✅ да | ❌ нет |
| QueueLimit | ✅ да | ❌ нет |
| Flush / Shutdown | ✅ корректно | ⚠ проблемно |
| Подходит для всех target’ов | ✅ да | ❌ только File |
| Рекомендован | ✅ да | ❌ нет |

* * *

3\. Контроль потери логов (важно)
---------------------------------

При async-логировании ключевые параметры:

```xml
<target xsi:type="File"
        name="file"
        async="true"
        queueLimit="5000"
        overflowAction="Block"
        keepFileOpen="true"
        concurrentWrites="false" />
```

### Пояснения

*   `overflowAction="Block"` — **не терять логи**
*   `Discard` — быстрее, но возможна потеря
*   `queueLimit` — защита от OOM
*   `Shutdown()` корректно дожидается очереди

* * *

4\. Рекомендованный шаблон
--------------------------

```xml
<targets>
  <target name="file"
          xsi:type="File"
          async="true"
          queueLimit="10000"
          overflowAction="Block"
          fileName="${basedir}/logs/app.log"
          layout="${longdate}|${level}|${message}" />
</targets>
```

И в коде:

```csharp
LogManager.Shutdown();
```

(например, в `Terminate()` nanoCAD / Teigha)

* * *

5\. Итог
--------

**Используй:**

```xml
async="true"
```

**Не используй:**

```xml
xsi:type="AsyncFile"
```

Причины:

*   меньше сюрпризов
*   лучше управление очередью
*   корректный shutdown
*   единый механизм для всех target’ов

Если нужно — могу подобрать **оптимальные параметры async** именно под nanoCAD-плагин (UI + batch + падения процесса).

## Prompt:
async="true" неизвестное свойство

## Response:
Это ожидаемо.  
**`async="true"` — не является свойством `FileTarget`.**

Я выше упростил формулировку — исправляю точно.

* * *

Почему возникает ошибка
-----------------------

```xml
<target xsi:type="File" async="true" />
```

❌ `async` **не существует** как XML-атрибут у target’ов  
✔ В NLog **нет синтаксиса** `async="true"`

Асинхронность реализуется **только через `AsyncTargetWrapper`**.

* * *

Правильные варианты
-------------------

### ✅ Вариант 1. Явный `AsyncWrapper` (рекомендуется)

```xml
<targets>
  <target name="file"
          xsi:type="AsyncWrapper"
          queueLimit="10000"
          overflowAction="Block">

    <target xsi:type="File"
            fileName="${basedir}/logs/app.log"
            layout="${longdate}|${level}|${message}" />

  </target>
</targets>
```

* * *

### ❌ Вариант 2. `AsyncFile` (не рекомендуется)

```xml
<target name="file"
        xsi:type="AsyncFile"
        fileName="app.log" />
```

Работает, но:

*   меньше настроек
*   устаревший подход
*   сложнее контролировать потерю логов

* * *

Как включить async из кода (если нужно)
---------------------------------------

```csharp
var file = new FileTarget("file")
{
    FileName = "app.log",
    Layout = "${longdate}|${message}"
};

var asyncFile = new AsyncTargetWrapper(file)
{
    QueueLimit = 10000,
    OverflowAction = AsyncTargetWrapperOverflowAction.Block
};

config.AddTarget(asyncFile);
```

* * *

Критично для стабильности
-------------------------

В async-режиме **обязательно**:

```csharp
LogManager.Shutdown();
```

Иначе часть очереди может не успеть записаться.

* * *

Итог
----

| Способ | Корректен | Рекомендован |
| --- | --- | --- |
| `async="true"` | ❌ нет | ❌ |
| `AsyncFile` | ⚠ | ❌ |
| `AsyncWrapper` | ✅ | ✅ |

Если хочешь — могу:

*   проверить твой `nlog.config`
*   дать шаблон под **nanoCAD / Teigha terminate**
*   разобрать, где возможна потеря логов

## Prompt:
Log XML
Форматировать

## Response:
Понял. Ниже — **практические варианты форматирования логов в XML для NLog**.

* * *

1\. Базовый XML-лог (структурированный)
---------------------------------------

```xml
<target xsi:type="File" name="xmlFile"
        fileName="logs/app.xml"
        layout="${xmlEncode:<?xml version='1.0' encoding='utf-8'?>${newline}<log>${newline}${message}${newline}</log>}"/>
```

❌ Так делать **не рекомендуется** — XML «склеивается», неудобен для парсинга.

* * *

2\. Правильный способ — `XmlLayout` (рекомендуется)
---------------------------------------------------

```xml
<target xsi:type="File" name="xmlFile"
        fileName="logs/app.xml">
  <layout xsi:type="XmlLayout"
          includeAllProperties="true"
          indent="true"
          omitXmlDeclaration="false" />
</target>
```

### Что даёт:

*   корректный XML
*   авто-экранирование
*   читаемая структура
*   поддержка `Property()`

* * *

3\. Пример результата
---------------------

```xml
<logEvent time="2026-01-14 14:02:11.1234"
          level="Info"
          logger="MyApp.Service">
  <message>worked</message>
  <properties>
    <property name="heavy" value="12345" />
  </properties>
</logEvent>
```

* * *

4\. Полный контроль структуры (custom XML)
------------------------------------------

```xml
<layout xsi:type="XmlLayout" indent="true">
  <attribute name="time" layout="${longdate}" />
  <attribute name="level" layout="${level}" />
  <attribute name="thread" layout="${threadid}" />

  <element name="message" layout="${message}" />

  <element name="exception" layout="${exception:format=ToString}" />
</layout>
```

* * *

5\. Логирование свойств из кода
-------------------------------

```csharp
Log.ForInfoEvent()
   .Message("worked")
   .Property("id", 42)
   .Property("mode", "batch")
   .Log();
```

```xml
<layout xsi:type="XmlLayout"
        includeAllProperties="true"
        indent="true" />
```

* * *

6\. Async + XML (корректная комбинация)
---------------------------------------

```xml
<target name="xmlAsync"
        xsi:type="AsyncWrapper"
        queueLimit="5000"
        overflowAction="Block">

  <target xsi:type="File"
          fileName="logs/app.xml">
    <layout xsi:type="XmlLayout"
            indent="true"
            includeAllProperties="true" />
  </target>

</target>
```

* * *

7\. Частые ошибки
-----------------

| Ошибка | Почему плохо |
| --- | --- |
| `${message}` с XML-тегами | ломает валидность |
| Ручная сборка `<tag>` | нет escaping |
| Один root `<log>` | проблемы при append |
| `XmlEncode` вместо `XmlLayout` | устарело |

* * *

8\. Рекомендации
----------------

*   Для машинного анализа → **XML без root**
*   Для XSLT / импорта → **один `<logEvent>` на строку**
*   Для диагностики → `indent="true"`
*   Для больших логов → `indent="false"` (быстрее)

* * *

Если нужно:

*   **XML + CSV + JSON параллельно**
*   **XSD под лог**
*   формат под **ELK / Splunk / ETL**
*   шаблон для nanoCAD-плагинов

скажи, под какую цель.

## Prompt:
()=>heave()
В nlog возвращает имя метода а не значение

## Response:
Это нормальное поведение NLog и ключевая деталь.

`XmlLayout` / `SimpleLayout` **не выполняют `Func<>`**, они получают **сам объект**, т.е. делегат, и логируют его `ToString()` → имя метода.

* * *

Почему так происходит
---------------------

```csharp
.Property("heavy", () => heavy())
```

Фактически в `LogEventInfo.Properties` попадает:

```csharp
Func<object>
```

А дальше:

```csharp
value.ToString()  // => "System.Func`1[System.Object]"
```

или имя метода-делегата.

NLog **не знает**, что это нужно вызвать.

* * *

Что поддерживает NLog «из коробки»
----------------------------------

❌ Ленивые значения через `Func<>` — **НЕ поддерживаются**  
✔ Ленивость реализуется **через проверку уровня**, а не через делегаты

* * *

Правильные варианты
-------------------

### ✅ Вариант 1. Проверка уровня (единственно корректный)

```csharp
if (Log.IsDebugEnabled)
{
    Log.ForDebugEvent()
       .Message("worked")
       .Property("heavy", heavy())
       .Log();
}
```

* * *

### ✅ Вариант 2. Отложить вычисление в `layout` (ограниченно)

```xml
<attribute name="heavy" layout="${event-properties:heavy}" />
```

Но **вычисление всё равно должно быть сделано заранее**.

* * *

### ❌ Вариант 3. `Func<>` в Property (не работает)

```csharp
.Property("heavy", () => heavy()) // ❌
```

* * *

Если нужна настоящая ленивость
------------------------------

### Вариант A. Свой wrapper / helper

```csharp
static void DebugLazy(ILogger log, Func<LogEventInfo> factory)
{
    if (!log.IsDebugEnabled)
        return;

    log.Log(factory());
}
```

* * *

### Вариант B. Кастомный `LayoutRenderer` (продвинутый)

```csharp
[LayoutRenderer("heavy")]
public class HeavyRenderer : LayoutRenderer
{
    protected override void Append(StringBuilder builder, LogEventInfo logEvent)
    {
        builder.Append(Heavy());
    }
}
```

Используется **только когда лог реально пишется**.

* * *

Ключевой вывод
--------------

> NLog **никогда не вызывает делегаты**, переданные как значения.  
> Проверка уровня — единственный штатный механизм ленивости.

* * *

### Практическое правило

| Нужно | Делай |
| --- | --- |
| Не вызывать `heavy()` при Error | `if (IsDebugEnabled)` |
| Ленивые вычисления | Custom `LayoutRenderer` |
| Простая диагностика | обычный `Property()` |

Если хочешь — могу показать **шаблон ленивого логирования** под твой `ForDebugEvent()` fluent-API.

## Prompt:
покажи шаблон ленивого логирования под твой ForDebugEvent() fluent-API.

## Response:
Ниже — **рабочий шаблон ленивого логирования** под fluent-API вида  
`ForDebugEvent().Message().Property().Log()` **без вычисления `heavy()` при отключённом уровне**.

Без делегатов в `Property()` — только корректные механизмы NLog.

* * *

1\. Расширение: `ForDebugLazy`
------------------------------

### Идея

*   Проверка уровня **до** создания `LogEventInfo`
*   `heavy()` вызывается **только если Debug включён**
*   Fluent-стиль сохраняется

* * *

### Реализация

```csharp
public static class NLogLazyExtensions
{
    public static void ForDebugLazy(
        this ILogger logger,
        string message,
        Action<LogEventInfo> enrich)
    {
        if (!logger.IsDebugEnabled)
            return;

        var evt = new LogEventInfo(LogLevel.Debug, logger.Name, message);
        enrich?.Invoke(evt);
        logger.Log(evt);
    }
}
```

* * *

2\. Использование
-----------------

```csharp
log.ForDebugLazy("worked", evt =>
{
    evt.Properties["heavy"] = heavy();   // вызывается ТОЛЬКО при Debug
    evt.Properties["id"] = 42;
});
```

✔ `heavy()` не вызывается при `minlevel=Error`  
✔ Нет `Func<>` в `Property()`  
✔ Полный контроль

* * *

3\. Вариант с fluent-цепочкой (максимально близко к ForDebugEvent)
------------------------------------------------------------------

### Обёртка

```csharp
public sealed class LazyLogBuilder
{
    private readonly ILogger _logger;
    private LogEventInfo? _evt;

    internal LazyLogBuilder(ILogger logger)
    {
        _logger = logger;
        if (logger.IsDebugEnabled)
            _evt = new LogEventInfo(LogLevel.Debug, logger.Name, null);
    }

    public LazyLogBuilder Message(string message)
    {
        if (_evt != null)
            _evt.Message = message;
        return this;
    }

    public LazyLogBuilder Property(string name, Func<object?> valueFactory)
    {
        if (_evt != null)
            _evt.Properties[name] = valueFactory();
        return this;
    }

    public void Log()
    {
        if (_evt != null)
            _logger.Log(_evt);
    }
}
```

### Extension-метод

```csharp
public static LazyLogBuilder ForDebugLazy(this ILogger logger)
    => new LazyLogBuilder(logger);
```

* * *

### Использование

```csharp
log.ForDebugLazy()
   .Message("worked")
   .Property("heavy", () => heavy())   // вызывается ТОЛЬКО при Debug
   .Property("mode", () => GetMode())
   .Log();
```

* * *

4\. Почему это корректно
------------------------

*   Проверка уровня — **самое дешёвое**
*   `Func<>` вызывается **внутри**, а не передаётся в NLog
*   NLog получает **готовые значения**
*   Нет побочных эффектов при отключённом уровне

* * *

5\. Когда использовать именно так
---------------------------------

✔ CAD-плагины (nanoCAD / Teigha)  
✔ Tight loops  
✔ Тяжёлые вычисления  
✔ Частые Debug-логи  
✔ Async targets

* * *

6\. Итоговый паттерн
--------------------

> **Ленивость делается ДО NLog, а не ВНУТРИ него.**

Если нужно — могу:

*   сделать `ForInfoLazy / ForTraceLazy`
*   добавить `Exception()`
*   адаптировать под твой текущий fluent-wrapper
*   вынести в общий `ILoggerFactory` для всех плагинов



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)