# Подключение NLog в сборки

**User:** dRz  
**Created:** 1/15/2026 8:40:01  
**Updated:** 1/15/2026 9:34:05  
**Exported:** 1/19/2026 21:22:55  
**Link:** [https://chatgpt.com/c/69687da7-31a4-832e-b81d-4fa9405219ab](https://chatgpt.com/c/69687da7-31a4-832e-b81d-4fa9405219ab)  

## Prompt:
Решение vs
Адаптер nanoCad
Core
Nlog пакет nuget подключать к обеим сборкам?

## Response:
Коротко: **да, подключать в обе сборки**, но с разной ролью.

* * *

Рекомендуемая схема
-------------------

### 1\. **Core (бизнес-логика)**

**Подключать NLog (NuGet)**

Роль:

*   формирование лог-событий;
*   единый API логирования;
*   отсутствие зависимостей от nanoCAD / UI.

Практика:

*   `NLog` (+ при необходимости `NLog.Extensions.Logging`);
*   логирование через `ILogger` или собственный façade.

```csharp
private static readonly Logger Log = LogManager.GetCurrentClassLogger();

Log.Info("Core started");
```

Core **не знает**, куда реально пишется лог.

* * *

### 2\. **Адаптер nanoCAD**

**Подключать NLog (NuGet) обязательно**

Роль:

*   конфигурация `NLog.config`;
*   регистрация `Targets`:
    *   файл
    *   nanoCAD UI
    *   `Editor.WriteMessage`
    *   `Application.ShowNotification`
*   управление жизненным циклом логгера.

```csharp
LogManager.Setup().LoadConfigurationFromFile("NLog.config");
```

Именно здесь:

*   кастомные `Target`;
*   async / buffering;
*   цвет, формат, среда (dev/prod).

* * *

Почему нельзя только в одной сборке
-----------------------------------

### ❌ Только Core

*   нет nanoCAD-специфичных target’ов;
*   нельзя управлять UI-уведомлениями;
*   плохая интеграция с хостом.

### ❌ Только адаптер

*   Core теряет логирование при тестах;
*   ломается переиспользуемость;
*   Core становится зависим от среды.

* * *

Архитектурно правильно
----------------------

```text
[ Core ]
  └─ NLog (API, Logger)

[ nanoCAD Adapter ]
  ├─ NLog
  ├─ NLog.config
  ├─ Custom Targets (nanoCAD)
  └─ LogManager lifecycle
```

* * *

Усиленный вариант (рекомендую)
------------------------------

### Core

*   своя абстракция:

```csharp
public interface IAppLogger
{
    void Info(string message);
    void Error(Exception ex, string message);
}
```

### Adapter

*   реализация на NLog:

```csharp
public sealed class NLogAdapter : IAppLogger
{
    private readonly Logger _log = LogManager.GetCurrentClassLogger();
}
```

Это:

*   убирает прямую зависимость Core от NLog;
*   упрощает тестирование;
*   позволяет сменить backend.

* * *

Краткий вывод
-------------

| Сборка | Подключать NLog | Назначение |
| --- | --- | --- |
| Core | ✅ да | Формирование логов |
| nanoCAD адаптер | ✅ да | Конфигурация + targets |

Если нужно — покажу **реальный VS-solution layout** или **пример для nanoCAD 23/26 с shared Core**.

## Prompt:
Vs 
Directory.build.targets
Trademark
 Автоматически присборке подставлять текущий год

## Response:
Задача решается **на уровне MSBuild**, без кода и без правок `.csproj`.

* * *

Базовый принцип
---------------

*   `Directory.Build.targets` выполняется **после** загрузки `.csproj`
*   Можно вычислить текущий год
*   И подставить его в `AssemblyTrademark` (и любые другие атрибуты)

* * *

Пример: `Directory.Build.targets`
---------------------------------

```xml
<Project>

  <PropertyGroup>
    <!-- Текущий год -->
    <CurrentYear>$([System.DateTime]::Now.Year)</CurrentYear>

    <!-- Trademark с годом -->
    <AssemblyTrademark>
      © $(CurrentYear) MyCompany
    </AssemblyTrademark>
  </PropertyGroup>

</Project>
```

Эффект:

*   при каждой сборке год берётся автоматически;
*   работает для **всех проектов** в каталоге и подкаталогах.

* * *

Если нужен диапазон лет (например, 2022–2026)
---------------------------------------------

```xml
<PropertyGroup>
  <StartYear>2022</StartYear>
  <CurrentYear>$([System.DateTime]::Now.Year)</CurrentYear>

  <AssemblyTrademark>
    © $(StartYear)-$(CurrentYear) MyCompany
  </AssemblyTrademark>
</PropertyGroup>
```

* * *

Где это реально используется
----------------------------

Атрибут попадает в:

*   `AssemblyInfo`
*   свойства EXE/DLL
*   «Сведения о файле» в Windows
*   nanoCAD / AutoCAD плагины — корректно отображается

* * *

Важный момент (.NET SDK)
------------------------

Если проект **SDK-style**, убедись что:

```xml
<PropertyGroup>
  <GenerateAssemblyInfo>true</GenerateAssemblyInfo>
</PropertyGroup>
```

(по умолчанию `true`, но иногда отключают)

Если `false` — атрибут не сгенерируется.

* * *

Проверка результата
-------------------

```powershell
dotnet build /v:minimal
```

Или в EXE/DLL:

*   Свойства файла → **Подробно** → Trademark

* * *

Расширение (часто делают вместе)
--------------------------------

```xml
<PropertyGroup>
  <Company>MyCompany</Company>
  <Authors>MyTeam</Authors>
  <Copyright>
    © $(CurrentYear) MyCompany
  </Copyright>
</PropertyGroup>
```

* * *

Итог
----

*   ✅ `Directory.Build.targets` — правильное место
*   ✅ Год подставляется автоматически
*   ✅ Работает для всего solution
*   ❌ Не требует правок кода

Если нужно:

*   привязать к **Configuration / Platform**,
*   или делать **dev/prod trademark**,
*   или синхронизировать с `Version / FileVersion` — скажи, покажу шаблон.

## Prompt:
<RootUser>drz</RootUser>
                               <RootNamespace>$(RootUser).$(MSBuildProjectName.Replace(" ", "_"))</RootNamespace>

ProjectName - SpecSPDS.NCAD.23.0
 Как убрать цифры из пространства имен?

## Response:
Используй **Regex.Replace** в MSBuild. Обычный `Replace()` недостаточен — нужны цифры и точки.

* * *

Решение через `System.Text.RegularExpressions.Regex`
----------------------------------------------------

```xml
<PropertyGroup>
  <RootUser>drz</RootUser>

  <!-- ProjectName без цифр -->
  <ProjectNameNoDigits>
    $([System.Text.RegularExpressions.Regex]::Replace(
        '$(MSBuildProjectName)',
        '[0-9]+',
        ''))
  </ProjectNameNoDigits>

  <!-- Убираем лишние точки -->
  <ProjectNameClean>
    $([System.Text.RegularExpressions.Regex]::Replace(
        '$(ProjectNameNoDigits)',
        '\.+$',
        ''))
  </ProjectNameClean>

  <RootNamespace>
    $(RootUser).$(ProjectNameClean.Replace(" ", "_"))
  </RootNamespace>
</PropertyGroup>
```

* * *

Что получится
-------------

| Исходное имя проекта | RootNamespace |
| --- | --- |
| `SpecSPDS.NCAD.23.0` | `drz.SpecSPDS.NCAD` |

* * *

Более компактный вариант (одной строкой)
----------------------------------------

```xml
<RootNamespace>
  $(RootUser).
  $([System.Text.RegularExpressions.Regex]::Replace(
      '$(MSBuildProjectName)',
      '[0-9\.]+$',
      ''))
</RootNamespace>
```

Удаляет:

*   все цифры;
*   завершающие точки.

* * *

Если нужно оставить `NCAD`, но убрать только версию
---------------------------------------------------

(строже, безопаснее для имён с цифрами в середине)

```xml
<RootNamespace>
  $(RootUser).
  $([System.Text.RegularExpressions.Regex]::Replace(
      '$(MSBuildProjectName)',
      '\.\d+(\.\d+)*$',
      ''))
</RootNamespace>
```

* * *

Рекомендация
------------

Для корпоративных решений лучше **убирать только версию в конце**, а не все цифры:

*   `SDK2`, `API3` и т.п. часто легальны;
*   regex с `\.\d+(\.\d+)*$` ведёт себя предсказуемо.

Если нужно:

*   одинаково для `AssemblyName`, `RootNamespace`, `PackageId`;
*   или разные правила для `Debug / Release`;
*   или вынести в `Directory.Build.props` — скажи, покажу правильный layout.

## Prompt:
Убрать все после первой точки?

## Response:
Да. Это делается простым regex — **оставить всё до первой точки**.

* * *

Вариант 1. Рекомендуемый (Regex)
--------------------------------

```xml
<PropertyGroup>
  <RootUser>drz</RootUser>

  <ProjectNameBeforeDot>
    $([System.Text.RegularExpressions.Regex]::Replace(
        '$(MSBuildProjectName)',
        '\..*',
        ''))
  </ProjectNameBeforeDot>

  <RootNamespace>
    $(RootUser).$(ProjectNameBeforeDot)
  </RootNamespace>
</PropertyGroup>
```

**Результат:**

```
SpecSPDS.NCAD.23.0 → drz.SpecSPDS
```

* * *

Вариант 2. Через `Split` (без regex)
------------------------------------

```xml
<PropertyGroup>
  <RootNamespace>
    $(RootUser).
    $([System.String]::Copy('$(MSBuildProjectName)').Split('.')[0])
  </RootNamespace>
</PropertyGroup>
```

* * *

Когда что использовать
----------------------

| Способ | Комментарий |
| --- | --- |
| Regex `\..*` | Универсально, читаемо |
| `Split('.')[0]` | Быстрее, без regex |

* * *

Практическая рекомендация
-------------------------

Для `RootNamespace` чаще всего достаточно **первого сегмента**.  
Для `AssemblyName` и `PackageId` обычно оставляют больше частей — не смешивай правила.

Если нужно:

*   разное поведение для разных свойств;
*   вынести в `Directory.Build.props`;
*   обработать пробелы / дефисы — скажи, покажу аккуратный шаблон.



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)