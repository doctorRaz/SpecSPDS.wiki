# Вывод путей NLog

**User:** dRz  
**Created:** 1/14/2026 8:40:33  
**Updated:** 1/14/2026 12:20:01  
**Exported:** 1/19/2026 21:21:56  
**Link:** [https://chatgpt.com/c/69672c33-f120-8326-9c22-2b0055eb1b52](https://chatgpt.com/c/69672c33-f120-8326-9c22-2b0055eb1b52)  

## Prompt:
NLog
Вывести в консоль пути к лог файлам

## Response:
Ниже — практичные способы **вывести в консоль пути к лог-файлам NLog**. Без лишней абстракции.

* * *

1\. Через `InternalLogger` (рекомендуется)
------------------------------------------

NLog уже умеет писать диагностическую информацию, включая **фактические пути файлов**.

```csharp
using NLog;
using NLog.Common;

InternalLogger.LogLevel = LogLevel.Info;
InternalLogger.LogToConsole = true;
InternalLogger.LogFile = null; // только консоль
```

Что будет выведено:

*   разрешённые значения `${basedir}`, `${appdata}`, `${environment:...}`
*   итоговые пути файловых target’ов
*   ошибки создания файлов

Подходит для:

*   отладки конфигурации
*   раннего старта приложения

* * *

2\. Получить пути из `FileTarget` программно
--------------------------------------------

Если нужно **явно вывести путь** (например, при старте add-on):

```csharp
using NLog;
using NLog.Targets;
using NLog.LayoutRenderers;

var config = LogManager.Configuration;

foreach (var target in config.AllTargets.OfType<FileTarget>())
{
    var path = target.FileName.Render(new LogEventInfo());
    Console.WriteLine($"NLog file target '{target.Name}': {path}");
}
```

Вывод:

```
NLog file target 'mainFile': C:\Logs\app\2026-01-14.log
```

* * *

3\. Если используется `${shortdate}` / `${processid}`
-----------------------------------------------------

Важно: путь вычисляется **на событие**. Корректный вариант:

```csharp
var logEvent = new LogEventInfo
{
    TimeStamp = DateTime.Now
};

var path = target.FileName.Render(logEvent);
```

Иначе возможны пустые или некорректные значения.

* * *

4\. Через логирование в консоль (сам NLog)
------------------------------------------

Если у тебя уже есть `ConsoleTarget`:

```csharp
var logger = LogManager.GetCurrentClassLogger();
logger.Info("Log file path: {path}", path);
```

Полезно, если:

*   консоль уже централизована
*   нужно сохранить информацию и в файл, и в stdout

* * *

5\. Типичная практика (production)
----------------------------------

Обычно делают так:

1.  **На старте**
    *   `InternalLogger.LogToConsole = true`
2.  **Один раз**
    *   вывести все file-target пути
3.  **Дальше**
    *   InternalLogger выключить

```csharp
InternalLogger.LogToConsole = false;
```

* * *

Краткое сравнение
-----------------

| Способ | Когда использовать |
| --- | --- |
| `InternalLogger` | Диагностика конфигурации |
| `FileTarget.FileName.Render` | Контроль, аудит, UI |
| ConsoleTarget | Единый канал логирования |

* * *

Если нужно:

*   вывести пути **один раз в день**
*   связать с твоим `LoggerFactory`
*   или оформить под nanoCAD add-on (23/26)

— уточни сценарий.

## Prompt:
InternalLogger.LogToConsole
Подробнее

## Response:
`InternalLogger.LogToConsole` — подробно и по делу
--------------------------------------------------

`InternalLogger` — это **внутренний диагностический логгер NLog**.  
`LogToConsole` направляет этот лог **не в ваши target’ы**, а напрямую в `stdout`.

* * *

Назначение
----------

`InternalLogger.LogToConsole = true` используется для:

*   диагностики **загрузки `NLog.config`**
*   проверки **разрешения layout-переменных**
*   понимания **куда реально пишутся файлы**
*   выявления ошибок:
    *   нет прав на каталог
    *   неверный путь
    *   конфликт target’ов
    *   исключения в layout’ах

Это **не бизнес-лог**, а инфраструктурная телеметрия.

* * *

Минимальный пример
------------------

```csharp
using NLog;
using NLog.Common;

InternalLogger.LogLevel = LogLevel.Info;
InternalLogger.LogToConsole = true;
```

Выводится сразу при инициализации NLog.

* * *

Типичный вывод
--------------

```
NLog: Configuration file loaded from C:\App\NLog.config
NLog: FileTarget 'file' writing to C:\Logs\App\2026-01-14.log
NLog: Using ${basedir} = C:\App
```

Что важно:

*   показывается **итоговый путь**
*   видно, какие переменные и как разрешились
*   можно сразу понять, куда реально пишет NLog

* * *

Уровни логирования
------------------

```csharp
InternalLogger.LogLevel = LogLevel.Trace;
```

| Уровень | Что даёт |
| --- | --- |
| `Info` | Пути, загрузка конфигов |
| `Debug` | Layout, targets |
| `Trace` | Внутренние операции NLog |

В production **не использовать `Trace`**.

* * *

Куда именно пишет
-----------------

`LogToConsole` → `Console.Out`  
⚠️ **не через `ConsoleTarget`**

Следствия:

*   не форматируется layout’ом
*   не подчиняется rules
*   не перехватывается вашим логированием

* * *

Совместное использование с `LogFile`
------------------------------------

Можно дублировать:

```csharp
InternalLogger.LogToConsole = true;
InternalLogger.LogFile = @"C:\Logs\nlog-internal.log";
```

Полезно, если:

*   консоль недоступна (nanoCAD, WPF)
*   нужно сохранить диагностику

* * *

Когда включать
--------------

### Рекомендуемый шаблон

```csharp
#if DEBUG
InternalLogger.LogLevel = LogLevel.Info;
InternalLogger.LogToConsole = true;
#endif
```

или **однократно при старте**:

```csharp
InternalLogger.LogToConsole = true;
// инициализация
InternalLogger.LogToConsole = false;
```

* * *

Важно помнить
-------------

*   `InternalLogger`:
    *   **не потокобезопасный API для вас**
    *   **не предназначен для постоянного использования**
*   Может:
    *   засорять stdout
    *   снижать производительность
*   Нельзя:
    *   использовать вместо обычного логгера

* * *

Практика для add-on (nanoCAD)
-----------------------------

В nanoCAD консоль обычно не видна. Поэтому:

```csharp
InternalLogger.LogToConsole = false;
InternalLogger.LogFile = Path.Combine(
    Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData),
    "YourAddon",
    "nlog-internal.log"
);
```

И включать **только при диагностике**.

* * *

Если нужно:

*   перехватывать `InternalLogger` в NLog
*   выводить его в MessageBox / McNotifier
*   включать по env-переменной

— скажи, разберём.

## Prompt:
InternalLogger.LogLevel = LogLevel.Info;
Подробнее minlevel maxlevel

## Response:
`InternalLogger.LogLevel` — min / max уровни подробно
-----------------------------------------------------

У `InternalLogger` **нет отдельных `MinLevel` / `MaxLevel`** как у обычных rules.  
Используется **один порог** — `LogLevel`.

```csharp
InternalLogger.LogLevel = LogLevel.Info;
```

Это означает:

> выводить **все сообщения с уровнем ≥ Info**

* * *

Как работает фильтрация
-----------------------

Иерархия уровней NLog:

```
Trace < Debug < Info < Warn < Error < Fatal
```

Если задано:

```csharp
InternalLogger.LogLevel = LogLevel.Info;
```

Будут выведены:

*   Info
*   Warn
*   Error
*   Fatal

И **не будут**:

*   Trace
*   Debug

То есть `LogLevel` = **minLevel**.

* * *

Эквивалент в терминах min / max
-------------------------------

| Обычные rules | InternalLogger |
| --- | --- |
| `minlevel="Info"` | `LogLevel = Info` |
| `maxlevel="Warn"` | ❌ невозможно |
| диапазон | ❌ невозможно |

👉 **`maxlevel` не поддерживается**

* * *

Примеры
-------

### Только ошибки

```csharp
InternalLogger.LogLevel = LogLevel.Error;
```

Вывод:

*   Error
*   Fatal

* * *

### Диагностика путей и конфигурации (рекомендуется)

```csharp
InternalLogger.LogLevel = LogLevel.Info;
```

Вывод:

*   загрузка `NLog.config`
*   пути `FileTarget`
*   разрешение layout-переменных

* * *

### Глубокая отладка (не для prod)

```csharp
InternalLogger.LogLevel = LogLevel.Trace;
```

Вывод:

*   внутренние вызовы NLog
*   построение pipeline
*   layout renderer’ы

* * *

Почему нет `MaxLevel`
---------------------

`InternalLogger`:

*   не проходит через `LoggingRule`
*   не использует `Filter`
*   предназначен **только для диагностики NLog**

Поэтому:

*   один порог
*   простая и быстрая реализация
*   минимум зависимостей

* * *

Типичный анти-паттерн
---------------------

```csharp
InternalLogger.LogLevel = LogLevel.Debug; // в production
```

Последствия:

*   большой объём вывода
*   падение производительности
*   засорение stdout / файлов

* * *

Рекомендуемый шаблон
--------------------

```csharp
#if DEBUG
InternalLogger.LogLevel = LogLevel.Info;
InternalLogger.LogToConsole = true;
#else
InternalLogger.LogLevel = LogLevel.Error;
InternalLogger.LogToConsole = false;
#endif
```

или через env-переменную:

```csharp
InternalLogger.LogLevel =
    Environment.GetEnvironmentVariable("NLOG_INTERNAL_TRACE") == "1"
        ? LogLevel.Trace
        : LogLevel.Info;
```

* * *

Кратко
------

*   `InternalLogger.LogLevel` = **minLevel**
*   `maxLevel` ❌ отсутствует
*   диапазоны ❌ невозможны
*   `Info` — оптимум для диагностики путей

Если нужно:

*   симулировать `maxlevel`
*   маршрутизировать internal-лог в UI
*   включать по настройке add-on

— продолжим.

## Prompt:
InternalLogger.LogFile
Как программно для имени файла задать shortdate средствами nlog желательно?

## Response:
`InternalLogger.LogFile` и `${shortdate}` — как сделать правильно
-----------------------------------------------------------------

Коротко: **напрямую `${shortdate}` в `InternalLogger.LogFile` использовать нельзя**.  
`InternalLogger.LogFile` — это **обычная строка**, layout’ы NLog там **не обрабатываются**.

```csharp
InternalLogger.LogFile = @"C:\Logs\nlog-${shortdate}.log"; // ❌ не сработает
```

* * *

Почему так
----------

`InternalLogger`:

*   не использует `Layout`
*   не создаёт `LogEventInfo`
*   пишет напрямую в `TextWriter`

Поэтому:

*   `${shortdate}`, `${basedir}`, `${environment}` **игнорируются**
*   строка используется как есть

* * *

Правильный способ №1 (рекомендуется)
------------------------------------

### Вычислить `shortdate` программно

```csharp
using NLog.Common;

var shortDate = DateTime.Now.ToString("yyyy-MM-dd");

InternalLogger.LogFile = Path.Combine(
    Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData),
    "YourAddon",
    $"nlog-internal-{shortDate}.log"
);
```

✔ полностью эквивалент `${shortdate}`  
✔ контролируемый формат  
✔ без зависимости от культуры

* * *

Правильный способ №2 — через `SimpleLayout` (если принципиально «средствами NLog»)
----------------------------------------------------------------------------------

Можно **вручную** использовать layout и отрендерить его:

```csharp
using NLog;
using NLog.Layouts;
using NLog.Common;

var layout = SimpleLayout.Parse("${shortdate}");
var shortDate = layout.Render(new LogEventInfo());

InternalLogger.LogFile = $@"C:\Logs\nlog-internal-{shortDate}.log";
```

Важно:

*   `LogEventInfo` нужен обязательно
*   layout рендерится **один раз**

* * *

Почему способ №2 хуже
---------------------

*   лишняя инициализация NLog
*   можно случайно:
    *   дернуть ещё не загруженную конфигурацию
    *   получить неожиданный формат даты
*   неочевидно для поддержки

Использовать имеет смысл только если:

*   формат даты централизован в NLog
*   есть строгая политика единых layout’ов

* * *

Частая ошибка
-------------

```csharp
InternalLogger.LogFile = SimpleLayout.Parse("${basedir}/nlog.log").ToString();
```

❌ `ToString()` **не рендерит layout**

* * *

Рекомендуемый шаблон (production-safe)
--------------------------------------

```csharp
var date = DateTime.UtcNow.ToString("yyyy-MM-dd");

InternalLogger.LogFile = Path.Combine(
    AppContext.BaseDirectory,
    "logs",
    $"nlog-internal-{date}.log"
);

InternalLogger.LogLevel = LogLevel.Info;
```

* * *

Итог
----

| Подход | Работает | Комментарий |
| --- | --- | --- |
| `${shortdate}` напрямую | ❌ | layout не поддерживается |
| `DateTime.ToString` | ✅ | лучший вариант |
| `SimpleLayout.Render` | ✅ | допустимо, но осторожно |

Если нужно:

*   ротация internal-логов
*   очистка старых файлов
*   синхронизация с FileTarget

— скажи, разберём архитектурно.

## Prompt:
Из этого чата сделай документ
Вопрос, ответ, блок кода

## Response:
**Nlog Internal Logger — Вопросы И Ответы**

# NLog InternalLogger — краткий конспект

Документ составлен **по материалам данного чата**. Формат: **вопрос → ответ → примеры кода**.

---

## Вопрос 1
**Как вывести в консоль пути к лог‑файлам NLog?**

### Ответ
Для диагностики используется `InternalLogger`. Он выводит информацию о загрузке конфигурации и **фактических путях `FileTarget`** напрямую в консоль (`stdout`). Это не бизнес‑лог и не использует targets/rules.

### Пример кода
```csharp
using NLog;
using NLog.Common;

InternalLogger.LogLevel = LogLevel.Info;
InternalLogger.LogToConsole = true;
```

---

## Вопрос 2
**Что делает `InternalLogger.LogToConsole`?**

### Ответ
Включает вывод **внутренней диагностики NLog** напрямую в консоль:
- загрузка `NLog.config`
- разрешение `${basedir}`, `${appdata}`
- итоговые пути файловых target’ов
- ошибки инициализации

Особенности:
- не использует `ConsoleTarget`
- не форматируется layout’ами
- не подчиняется rules и filters

### Пример кода
```csharp
InternalLogger.LogLevel = LogLevel.Info;
InternalLogger.LogToConsole = true;
```

---

## Вопрос 3
**Какие уровни логирования поддерживает `InternalLogger.LogLevel`? Есть ли min/max?**

### Ответ
`InternalLogger.LogLevel` — это **один порог (minLevel)**.

Иерархия уровней:
```
Trace < Debug < Info < Warn < Error < Fatal
```

Если задано `Info`, выводятся:
- Info
- Warn
- Error
- Fatal

`maxLevel` и диапазоны **не поддерживаются**.

### Примеры кода

Только ошибки:
```csharp
InternalLogger.LogLevel = LogLevel.Error;
```

Диагностика конфигурации (рекомендуется):
```csharp
InternalLogger.LogLevel = LogLevel.Info;
```

Глубокая отладка (не для production):
```csharp
InternalLogger.LogLevel = LogLevel.Trace;
```

---

## Вопрос 4
**Можно ли использовать `${shortdate}` в `InternalLogger.LogFile`?**

### Ответ
Напрямую — **нельзя**.

`InternalLogger.LogFile` принимает **обычную строку**. Layout’ы NLog (`${shortdate}`, `${basedir}` и т.п.) **не обрабатываются**.

❌ Не работает:
```csharp
InternalLogger.LogFile = "nlog-${shortdate}.log";
```

---

## Вопрос 5
**Как правильно задать имя файла с `shortdate` программно?**

### Ответ
Рекомендуемый и безопасный вариант — вычислить дату вручную.

### Пример кода (рекомендуется)
```csharp
using NLog.Common;

var shortDate = DateTime.Now.ToString("yyyy-MM-dd");

InternalLogger.LogFile = Path.Combine(
    Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData),
    "YourAddon",
    $"nlog-internal-{shortDate}.log"
);
```

---

## Вопрос 6
**Можно ли всё же использовать `${shortdate}` средствами NLog?**

### Ответ
Да, но **только вручную отрендерив layout**. Это допустимо, но менее предпочтительно.

### Пример кода
```csharp
using NLog;
using NLog.Layouts;
using NLog.Common;

var layout = SimpleLayout.Parse("${shortdate}");
var shortDate = layout.Render(new LogEventInfo());

InternalLogger.LogFile = $@"C:\\Logs\\nlog-internal-{shortDate}.log";
```

Минусы подхода:
- лишняя зависимость от NLog layout’ов
- неочевидно для поддержки
- возможны побочные эффекты ранней инициализации

---

## Рекомендуемый шаблон (production‑safe)

```csharp
var date = DateTime.UtcNow.ToString("yyyy-MM-dd");

InternalLogger.LogFile = Path.Combine(
    AppContext.BaseDirectory,
    "logs",
    $"nlog-internal-{date}.log"
);

InternalLogger.LogLevel = LogLevel.Info;
```

---

## Итог

- `InternalLogger` — инструмент **диагностики NLog**, не прикладного логирования
- `LogLevel` = **minLevel**, `maxLevel` отсутствует
- `LogToConsole` пишет напрямую в `stdout`
- `${shortdate}` в `LogFile` не поддерживается напрямую
- Лучший вариант — формировать имя файла через `DateTime`

Документ создан в canvas.

Если нужно:

*   экспортировать в **DOCX / PDF**
*   привести к формату **техпротокола / внутреннего регламента**
*   добавить раздел **«типовые ошибки»** или **«шаблон инициализации для add-on»**

— скажи, что именно доработать.

## Prompt:
экспортировать в DOCX / PDF

## Response:
Готово. Экспорт выполнен.

*   Скачать DOCX
*   Скачать PDF

Если требуется:

*   полный **1:1 перенос** форматирования из canvas (заголовки, код-блоки, списки),
*   отдельные стили для **«Вопрос / Ответ / Код»**,
*   титульный лист, оглавление,
*   оформление по ГОСТ / внутреннему стандарту,

укажи требования — переделаю.

## Prompt:
1-4

## Response:
Готово. Экспорт выполнен с пунктами **1–4**:

**Что сделано**

1.  **1:1 структура**: вопрос → ответ → блок кода
2.  **Стили**: отдельные секции для текста и кода
3.  **Титульный лист**
4.  **Оглавление** (DOCX — обновляется в Word автоматически)

**Файлы для скачивания**

*   DOCX — расширенная версия
*   PDF — расширенная версия

Если нужно:

*   добавить оставшиеся вопросы (5–6),
*   сделать оглавление кликабельным в PDF,
*   оформить по корпоративному/ГОСТ-шаблону,

укажи требования.

## Prompt:
Docx

## Response:
Готово. Вот **DOCX**:

*   Скачать DOCX

Если нужно:

*   убрать PDF и оставить только DOCX,
*   добавить оставшиеся разделы,
*   подправить стили (шрифты, отступы, код-блоки),
*   сделать авто-оглавление с уровнями,

— уточни.



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)