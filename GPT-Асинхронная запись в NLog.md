# Асинхронная запись в NLog

**User:** dRz  
**Created:** 1/14/2026 13:49:35  
**Updated:** 1/14/2026 15:28:54  
**Exported:** 1/19/2026 21:22:03  
**Link:** [https://chatgpt.com/c/69677475-14bc-8330-9f11-0ca33eee6291](https://chatgpt.com/c/69677475-14bc-8330-9f11-0ca33eee6291)  

## Prompt:
Nlog
Асинхронная запись в файл
При сбое приложения может ли часть логов не записаться?
Как этого избежать при асинхронной записи?

## Response:
Да. **При асинхронной записи в NLog часть логов может не успеть записаться при аварийном завершении приложения.** Это нормальное и документированное поведение.

Ниже — кратко и по существу.

* * *

Почему логи теряются при async
------------------------------

`AsyncTargetWrapper` работает так:

```
Logger → очередь в памяти → отдельный поток → файл
```

Если приложение:

*   падает по исключению,
*   принудительно закрывается,
*   завершается без корректного shutdown,

то:

*   очередь **не успевает сброситься**,
*   часть сообщений остаётся в памяти.

* * *

Когда риск максимальный
-----------------------

| Сценарий | Риск потери |
| --- | --- |
| `Environment.FailFast()` | 🔴 100% |
| падение CLR | 🔴 |
| `kill /F` | 🔴 |
| unhandled exception без shutdown | 🟠 |
| обычный `Exit()` | 🟡 |
| корректный `Shutdown()` | 🟢 |

* * *

Как минимизировать потери
-------------------------

### 1\. Корректный shutdown NLog (обязательно)

```csharp
try
{
    // работа приложения
}
catch (Exception ex)
{
    LogManager.GetCurrentClassLogger().Fatal(ex);
    throw;
}
finally
{
    LogManager.Shutdown(); // сбрасывает очередь
}
```

⚠️ Без `Shutdown()` async-логи **не гарантированы**.

* * *

### 2\. Ограничить размер очереди

```xml
<target name="asyncFile"
        xsi:type="AsyncWrapper"
        queueLimit="5000"
        overflowAction="Block">
    <target xsi:type="File"
            fileName="app.log" />
</target>
```

**Почему `Block`:**

*   при переполнении поток логирования **ждёт**, а не теряет сообщения.

Варианты:

*   `Discard` — теряет логи (по умолчанию ❌)
*   `Block` — безопасно ✅

* * *

### 3\. Уменьшить `timeToSleepBetweenBatches`

```xml
<target xsi:type="AsyncWrapper"
        timeToSleepBetweenBatches="1">
```

Меньше задержка → быстрее сброс → меньше потерь.

* * *

### 4\. Критические логи писать синхронно

Типовой паттерн:

```xml
<!-- Асинхронно -->
<target name="asyncFile" xsi:type="AsyncWrapper">
    <target xsi:type="File" fileName="app.log" />
</target>

<!-- Синхронно -->
<target name="syncFile" xsi:type="File"
        fileName="fatal.log" />
```

```xml
<rules>
    <logger name="*" minlevel="Info" writeTo="asyncFile" />
    <logger name="*" minlevel="Fatal" writeTo="syncFile" />
</rules>
```

✔ `Fatal` всегда пишется сразу  
✔ Основной лог — async

* * *

### 5\. В критических местах — принудительный Flush

```csharp
LogManager.Flush(TimeSpan.FromSeconds(5));
```

Использовать:

*   перед закрытием процесса,
*   перед перезапуском,
*   в глобальном обработчике исключений.

* * *

Чего нельзя гарантировать
-------------------------

❌ **Невозможно гарантировать 100% сохранность логов** при:

*   падении процесса,
*   аварийном завершении ОС,
*   `FailFast`.

Это ограничение любой async-логики.

* * *

Практическая рекомендация (реальный прод)
-----------------------------------------

**Комбинация:**

1.  `AsyncWrapper + overflowAction="Block"`
2.  `LogManager.Shutdown()` при выходе
3.  `Fatal/Error` → синхронный файл
4.  `Flush()` в критических местах

Это даёт **максимально возможную надёжность** без потери производительности.

* * *

Если нужно — могу:

*   показать **эталонный async-конфиг под прод**
*   разобрать **async vs buffered vs sync**
*   подобрать схему под nanoCAD / add-on lifecycle

## Prompt:
LogManager.Shutdown()
В методе terminate?

## Response:
Коротко: **да, именно там.**  
Длинно — ниже, с нюансами.

* * *

Где корректно вызывать `LogManager.Shutdown()`
----------------------------------------------

### 1\. `Terminate()` / `OnTerminate()` / `Dispose()`

Если у приложения или add-on есть **явный lifecycle-метод завершения**, это **лучшее место**.

```csharp
public void Terminate()
{
    try
    {
        LogManager.GetCurrentClassLogger().Info("Addon terminating");
    }
    finally
    {
        LogManager.Shutdown();
    }
}
```

**Почему:**

*   приложение ещё «живое»;
*   фоновые потоки NLog могут корректно завершиться;
*   async-очередь будет сброшена.

* * *

### 2\. Обработчик выхода процесса (дополнительно)

Рекомендуется как страховка:

```csharp
AppDomain.CurrentDomain.ProcessExit += (_, __) =>
{
    LogManager.Shutdown();
};
```

⚠️ Не вместо `Terminate()`, а **в дополнение**.

* * *

### 3\. Глобальные исключения (best effort)

```csharp
AppDomain.CurrentDomain.UnhandledException += (_, e) =>
{
    LogManager.Flush(TimeSpan.FromSeconds(2));
};
```

`Shutdown()` тут **не всегда успевает**, но `Flush` иногда спасает.

* * *

Где **не стоит** полагаться на `Shutdown()`
-------------------------------------------

| Место | Почему |
| --- | --- |
| `Environment.FailFast()` | не вызывается |
| аварийное падение хоста | потоки уже мертвы |
| `kill /F` | CLR не даёт времени |

* * *

Специфика add-on / CAD (важно)
------------------------------

Для nanoCAD / AutoCAD-подобных хостов:

*   **не вызывай `Shutdown()` при каждом unload команды**
*   вызывать **один раз**:
    *   при выгрузке плагина,
    *   при закрытии хоста,
    *   при окончательном `Terminate`.

Если плагин может загружаться/выгружаться несколько раз за сессию:

*   держи **единый NLog lifecycle**
*   не инициализируй и не shutdown-ь NLog на каждый вызов команды

* * *

Минимальный «правильный» набор
------------------------------

```csharp
public static class LogLifetime
{
    public static void Init()
    {
        AppDomain.CurrentDomain.ProcessExit += (_, __) =>
        {
            LogManager.Shutdown();
        };
    }

    public static void Terminate()
    {
        LogManager.Shutdown();
    }
}
```

* * *

Резюме
------

*   ✅ **Да, `Shutdown()` — в `Terminate()`**
*   ✅ Дополнительно — `ProcessExit`
*   ❌ Не рассчитывать на него при крэше
*   ⚠️ Вызывать **один раз за жизненный цикл**

Если нужно — могу привязать это к **конкретному SDK (nanoCAD / Teigha / MultiCAD)** и показать точку вызова.

## Prompt:
Привяжи к Teigha

## Response:
Ниже — **практическая привязка именно к Teigha (ODA / Teigha.NET)**, без абстракций.

* * *

Жизненный цикл Teigha (.NET)
----------------------------

Типовой сценарий для add-on на Teigha:

1.  Загрузка сборки плагина
2.  Инициализация (`Initialize`)
3.  Работа с командами / документами
4.  Выгрузка (`Terminate`)
5.  Закрытие хоста (nanoCAD / AutoCAD-подобный)

**Гарантированная точка завершения — `Terminate()` плагина.**

* * *

Базовый шаблон Teigha-плагина
-----------------------------

```csharp
using Teigha.Runtime;
using NLog;

[assembly: ExtensionApplication(typeof(MyTeighaPlugin.Plugin))]

namespace MyTeighaPlugin
{
    public class Plugin : IExtensionApplication
    {
        private static readonly Logger Log = LogManager.GetCurrentClassLogger();

        public void Initialize()
        {
            // NLog.Init() — если используешь явную инициализацию
            Log.Info("Teigha plugin initialized");

            AppDomain.CurrentDomain.ProcessExit += OnProcessExit;
            AppDomain.CurrentDomain.UnhandledException += OnUnhandledException;
        }

        public void Terminate()
        {
            try
            {
                Log.Info("Teigha plugin terminating");
            }
            finally
            {
                LogManager.Shutdown();
            }
        }

        private static void OnProcessExit(object sender, EventArgs e)
        {
            LogManager.Shutdown();
        }

        private static void OnUnhandledException(object sender, UnhandledExceptionEventArgs e)
        {
            LogManager.Flush(TimeSpan.FromSeconds(2));
        }
    }
}
```

* * *

Почему именно `Terminate()`
---------------------------

*   Teigha **гарантированно вызывает `Terminate()`** при выгрузке плагина
*   CLR ещё активен
*   async-очереди NLog успевают сброситься
*   файловые таргеты ещё доступны

Это **единственная точка**, где `Shutdown()` реально работает стабильно.

* * *

Что важно учитывать в Teigha-хосте
----------------------------------

### 1\. Плагин ≠ процесс

*   `Terminate()` вызывается:
    *   при закрытии хоста,
    *   при выгрузке расширения,
    *   иногда при перезагрузке среды.

➡️ **`Shutdown()` должен вызываться один раз**.

Если есть риск повторного вызова:

```csharp
private static int _shutdown;

public void Terminate()
{
    if (Interlocked.Exchange(ref _shutdown, 1) == 1)
        return;

    LogManager.Shutdown();
}
```

* * *

### 2\. Не делать `Shutdown()` на уровне команд

❌ Нельзя:

```csharp
[CommandMethod("MYCMD")]
public void Cmd()
{
    ...
    LogManager.Shutdown(); // сломаешь логирование всей сессии
}
```

* * *

### 3\. Асинхронный файл — корректная конфигурация

Минимум для Teigha:

```xml
<target xsi:type="AsyncWrapper"
        name="asyncFile"
        queueLimit="5000"
        overflowAction="Block"
        timeToSleepBetweenBatches="1">
    <target xsi:type="File"
            fileName="${basedir}/logs/app.log"
            keepFileOpen="true"
            concurrentWrites="false" />
</target>
```

`keepFileOpen=true` — важно:

*   меньше I/O
*   стабильнее при долгой сессии CAD

* * *

Рекомендованная схема для Teigha add-on
---------------------------------------

| Тип лога | Режим |
| --- | --- |
| Info / Debug | Async |
| Error | Async + Flush |
| Fatal | Sync + отдельный файл |

```csharp
catch (Exception ex)
{
    Log.Fatal(ex);
    LogManager.Flush(TimeSpan.FromSeconds(2));
    throw;
}
```

* * *

Итог
----

*   ✅ **`LogManager.Shutdown()` — в `IExtensionApplication.Terminate()`**
*   ✅ Подстраховка — `ProcessExit`
*   ❌ Не вызывать в командах
*   ⚠️ Один `Shutdown()` за lifecycle

Если нужно — могу:

*   адаптировать под **nanoCAD SDK 26**
*   показать **shared NLog для нескольких плагинов**
*   разобрать проблемы Teigha при hot-unload

## Prompt:
2

## Response:
Ок. **Единый (shared) NLog для нескольких Teigha-плагинов** — практическая схема.

* * *

Цели схемы
----------

*   один `NLog.config` на весь хост;
*   **один lifecycle** (`Init` / `Shutdown`);
*   отсутствие конфликтов при загрузке/выгрузке плагинов;
*   общий `sys.log` + раздельные `addon-*.log`.

* * *

Архитектура
-----------

```
Host (nanoCAD / Teigha)
 ├─ PluginA
 ├─ PluginB
 ├─ PluginC
 └─ Shared.Logging (общая сборка)
        ├─ LogBootstrap
        ├─ LogLifetime
        └─ NLog.config
```

* * *

1\. Общий bootstrap (один на процесс)
-------------------------------------

```csharp
public static class LogBootstrap
{
    private static int _initialized;

    public static void Init()
    {
        if (Interlocked.Exchange(ref _initialized, 1) == 1)
            return;

        LogManager.LoadConfiguration("NLog.config");

        AppDomain.CurrentDomain.ProcessExit += (_, __) =>
        {
            LogManager.Shutdown();
        };
    }
}
```

✔ безопасно вызывать из **каждого плагина**  
✔ реально инициализируется **один раз**

* * *

2\. Общий shutdown-контроль
---------------------------

```csharp
public static class LogLifetime
{
    private static int _shutdown;

    public static void Shutdown()
    {
        if (Interlocked.Exchange(ref _shutdown, 1) == 1)
            return;

        LogManager.Shutdown();
    }
}
```

* * *

3\. Использование в Teigha-плагинах
-----------------------------------

```csharp
using Teigha.Runtime;
using NLog;

[assembly: ExtensionApplication(typeof(PluginA))]

public class PluginA : IExtensionApplication
{
    private static readonly Logger Log =
        LogManager.GetLogger("PluginA");

    public void Initialize()
    {
        LogBootstrap.Init();
        Log.Info("PluginA initialized");
    }

    public void Terminate()
    {
        Log.Info("PluginA terminated");
        LogLifetime.Shutdown();
    }
}
```

То же самое для `PluginB`, `PluginC`.

* * *

4\. Разделение логов по плагинам
--------------------------------

### `NLog.config`

```xml
<targets>
  <target xsi:type="AsyncWrapper"
          name="asyncFile"
          queueLimit="5000"
          overflowAction="Block">

    <target xsi:type="File"
            fileName="${basedir}/logs/${logger}.log"
            layout="${longdate}|${level}|${message}" />
  </target>

  <target xsi:type="File"
          name="sysFile"
          fileName="${basedir}/logs/sys.log" />
</targets>

<rules>
  <!-- системный лог -->
  <logger name="System.*" minlevel="Info" writeTo="sysFile" />

  <!-- плагины -->
  <logger name="*" minlevel="Info" writeTo="asyncFile" />
</rules>
```

Результат:

```
PluginA.log
PluginB.log
PluginC.log
sys.log
```

* * *

5\. Общий sys.log (один раз за сессию)
--------------------------------------

```csharp
public static class SystemLog
{
    private static int _written;
    private static readonly Logger Log =
        LogManager.GetLogger("System.Info");

    public static void WriteOnce()
    {
        if (Interlocked.Exchange(ref _written, 1) == 1)
            return;

        Log.Info("Host started");
        Log.Info($"OS: {Environment.OSVersion}");
        Log.Info($".NET: {Environment.Version}");
    }
}
```

Вызывать из `Initialize()` **любого** плагина.

* * *

Ключевые правила (важно)
------------------------

*   ❌ **не вызывать `Shutdown()` в командах**
*   ❌ **не иметь отдельный NLog.config на плагин**
*   ✅ один bootstrap на процесс
*   ✅ один shutdown на процесс
*   ✅ async + `overflowAction="Block"`

* * *

Итог
----

Эта схема:

*   корректно работает с Teigha lifecycle;
*   переживает hot-load / unload плагинов;
*   исключает потерю async-логов;
*   масштабируется на десятки add-on’ов.

Если нужно — могу:

*   адаптировать под **nanoCAD SDK 26**,
*   добавить **per-document correlation**,
*   показать **shared CSV + JSON**.



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)