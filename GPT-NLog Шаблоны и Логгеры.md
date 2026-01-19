# NLog Шаблоны и Логгеры

**User:** dRz  
**Created:** 1/13/2026 22:43:36  
**Updated:** 1/13/2026 23:00:29  
**Exported:** 1/19/2026 21:21:04  
**Link:** [https://chatgpt.com/c/69669fba-2fd4-832d-8b07-2f310c536187](https://chatgpt.com/c/69669fba-2fd4-832d-8b07-2f310c536187)  

## Prompt:
NLog
Требуется одним шаблоном в sys.log записать информацию о системе при старте add-on
По другому шаблону в addon. Log  пишется информация о работе add-on trace-fatal
Как лучше сделать?
Или идея так себе

## Response:
Коротко: **идея нормальная**, но лучше реализовать её **через отдельный логгер + отдельный target**, а не «одним шаблоном в один файл».

Ниже — рациональная схема без усложнений.

* * *

Рекомендуемая архитектура
-------------------------

### 1️⃣ Разделить по назначению, а не «хитрым шаблоном»

| Назначение | Файл | Logger | Layout |
| --- | --- | --- | --- |
| Информация о системе при старте | `sys.log` | `SystemLogger` | Структурированный (key=value / JSON) |
| Работа add-on | `addon.log` | `AddonLogger` | Читаемый текст / CSV / JSON |

Это **проще**, **прозрачнее** и лучше масштабируется.

* * *

Почему не один шаблон?
----------------------

❌ Минусы одного шаблона:

*   условная логика в layout (`when`, `${event-properties}`)
*   сложно читать
*   сложно фильтровать
*   неудобно расширять

✅ Плюсы раздельных логов:

*   каждый файл решает одну задачу
*   разные уровни логирования
*   разные сроки хранения
*   проще анализ и поддержка

* * *

Практическая реализация
-----------------------

### Logger’ы

```csharp
static class Loggers
{
    public static readonly ILogger System =
        LogManager.GetLogger("SystemLogger");

    public static readonly ILogger Addon =
        LogManager.GetLogger("AddonLogger");
}
```

* * *

### Лог старта add-on (sys.log)

Вызывается **один раз** при загрузке:

```csharp
Loggers.System.Info("Addon startup",
    new
    {
        Os = Environment.OSVersion.ToString(),
        User = Environment.UserName,
        Process = Process.GetCurrentProcess().ProcessName,
        Version = Assembly.GetExecutingAssembly().GetName().Version,
        MemoryMB = Process.GetCurrentProcess().WorkingSet64 / 1024 / 1024
    });
```

Лучше использовать **структурное логирование**.

* * *

NLog.config — пример
--------------------

### Targets

```xml
<targets>

  <target xsi:type="File"
          name="sysFile"
          fileName="${basedir}/logs/sys.log"
          layout="${longdate}|${level}|${message}|${all-event-properties:format=keyvalue}" />

  <target xsi:type="File"
          name="addonFile"
          fileName="${basedir}/logs/addon.log"
          layout="${longdate}|${level}|${logger}|${message}${onexception:inner=${newline}${exception:format=ToString}}" />

</targets>
```

* * *

### Rules

```xml
<rules>

  <logger name="SystemLogger"
          minlevel="Info"
          writeTo="sysFile"
          final="true" />

  <logger name="AddonLogger"
          minlevel="Trace"
          writeTo="addonFile" />

</rules>
```

* * *

Если хочется «совсем правильно»
-------------------------------

### Дополнительно:

*   `sys.log` → **архивировать редко**, хранить долго
*   `addon.log` → **ежедневная ротация**
*   `sys.log` можно писать в **JSON**
*   стартовую инфу логировать **одним событием**, не россыпью

* * *

Альтернатива (если один файл принципиален)
------------------------------------------

Только если **очень надо**:

*   `sys.log`
*   разные layout’ы через:
    *   разные logger’ы
    *   разные `rules`
    *   разные `targets` → один файл

Но это хуже читается и не даёт преимуществ.

* * *

Итог
----

**Лучшее решение**:

*   ✅ отдельный `SystemLogger`
*   ✅ отдельный файл `sys.log`
*   ✅ отдельный шаблон
*   ❌ не усложнять layout условиями

Если хочешь — могу:

*   предложить **JSON-схему sys.log**
*   сделать **единый StartupInfoBuilder**
*   показать вариант с **MDLC / ScopeContext** для add-on логов

## Prompt:
Приложение запускается несколько раз в день
Как сделать что бы в sys.log писалось только раз в день?

## Response:
Задача типовая. Решается **не через NLog-layout**, а через **логику приложения** + при необходимости — минимальную поддержку со стороны NLog.

Ниже — корректные варианты по возрастанию «правильности».

* * *

Вариант 1 (рекомендуемый): маркерный файл / дата запуска
--------------------------------------------------------

**Идея:**  
При старте add-on проверяешь, писал ли ты уже `sys.log` **сегодня**.  
Если писал — ничего не логируешь.

### Реализация

```csharp
static class SystemStartupLogger
{
    private static readonly string MarkerFile =
        Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "logs", "sys.last");

    public static void LogOncePerDay(ILogger log)
    {
        var today = DateTime.UtcNow.Date;

        if (File.Exists(MarkerFile))
        {
            var last = DateTime.Parse(File.ReadAllText(MarkerFile));
            if (last == today)
                return;
        }

        log.Info("System startup",
            new
            {
                Os = Environment.OSVersion.ToString(),
                User = Environment.UserName,
                Process = Process.GetCurrentProcess().ProcessName,
                Version = Assembly.GetExecutingAssembly().GetName().Version
            });

        Directory.CreateDirectory(Path.GetDirectoryName(MarkerFile)!);
        File.WriteAllText(MarkerFile, today.ToString("O"));
    }
}
```

В `OnLoad()` / `Initialize()`:

```csharp
SystemStartupLogger.LogOncePerDay(Loggers.System);
```

### Почему это лучший вариант

*   не зависит от NLog
*   работает стабильно
*   легко тестируется
*   прозрачно

* * *

Вариант 2: проверка последней записи в sys.log
----------------------------------------------

❌ **Не рекомендуется**, но иногда используется.

Алгоритм:

*   открыть `sys.log`
*   прочитать последнюю дату
*   сравнить с `DateTime.Today`

Проблемы:

*   чтение большого файла
*   гонки при параллельном запуске
*   ломается при очистке логов

* * *

Вариант 3: NLog + архив раз в день (частично)
---------------------------------------------

Можно сделать:

*   `sys.log` → `archiveEvery="Day"`
*   писать инфу при каждом старте

```xml
<target xsi:type="File"
        name="sysFile"
        fileName="logs/sys.log"
        archiveEvery="Day"
        archiveNumbering="Date"
        layout="..." />
```

Но:

*   при каждом запуске запись будет
*   просто окажется в новом файле

⚠️ **Это не решает условие «один раз в день»**, а лишь ограничивает файл.

* * *

Вариант 4: Mutex + дата (если возможны параллельные старты)
-----------------------------------------------------------

Если add-on может стартовать одновременно:

```csharp
using var mutex = new Mutex(false, "Global\\MyAddon.SysLog");

if (!mutex.WaitOne(0))
    return;

LogOncePerDay(log);
```

* * *

Чего НЕ стоит делать
--------------------

*   ❌ условия в `layout`
*   ❌ `${when:}` в NLog
*   ❌ хранить состояние в MDLC
*   ❌ надеяться на архивирование

* * *

Итоговая рекомендация
---------------------

**Правильная схема:**

*   sys.log — системный лог
*   запись **один раз в день**
*   контроль через **маркерный файл**
*   логика в коде, не в NLog

Если нужно — могу:

*   оформить это как `ISystemInfoProvider`
*   сделать thread-safe версию
*   добавить хэш конфигурации (лог писать только если среда изменилась)

## Prompt:
Оформи этот чат в docx как есть

## Response:
Документ готов.

**DOCX:**  
Скачать файл — NLog\_syslog\_once\_per\_day.docx

Если нужно:

*   оформить **полный диалог целиком** (вопросы + ответы без сокращений),
*   привести код к **единым классам / namespace**,
*   сделать версию в стиле **шпаргалки / best practices**,

скажи, в каком формате продолжать.

## Prompt:
Весь чат с самого начала в docx без изменений

## Response:
Готово.

**DOCX с полным чатом с самого начала, без правок и переработки текста:**  
Скачать файл — NLog\_full\_chat\_verbatim.docx

Если потребуется:

*   версия **с таймстампами сообщений**,
*   оформление как **протокол / журнал обсуждения**,
*   или объединение с другими чатами по NLog в один DOCX,

скажи, как удобнее.

## Prompt:
Оформи как протокол, с примерами кода

## Response:
Готово.

**DOCX оформлен как протокол обсуждения с архитектурными решениями и примерами кода:**  
Скачать файл — NLog\_protocol\_with\_code.docx

Если нужно:

*   привести документ к формату **внутреннего техрешения (ADR)**,
*   добавить раздел **«Риски и ограничения»**,
*   или расширить примеры (JSON-layout, Mutex, MDLC),

скажи — доработаем в том же файле.



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)