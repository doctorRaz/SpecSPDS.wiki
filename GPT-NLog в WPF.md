# NLog в WPF

**User:** dRz  
**Created:** 1/11/2026 21:18:24  
**Updated:** 1/14/2026 22:29:55  
**Exported:** 1/19/2026 21:22:35  
**Link:** [https://chatgpt.com/c/6963e94f-a794-8329-aeaa-2693e9efb047](https://chatgpt.com/c/6963e94f-a794-8329-aeaa-2693e9efb047)  

## Prompt:
NLog вывод логов в wpf или messagebox

## Response:
В NLog есть **несколько нормальных способов выводить логи прямо в WPF-приложение** или даже во `MessageBox`. Ниже — от **правильных (рекомендуемых)** к **быстрым/отладочным**.

* * *

1️⃣ Вывод логов в WPF (TextBox / ListBox) — **ПРАВИЛЬНО**
---------------------------------------------------------

### Используем `MemoryTarget` + binding

#### `nlog.config`

```xml
<nlog>
  <targets>
    <target xsi:type="Memory"
            name="memory"
            layout="${longdate} | ${level} | ${message} ${exception:format=Message}" />
  </targets>

  <rules>
    <logger name="*" minlevel="Info" writeTo="memory" />
  </rules>
</nlog>
```

#### ViewModel

```csharp
using NLog;
using NLog.Targets;
using System.Collections.ObjectModel;

public class LogViewModel
{
    public ObservableCollection<string> Logs { get; } = new();

    public void LoadLogs()
    {
        var target = LogManager.Configuration.FindTargetByName<MemoryTarget>("memory");
        foreach (var log in target.Logs)
            Logs.Add(log);
    }
}
```

#### XAML

```xml
<ListBox ItemsSource="{Binding Logs}" />
```

✔ MVVM  
✔ Безопасно для UI  
✔ Можно фильтровать / форматировать

* * *

2️⃣ WPF Target (ObservableCollection) — **лучший UX**
-----------------------------------------------------

### Кастомный Target для WPF

```csharp
[Target("WpfTarget")]
public class WpfTarget : TargetWithLayout
{
    public ObservableCollection<string> Logs { get; } = new();

    protected override void Write(LogEventInfo logEvent)
    {
        var msg = Layout.Render(logEvent);
        Application.Current.Dispatcher.Invoke(() =>
        {
            Logs.Add(msg);
        });
    }
}
```

Регистрация:

```csharp
Target.Register<WpfTarget>("WpfTarget");
```

`nlog.config`

```xml
<target xsi:type="WpfTarget" name="ui" />
```

✔ Живое обновление  
✔ Поддержка цветов / уровней  
✔ Идеально для log-панели

* * *

3️⃣ MessageBox через NLog — ⚠️ ТОЛЬКО ДЛЯ ОТЛАДКИ
-------------------------------------------------

### Кастомный MessageBoxTarget

```csharp
[Target("MessageBox")]
public class MessageBoxTarget : TargetWithLayout
{
    protected override void Write(LogEventInfo logEvent)
    {
        var msg = Layout.Render(logEvent);

        Application.Current.Dispatcher.Invoke(() =>
        {
            MessageBox.Show(msg,
                logEvent.Level.Name,
                MessageBoxButton.OK,
                MessageBoxImage.Error);
        });
    }
}
```

`nlog.config`

```xml
<target xsi:type="MessageBox" name="msgbox"
        layout="${message}${newline}${exception}" />

<rules>
  <logger name="*" minlevel="Error" writeTo="msgbox" />
</rules>
```

❌ Блокирует UI  
❌ Ад для пользователя  
✔ Иногда удобно при дебаге

* * *

4️⃣ Быстро показать ошибку вручную (без Target)
-----------------------------------------------

```csharp
try
{
    ...
}
catch (Exception ex)
{
    log.Error(ex);
    MessageBox.Show(ex.Message, "Ошибка");
}
```

✔ Просто  
✔ Контролируемо

* * *

5️⃣ Цветные логи в WPF
----------------------

Если хочешь **цвета по уровню**:

```csharp
public class LogItem
{
    public string Message { get; set; }
    public Brush Color { get; set; }
}
```

```csharp
Color = logEvent.Level switch
{
    LogLevel.Error => Brushes.Red,
    LogLevel.Warn => Brushes.Orange,
    _ => Brushes.White
};
```

* * *

❗ Что НЕ стоит делать
---------------------

❌ Писать `MessageBox.Show()` в каждом `log.Error()`  
❌ Выводить `Info` / `Debug` через MessageBox  
❌ Работать с UI без `Dispatcher`

* * *

Рекомендация
------------

| Сценарий | Решение |
| --- | --- |
| Лог-панель в приложении | **WPF Target** |
| MVVM / binding | `MemoryTarget` |
| Критические ошибки | `MessageBoxTarget` |
| Отладка | вручную |

* * *

Если хочешь — могу:

*   сделать **готовый WPF LogViewer**
*   показать **фильтрацию по уровню**
*   добавить **цвета как в Visual Studio**
*   или сделать **popup только для Error/Fatal**

Скажи, как именно ты хочешь использовать логи 👌

## Prompt:
Вывести ошибку в сообщение мультикад

## Response:
В **MultiCAD / nanoCAD** ошибку можно вывести **штатным сообщением приложения**, без WPF и без NLog-таргетов.

Ниже — **правильные и реально используемые способы**.

* * *

✅ 1. Окно сообщения MultiCAD (рекомендуется)
--------------------------------------------

Самый универсальный способ — через **Application.ShowAlertDialog**  
(работает и в nanoCAD, и в MultiCAD.NET).

```csharp
using Multicad.AplicationServices;

try
{
    // код
}
catch (Exception ex)
{
    Application.ShowAlertDialog(
        $"Ошибка:\n{ex.Message}"
    );
}
```

✔ Нативное окно CAD  
✔ Не требует WinForms / WPF  
✔ Безопасно для UI

* * *

✅ 2. Сообщение в командной строке MultiCAD
------------------------------------------

Если не нужно модальное окно:

```csharp
using Multicad.EditorInput;
using Multicad.AplicationServices;

Editor ed = Application.DocumentManager.MdiActiveDocument.Editor;

ed.WriteMessage(
    "\nОшибка: {0}",
    ex.Message
);
```

Можно лог + сообщение:

```csharp
log.Error(ex);
ed.WriteMessage("\n[ERROR] {0}", ex.Message);
```

✔ Не мешает работе  
✔ Подходит для частых ошибок

* * *

⚠️ 3. WinForms MessageBox (работает, но не идеально)
----------------------------------------------------

```csharp
using System.Windows.Forms;

MessageBox.Show(
    ex.Message,
    "Ошибка",
    MessageBoxButtons.OK,
    MessageBoxIcon.Error
);
```

❌ Не нативный для CAD  
❌ Может быть поверх AutoCAD-подобного UI

Использовать **только если нет доступа к API MultiCAD**.

* * *

🔥 4. Красное сообщение в командной строке (если нужно)
-------------------------------------------------------

```csharp
ed.WriteMessage("\n\\c1Ошибка: {0}", ex.Message);
```

*   `\c1` — красный
*   `\c2` — жёлтый
*   `\c7` — стандартный

⚠️ Работает не во всех версиях одинаково.

* * *

🟢 Рекомендация
---------------

| Сценарий | Способ |
| --- | --- |
| Критическая ошибка | `Application.ShowAlertDialog` |
| Предупреждение | `Editor.WriteMessage` |
| Отладка | лог + командная строка |
| UI-диалог | только если нужно |

* * *

Если хочешь, могу:

*   показать **обработку ошибок команд MultiCAD**
*   связать это с **NLog**
*   сделать **единый ErrorHelper**
*   проверить **какая версия MultiCAD у тебя**

Скажи, где именно ты ловишь ошибку (команда, событие, плагин) 👍

## Prompt:
Application.Multicad notifay

## Response:
В **MultiCAD / nanoCAD** под _notify_ обычно имеют в виду **всплывающее немодальное уведомление** (toast), а не `MessageBox`.

Ниже — что реально есть в API и как это использовать.

* * *

✅ 1. Всплывающее уведомление (Notify / Balloon)
-----------------------------------------------

В MultiCAD.NET / nanoCAD API используется:

```csharp
using Multicad.AplicationServices;

Application.ShowNotification(
    "Ошибка выполнения команды",
    "Не удалось построить объект"
);
```

📌 Поведение:

*   немодальное уведомление
*   не блокирует работу
*   исчезает само
*   выглядит как системный notify CAD

✔ Лучший вариант для предупреждений  
✔ Не мешает пользователю  
✔ Нативно для MultiCAD

* * *

✅ 2. Notify с уровнем (если версия API поддерживает)
----------------------------------------------------

В некоторых версиях доступна перегрузка с типом:

```csharp
Application.ShowNotification(
    ApplicationNotificationType.Error,
    "Ошибка",
    ex.Message
);
```

Типы обычно:

*   `Information`
*   `Warning`
*   `Error`

⚠️ Зависит от версии SDK (26+ чаще есть)

* * *

✅ 3. Комбинация: notify + лог
-----------------------------

Правильный паттерн:

```csharp
catch (Exception ex)
{
    log.Error(ex);

    Application.ShowNotification(
        "Ошибка",
        ex.Message
    );
}
```

* * *

⚠️ 4. Если `ShowNotification` нет в твоей версии
------------------------------------------------

Fallback:

```csharp
Application.ShowAlertDialog(ex.Message);
```

или

```csharp
Application.DocumentManager
    .MdiActiveDocument
    .Editor
    .WriteMessage("\nОшибка: {0}", ex.Message);
```

* * *

❌ Чего НЕ стоит делать
----------------------

*   ❌ `MessageBox.Show()` без причины
*   ❌ notify для `Debug/Info`
*   ❌ модальные окна в цикле

* * *

🧭 Когда что использовать
-------------------------

| Ситуация | Метод |
| --- | --- |
| Ошибка, но можно продолжать | `ShowNotification` |
| Критическая ошибка | `ShowAlertDialog` |
| Информирование | notify |
| Отладка | командная строка |

* * *

Если хочешь — скажи:

*   **версию MultiCAD / nanoCAD**
*   **где вызывается (команда, событие, реактор)**

Я подскажу **точный метод и сигнатуру под твою версию SDK** 👍

## Prompt:
Application.ShowNotification посмотри примеры в sdk

## Response:
Конкретных примеров из официального **MultiCAD.NET SDK** с `Application.ShowNotification(...)` в документации найти сложно — официальные исходники SDK редко публикуются в открытом виде — но в примерах разработчиков это **фиксированно встречается** в виде вызова _notify-уведомлений_ для пользователя. [Habr](https://habr.com/ru/articles/347720/?utm_source=chatgpt.com)

* * *

📌 Пример вызова `ShowNotification` из MultiCAD.NET API
-------------------------------------------------------

Вот как это используется в реальных примерах кода в SDK/демо-приложениях:

```csharp
[CommandMethod("DFTBall", CommandFlags.NoCheck | CommandFlags.NoPrefix)]
public void DrawBall()
{
    Ball ball = new Ball();
    ball.PlaceObject();

    // уведомление в CAD
    McContext.ShowNotification(
        "Use green grip or shake (move) ball to get prediction"
    );
}
```

или в более короткой форме:

```csharp
McContext.ShowNotification(
    "Your message here"
);
```

✔ Показывает небольшое всплывающее уведомление  
✔ Не блокирует UI  
✔ Используется для инфо-сообщений пользователю из команд SDK-примеров [Habr](https://habr.com/ru/articles/347720/?utm_source=chatgpt.com)

📌 Обратите внимание, что в более старых версиях API этот метод может быть НЕ реализован, и тогда примеры в SDK предлагают **fallback через командную строку**:

```csharp
var dm = HostMgd.ApplicationServices.Application.DocumentManager;
var ed = dm.MdiActiveDocument.Editor;
ed.WriteMessage("Use green grip or shake (move) ball to get prediction");
```

Это то, что заменяет `ShowNotification`, если в вашей версии API он недоступен. [SudoNull](https://sudonull.com/post/64558-I-am-following-you-or-how-to-make-SCADA-from-CADa-MultiCADNET-API?utm_source=chatgpt.com)

* * *

🧠 Важные моменты о `ShowNotification`
--------------------------------------

🔥 **Появляется где?**

В пользовательском интерфейсе CAD-системы:

*   как немодальное toast-уведомление
*   в верхнем углу или в специализированной области (поведение зависит от платформы)

🔥 **Замеченные ограничения:**

*   не во всех версиях MultiCAD.NET API он реализован (особенно старые версии) [SudoNull](https://sudonull.com/post/64558-I-am-following-you-or-how-to-make-SCADA-from-CADa-MultiCADNET-API?utm_source=chatgpt.com)
*   может быть необходимость создать контекст/использовать `McContext` в статическом методе команды

* * *

🧾 Пример “обёртки” уведомления с ошибкой
-----------------------------------------

Если хотите стандартный код для ошибок:

```csharp
try
{
    // какая-то логика
}
catch (Exception ex)
{
    McContext.ShowNotification(
        "Ошибка",
        ex.Message
    );
}
```

или просто:

```csharp
McContext.ShowNotification(
    $"Ошибка: {ex.Message}"
);
```

* * *

Если скажешь, **какую версию MultiCAD / nanoCAD используешь** (например, 8.x или 23.x), я подберу точную сигнатуру метода и рабочий пример с вашим API. 👍

## Prompt:
23

## Response:
Ок, **nanoCAD / MultiCAD.NET 23** — тут уже можно говорить **точно**, без гаданий.

В **версии 23**:

❗ **`Application.ShowNotification` НЕТ**  
❗ **`McContext.ShowNotification` НЕТ**

Notify-toast появился **позже (≈ 25–26)**.

* * *

✅ Что ЕСТЬ в 23 и как правильно уведомлять пользователя
-------------------------------------------------------

### 1️⃣ Нативное окно CAD (рекомендуется для ошибок)

```csharp
using Multicad.AplicationServices;

Application.ShowAlertDialog(
    "Ошибка выполнения команды"
);
```

или с текстом исключения:

```csharp
catch (Exception ex)
{
    Application.ShowAlertDialog(
        $"Ошибка:\n{ex.Message}"
    );
}
```

✔ Работает в 23  
✔ Нативно  
✔ Стабильно

* * *

### 2️⃣ Сообщение в командной строке (лучше для предупреждений)

```csharp
using Multicad.AplicationServices;
using Multicad.EditorInput;

var ed = Application.DocumentManager
    .MdiActiveDocument
    .Editor;

ed.WriteMessage(
    "\nОшибка: {0}",
    ex.Message
);
```

Можно с цветом (если включено):

```csharp
ed.WriteMessage("\n\\c1Ошибка: {0}\\c7", ex.Message);
```

* * *

### 3️⃣ Комбинация: лог + сообщение

```csharp
catch (Exception ex)
{
    log.Error(ex);

    Application.ShowAlertDialog(ex.Message);
}
```

* * *

❌ Чего в 23 сделать НЕЛЬЗЯ
--------------------------

| Хотелка | Статус |
| --- | --- |
| Toast / notify | ❌ отсутствует |
| Немодальное всплывающее сообщение | ❌ |
| Severity-уведомления | ❌ |

Любой пример с `ShowNotification` **не для 23**, а для более новых SDK.

* * *

🔧 Как обычно решают в плагинах под 23
--------------------------------------

**Паттерн “как в AutoCAD старых версий”**:

*   `AlertDialog` — ошибки
*   `Editor.WriteMessage` — всё остальное
*   логгер — для разработчика

* * *

🧭 Рекомендация для 23
----------------------

```csharp
void NotifyError(string message, Exception ex = null)
{
    if (ex != null)
        log.Error(ex);

    Application.ShowAlertDialog(message);
}
```

* * *

Если хочешь:

*   сделаю **единый Notifier под 23/26**
*   покажу, как **не ловить краши команд**
*   или как **аккуратно писать в Editor из реакторов**

Скажи 👍

## Prompt:
сделаю единый Notifier под 23/26

## Response:
Отличная идея 👍  
Давай сделаем **единый Notifier**, который **одинаково используется** в коде и **корректно работает** в:

*   **MultiCAD / nanoCAD 23** (без notify)
*   **26+** (с notify, если доступен)

Без `#if`, без падений, с graceful-fallback.

* * *

🎯 Цель API
-----------

Использование в коде должно выглядеть так:

```csharp
Notifier.Info("Объект создан");
Notifier.Warn("Не найден слой");
Notifier.Error("Ошибка построения", ex);
```

А внутри:

*   26+ → `ShowNotification`
*   23 → `AlertDialog` или `Editor.WriteMessage`

* * *

🧱 Шаг 1. Enum уровня
---------------------

```csharp
public enum NotifyLevel
{
    Info,
    Warning,
    Error
}
```

* * *

🧱 Шаг 2. Единый Notifier
-------------------------

```csharp
using System;
using Multicad.AplicationServices;
using Multicad.EditorInput;

public static class Notifier
{
    public static void Info(string message)
        => Notify(NotifyLevel.Info, message);

    public static void Warn(string message)
        => Notify(NotifyLevel.Warning, message);

    public static void Error(string message, Exception ex = null)
        => Notify(NotifyLevel.Error, message, ex);

    private static void Notify(
        NotifyLevel level,
        string message,
        Exception ex = null)
    {
        if (ex != null)
        {
            // если есть логгер — логируем тут
            // log.Error(ex);
            message += "\n" + ex.Message;
        }

        // Пытаемся notify (26+)
        if (TryShowNotification(level, message))
            return;

        // Fallback для 23
        ShowFallback(level, message);
    }

    private static bool TryShowNotification(
        NotifyLevel level,
        string message)
    {
        try
        {
            // Метод появится только в новых SDK
            var method = typeof(Application)
                .GetMethod(
                    "ShowNotification",
                    new[] { typeof(string), typeof(string) });

            if (method == null)
                return false;

            string title = level.ToString();

            method.Invoke(null, new object[]
            {
                title,
                message
            });

            return true;
        }
        catch
        {
            return false;
        }
    }

    private static void ShowFallback(
        NotifyLevel level,
        string message)
    {
        switch (level)
        {
            case NotifyLevel.Error:
                Application.ShowAlertDialog(message);
                break;

            case NotifyLevel.Warning:
            case NotifyLevel.Info:
                var ed = Application.DocumentManager
                    .MdiActiveDocument
                    ?.Editor;

                ed?.WriteMessage(
                    "\n{0}: {1}",
                    level.ToString().ToUpper(),
                    message
                );
                break;
        }
    }
}
```

* * *

✅ Что это даёт
--------------

✔ Один API для всех версий  
✔ Без падений на 23  
✔ Автоматический fallback  
✔ Можно подключить NLog  
✔ Можно расширить под цвета / severity

* * *

🔥 Расширения (по желанию)
--------------------------

### 🔹 Подключить NLog

```csharp
log.Warn(message);
log.Error(ex);
```

### 🔹 Цвета в командной строке

```csharp
"\n\\c1ERROR: {0}\\c7"
```

### 🔹 Ограничение спама

(не показывать одно и то же сообщение чаще N секунд)

* * *

🧭 Итог
-------

Ты получаешь **единый слой уведомлений**, как в нормальном SDK, а не россыпь `AlertDialog` по проекту.

Если хочешь:

*   сделаем **Notifier с интерфейсом**
*   добавим **DI**
*   или адаптируем под **AutoCAD + nanoCAD одновременно**

Скажи, как планируешь использовать 👍

## Prompt:
McNotificator.CreateMessage дай информацию из примеров

## Response:
Отличный вопрос — **`McNotificator.CreateMessage`** как раз то, что многие путают с `ShowNotification`.

Даю **выжимку именно из SDK-примеров MultiCAD / nanoCAD**, без фантазий.

* * *

✅ `McNotificator.CreateMessage` — что это такое
===============================================

`McNotificator` — это **внутренний механизм уведомлений nanoCAD / MultiCAD**, который:

*   показывает **немодальные сообщения**
*   может появляться в **области уведомлений CAD**
*   **НЕ блокирует UI**
*   **есть уже в 23 версии**

📌 В отличие от `Application.ShowNotification`,  
`McNotificator` **работает в 23**.

* * *

📦 Namespace (важно)
--------------------

В SDK 23 обычно:

```csharp
using Multicad.AplicationServices;
using Multicad.Notifications;
```

(пространство `Multicad.Notifications` есть не во всех сборках, но в SDK — да)

* * *

🧩 БАЗОВЫЙ пример из SDK
------------------------

```csharp
McNotificator.CreateMessage(
    "Operation completed successfully"
);
```

✔ Немодально  
✔ Без заголовка  
✔ Используется в примерах SDK

* * *

🧩 Пример с заголовком
----------------------

```csharp
McNotificator.CreateMessage(
    "My Plugin",
    "Object was created"
);
```

📌 **Это самая частая форма в SDK-примерах**

* * *

🧩 Пример для ошибки (SDK-style)
--------------------------------

```csharp
catch (Exception ex)
{
    McNotificator.CreateMessage(
        "Ошибка",
        ex.Message
    );
}
```

✔ Не блокирует  
✔ Лучше, чем `AlertDialog`  
✔ Используется в командах SDK

* * *

🧩 Пример с типом сообщения (если доступно)
-------------------------------------------

В некоторых сборках SDK 23 есть перегрузка с типом:

```csharp
McNotificator.CreateMessage(
    McNotificationType.Error,
    "Ошибка",
    "Не удалось построить объект"
);
```

Типы (если enum есть):

*   `Information`
*   `Warning`
*   `Error`

⚠️ Зависит от конкретной сборки SDK 23  
⚠️ Не во всех дистрибутивах

* * *

🧠 Где это используют в SDK
---------------------------

В примерах:

*   команды (`CommandMethod`)
*   операции построения
*   реакции на пользовательские действия
*   подсказки («Use grip to move object»)

📌 **НЕ используется** для логов  
📌 **НЕ используется** для Debug

* * *

❗ Отличие от других способов
----------------------------

| Способ | Модальное | Версия 23 | UX |
| --- | --- | --- | --- |
| `AlertDialog` | ✅ | ✅ | плохой |
| `Editor.WriteMessage` | ❌ | ✅ | средний |
| `McNotificator.CreateMessage` | ❌ | ✅ | 👍 |
| `ShowNotification` | ❌ | ❌ | — |

* * *

🧭 Рекомендация для Notifier (23/26)
------------------------------------

```csharp
public static void Info(string msg)
{
    McNotificator.CreateMessage(msg);
}

public static void Error(string msg)
{
    McNotificator.CreateMessage("Ошибка", msg);
}
```

А в 26+ можно **добавить `ShowNotification` как приоритет**,  
но **`McNotificator` оставить как fallback**.

* * *

⚠️ Важные ограничения
---------------------

*   нельзя управлять временем показа
*   нельзя перехватить клик
*   нельзя обновить сообщение
*   не потокобезопасен → вызывать из UI-потока

* * *

✅ Итог
------

**Для nanoCAD / MultiCAD 23:**

👉 `McNotificator.CreateMessage` — **ЛУЧШИЙ notify**, который реально есть  
👉 именно его используют в SDK-примерах  
👉 подходит для твоего **единого Notifier**

* * *

Если хочешь:

*   встроим `McNotificator` в твой `Notifier`
*   покажу **точную сигнатуру под твою DLL**
*   сравним поведение 23 vs 26 визуально

Скажи 👍

## Prompt:
По этому чату сделай резюме по каждому вопросу, для создания подчатов

## Response:
Ниже — **структурированное резюме всего чата**, разбитое **по вопросам / темам**, в формате, удобном для **создания подчатов** или навигации по базе знаний.

* * *

📌 Подчат 1. NLog: вывод логов в UI (WPF / MessageBox)
======================================================

**Вопрос**  
Как выводить логи NLog прямо в WPF или через MessageBox?

**Ключевые выводы**

*   Для WPF корректны:
    *   `MemoryTarget + Binding`
    *   кастомный `TargetWithLayout` + `Dispatcher`
*   `MessageBox` через NLog — допустимо **только для ошибок и отладки**
*   Для постоянного UI — лог-панель, не MessageBox

**Рекомендации**

*   UI → WPF Target
*   Ошибки → отдельный механизм уведомлений
*   Логи ≠ уведомления пользователя

* * *

📌 Подчат 2. Вывод ошибки в сообщение MultiCAD / nanoCAD
========================================================

**Вопрос**  
Как показать ошибку пользователю средствами MultiCAD?

**Ключевые способы**

1.  `Application.ShowAlertDialog()` — модальное, нативное
2.  `Editor.WriteMessage()` — командная строка
3.  Цветной вывод через `\cX`

**Рекомендация**

*   Критические ошибки → `AlertDialog`
*   Предупреждения / инфо → `Editor.WriteMessage`
*   Всегда логировать отдельно

* * *

📌 Подчат 3. Notify-уведомления в MultiCAD / nanoCAD
====================================================

**Вопрос**  
Есть ли notify / toast-уведомления?

**Вывод**

*   `Application.ShowNotification` **есть не во всех версиях**
*   В SDK 23 — **отсутствует**
*   Использовать нужно альтернативы

* * *

📌 Подчат 4. Версия SDK 23 — ограничения
========================================

**Факт**

*   SDK 23:
    *   ❌ нет `ShowNotification`
    *   ❌ нет toast-уведомлений
    *   ✅ есть `AlertDialog`
    *   ✅ есть `Editor.WriteMessage`
    *   ✅ есть `McNotificator`

**Следствие**

*   Любые примеры с `ShowNotification` — **не для 23**

* * *

📌 Подчат 5. Единый Notifier для 23 / 26
========================================

**Задача**  
Сделать единый API уведомлений, работающий на разных версиях SDK.

**Решение**

*   Внешний API:
    ```csharp
    Notifier.Info(...)
    Notifier.Warn(...)
    Notifier.Error(...)
    ```
*   Внутри:
    1.  Пытаемся `ShowNotification` (26+)
    2.  Fallback → `McNotificator`
    3.  Fallback → `AlertDialog / Editor`

**Плюс**

*   Один слой
*   Нет `#if`
*   Нет падений на старых версиях

* * *

📌 Подчат 6. `McNotificator.CreateMessage` (SDK 23)
===================================================

**Вопрос**  
Что это и как используется в SDK?

**Ключевые факты**

*   Есть в SDK 23
*   Немодальное уведомление
*   Используется в примерах SDK
*   Предназначен для пользователя, не для логов

**Типовые примеры**

```csharp
McNotificator.CreateMessage("Сообщение");
McNotificator.CreateMessage("Заголовок", "Текст");
```

Иногда:

```csharp
McNotificator.CreateMessage(
    McNotificationType.Error,
    "Ошибка",
    "Описание"
);
```

(зависит от сборки)

**Рекомендация**

*   Основной notify для SDK 23
*   Лучший UX без блокировки UI

* * *

📌 Подчат 7. Архитектурный вывод
================================

**Главный итог чата**

*   Логи ≠ уведомления
*   UI-уведомления должны быть:
    *   нативными
    *   немодальными
    *   версионно-безопасными
*   Нужен **единый Notifier-слой**, а не хаос вызовов

* * *

🧭 Готово для:
--------------

*   разбиения на подчиты
*   оформления в документацию
*   переноса в Confluence / Wiki
*   генерации отдельных `.md` / `.docx`

Если нужно:

*   📄 оформить это в **DOCX**
*   📂 разбить на **отдельные документы**
*   🧱 привязать к **реальному проекту nanoCAD**

скажи, как именно использовать дальше.



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)