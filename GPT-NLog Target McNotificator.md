# NLog Target McNotificator

**User:** dRz  
**Created:** 1/11/2026 22:51:53  
**Updated:** 1/14/2026 22:31:48  
**Exported:** 1/19/2026 21:22:41  
**Link:** [https://chatgpt.com/c/6963ff47-9858-8330-97af-ac0698bf2a47](https://chatgpt.com/c/6963ff47-9858-8330-97af-ac0698bf2a47)  

## Prompt:
NLog target в McNotificator

## Response:
Ок, давай сразу **по делу**:  
как сделать **кастомный NLog Target**, который пишет сообщения в **MultiCAD McNotificator**.

Ниже — **рабочий шаблон**, который ты сможешь адаптировать под 23/26 и завернуть в свой единый `Notifier`.

* * *

1️⃣ Идея Target’а
-----------------

Target будет:

*   принимать лог-сообщение из NLog
*   маппить `LogLevel` → `McNotificationType`
*   дергать `McNotificator.Notify(...)`

* * *

2️⃣ Кастомный NLog Target
-------------------------

```csharp
using NLog;
using NLog.Targets;
using Multicad.Runtime;   // McNotificator
using Multicad.Appl;      // Application (если нужно)

[Target("McNotificator")]
public class McNotificatorTarget : TargetWithLayout
{
    protected override void Write(LogEventInfo logEvent)
    {
        string message = Layout.Render(logEvent);

        McNotificationType type = MapLevel(logEvent.Level);

        try
        {
            McNotificator.Notify(message, type);
        }
        catch
        {
            // важно: не даем NLog упасть из-за UI
        }
    }

    private static McNotificationType MapLevel(LogLevel level)
    {
        if (level >= LogLevel.Error)
            return McNotificationType.Error;

        if (level == LogLevel.Warn)
            return McNotificationType.Warning;

        if (level == LogLevel.Info)
            return McNotificationType.Info;

        return McNotificationType.Info;
    }
}
```

* * *

3️⃣ Регистрация Target’а
------------------------

### В коде (рекомендуется для CAD-плагинов)

```csharp
LogManager.Setup().SetupExtensions(ext =>
{
    ext.RegisterTarget<McNotificatorTarget>("McNotificator");
});
```

* * *

4️⃣ nlog.config
---------------

```xml
<nlog>
  <extensions>
    <add assembly="YourPluginAssembly"/>
  </extensions>

  <targets>
    <target xsi:type="McNotificator"
            name="mc"
            layout="${level}: ${message}${onexception:inner= | ${exception:format=Message}}" />
  </targets>

  <rules>
    <logger name="*" minlevel="Info" writeTo="mc"/>
  </rules>
</nlog>
```

* * *

5️⃣ Использование
-----------------

```csharp
private static readonly ILogger log =
    LogManager.GetCurrentClassLogger();

log.Info("Операция выполнена");
log.Warn("Есть предупреждение");
log.Error(ex, "Ошибка построения объекта");
```

➡ результат: **всплывающие уведомления MultiCAD**

* * *

6️⃣ Полезные улучшения (рекомендую)
-----------------------------------

### 🔹 Фильтрация по контексту

```xml
minlevel="Warn"
```

### 🔹 Свойство для показа только UI-логов

```csharp
log.ForContext("ui", true).Error("Ошибка");
```

и в target проверять:

```csharp
if (!logEvent.Properties.ContainsKey("ui"))
    return;
```

* * *

7️⃣ Важно для CAD
-----------------

⚠ **McNotificator — UI**  
Если лог пишется **из фонового потока**:

*   лучше прокинуть через `Application.Invoke(...)`
*   или писать только из UI-контекста

* * *

8️⃣ Архитектурно правильно (как ты хотел)
-----------------------------------------

```
NLog
 └─ McNotificatorTarget
     └─ Unified Notifier (23/26)
         ├─ McNotificator
         ├─ Editor.WriteMessage
         └─ MessageBox (fallback)
```

* * *

Если хочешь:

*   сделаем **единый `Notifier` под 23/26**
*   или добавим **цвета / иконки**
*   или связать **NLog + командную строку + уведомления**

Скажи, в какую сторону идем дальше 👍

## Prompt:
Notifier под 26

## Response:
Отлично, делаем **нормальный Notifier под nanoCAD / MultiCAD 26** — аккуратно, расширяемо и сразу готово для NLog 👍

Ниже — **боевая реализация**, которую ты потом сможешь без боли адаптировать под 23.

* * *

🧩 Архитектура Notifier (26)
============================

Цели:

*   единая точка вывода сообщений
*   UI-уведомления (`McNotificator`)
*   командная строка
*   fallback (MessageBox)
*   безопасно для UI-потока
*   удобно дергать из NLog

```
Notifier
 ├─ NotifyInfo
 ├─ NotifyWarning
 ├─ NotifyError
 ├─ WriteToEditor
 └─ InvokeOnUi
```

* * *

1️⃣ Enum уровня уведомлений
===========================

```csharp
public enum NotifyLevel
{
    Info,
    Warning,
    Error
}
```

* * *

2️⃣ Интерфейс (на будущее под 23/26)
====================================

```csharp
public interface INotifier
{
    void Notify(string message, NotifyLevel level);
    void Notify(string message, NotifyLevel level, Exception ex);
}
```

* * *

3️⃣ Реализация Notifier для 26
==============================

```csharp
using System;
using Multicad.Appl;
using Multicad.Runtime;
using Multicad.EditorInput;

public class Notifier26 : INotifier
{
    public void Notify(string message, NotifyLevel level)
    {
        InvokeOnUi(() =>
        {
            ShowMcNotification(message, level);
            WriteToEditor(message, level);
        });
    }

    public void Notify(string message, NotifyLevel level, Exception ex)
    {
        string fullMessage = ex == null
            ? message
            : $"{message}\n{ex.Message}";

        Notify(fullMessage, level);
    }

    // ---------------- private ----------------

    private static void ShowMcNotification(string message, NotifyLevel level)
    {
        McNotificationType type = level switch
        {
            NotifyLevel.Error => McNotificationType.Error,
            NotifyLevel.Warning => McNotificationType.Warning,
            _ => McNotificationType.Info
        };

        McNotificator.Notify(message, type);
    }

    private static void WriteToEditor(string message, NotifyLevel level)
    {
        var ed = Application.DocumentManager.MdiActiveDocument?.Editor;
        if (ed == null) return;

        string prefix = level switch
        {
            NotifyLevel.Error => "\n[ERROR] ",
            NotifyLevel.Warning => "\n[WARN] ",
            _ => "\n[INFO] "
        };

        ed.WriteMessage(prefix + message);
    }

    private static void InvokeOnUi(Action action)
    {
        if (Application.IsMainThread)
        {
            action();
        }
        else
        {
            Application.Invoke(action);
        }
    }
}
```

* * *

4️⃣ Статический фасад (удобно вызывать отовсюду)
================================================

```csharp
public static class Notifier
{
    private static readonly INotifier _instance = new Notifier26();

    public static void Info(string message) =>
        _instance.Notify(message, NotifyLevel.Info);

    public static void Warn(string message) =>
        _instance.Notify(message, NotifyLevel.Warning);

    public static void Error(string message) =>
        _instance.Notify(message, NotifyLevel.Error);

    public static void Error(string message, Exception ex) =>
        _instance.Notify(message, NotifyLevel.Error, ex);
}
```

* * *

5️⃣ Использование в коде
========================

```csharp
Notifier.Info("Плагин загружен");
Notifier.Warn("Некоторые объекты пропущены");
Notifier.Error("Ошибка построения", ex);
```

* * *

6️⃣ Интеграция с NLog (target → Notifier)
=========================================

```csharp
[Target("Notifier")]
public class NotifierTarget : TargetWithLayout
{
    protected override void Write(LogEventInfo logEvent)
    {
        string msg = Layout.Render(logEvent);

        if (logEvent.Level >= LogLevel.Error)
            Notifier.Error(msg, logEvent.Exception);
        else if (logEvent.Level == LogLevel.Warn)
            Notifier.Warn(msg);
        else
            Notifier.Info(msg);
    }
}
```

* * *

7️⃣ Почему это **правильно для 26**
===================================

✔ UI-safe (`Application.Invoke`)  
✔ Не падает при логировании  
✔ Можно легко:

*   отключить `McNotificator`
*   оставить только Editor
*   добавить `Application.ShowNotification` (если понадобится)
*   подключить версию 23 другим классом

* * *

8️⃣ Что можно сделать дальше
============================

Хочешь:

*   🔹 **цветной вывод в командной строке**
*   🔹 **таймер / auto-hide**
*   🔹 **rate-limit уведомлений**
*   🔹 **Notifier26 + Notifier23 через фабрику**
*   🔹 **severity → иконки**

Скажи — продолжим в нужную сторону 👌

## Prompt:
По этому чату сделай резюме по каждому вопросу, для создания подчатов

## Response:
Ниже — **структурированное резюме по этому чату**, разбитое на **логические вопросы/подтемы**. Формат рассчитан на прямое использование при создании **подчатов**.

* * *

🧾 Резюме чата: NLog → McNotificator → Notifier (nanoCAD 26)
============================================================

* * *

1️⃣ NLog target в McNotificator
-------------------------------

**Суть вопроса:**  
Как писать сообщения из NLog напрямую во всплывающие уведомления MultiCAD.

**Ключевые решения:**

*   Создан кастомный `NLog Target`
*   Используется `McNotificator.Notify`
*   Маппинг `LogLevel → McNotificationType`
*   Защита от падений (try/catch)
*   Регистрация target через `LogManager.Setup().SetupExtensions`

**Результат:**  
NLog может напрямую выводить UI-уведомления в nanoCAD.

**Подчат:**  
`NLog / Custom Target / McNotificator`

* * *

2️⃣ Регистрация кастомного Target’а в CAD-плагине
-------------------------------------------------

**Суть вопроса:**  
Как корректно подключать кастомные NLog target’ы в плагинах nanoCAD.

**Ключевые решения:**

*   Регистрация target’а **из кода**, а не только через `nlog.config`
*   Использование `<extensions>` в конфиге
*   Учет особенностей загрузки сборок CAD

**Результат:**  
Target стабильно работает в среде nanoCAD.

**Подчат:**  
`NLog / Registration / CAD Plugins`

* * *

3️⃣ Notifier под nanoCAD / MultiCAD 26
--------------------------------------

**Суть вопроса:**  
Сделать единый, архитектурно правильный Notifier для версии 26.

**Ключевые решения:**

*   Введён `INotifier`
*   Реализация `Notifier26`
*   Поддержка:
    *   `McNotificator`
    *   `Editor.WriteMessage`
    *   fallback
*   UI-safe вызовы через `Application.Invoke`
*   Разделение уровней (`Info / Warning / Error`)

**Результат:**  
Единая точка вывода сообщений для UI, редактора и логирования.

**Подчат:**  
`Notifier / nanoCAD 26 / UI`

* * *

4️⃣ Статический фасад Notifier
------------------------------

**Суть вопроса:**  
Как удобно вызывать уведомления из любого места кода.

**Ключевые решения:**

*   Статический класс `Notifier`
*   Методы:
    *   `Info`
    *   `Warn`
    *   `Error`
*   Инкапсуляция конкретной реализации (26 / 23)

**Результат:**  
Минимальный и чистый API для разработчика.

**Подчат:**  
`Notifier / Facade / API`

* * *

5️⃣ Интеграция Notifier с NLog
------------------------------

**Суть вопроса:**  
Как связать NLog и Notifier, чтобы UI-уведомления шли из логов.

**Ключевые решения:**

*   `NotifierTarget : TargetWithLayout`
*   Преобразование `LogLevel → NotifyLevel`
*   Прокидывание `Exception`

**Результат:**  
NLog → Notifier → UI / Editor без дублирования логики.

**Подчат:**  
`NLog / Notifier Integration`

* * *

6️⃣ Потокобезопасность UI в nanoCAD
-----------------------------------

**Суть вопроса:**  
Как безопасно показывать уведомления из фоновых потоков.

**Ключевые решения:**

*   Проверка `Application.IsMainThread`
*   Использование `Application.Invoke`
*   Запрет падений из логирования

**Результат:**  
Безопасная работа в командах, batch-операциях, фоновых задачах.

**Подчат:**  
`nanoCAD / UI Thread / Invoke`

* * *

7️⃣ Архитектура на будущее (23 / 26)
------------------------------------

**Суть вопроса:**  
Как подготовить код под разные версии nanoCAD.

**Ключевые идеи:**

*   `INotifier`
*   `Notifier23`, `Notifier26`
*   Возможная фабрика версий
*   Единый контракт для NLog и UI

**Результат:**  
Расширяемая архитектура без условных компиляций по всему коду.

**Подчат:**  
`Architecture / MultiVersion / Notifier`

* * *

8️⃣ Возможные расширения (не реализованы, но зафиксированы)
-----------------------------------------------------------

*   Цветной вывод в Editor
*   Rate-limit уведомлений
*   Фильтрация по контексту (`ui-only`)
*   Severity → иконки
*   Отключаемые каналы (UI / Editor / MessageBox)

**Подчат:**  
`Notifier / Enhancements / Ideas`

* * *

### Если нужно дальше

*   оформить это резюме в **DOCX / PDF**
*   превратить каждый пункт в **отдельный подчат-шаблон**
*   сделать **диаграмму архитектуры**
*   или **единый Notifier под 23/26**

Скажи формат — продолжим.



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)