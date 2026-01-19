# Post-build event проблемы

**User:** dRz  
**Created:** 1/12/2026 7:55:08  
**Updated:** 1/18/2026 13:24:15  
**Exported:** 1/19/2026 21:23:57  
**Link:** [https://chatgpt.com/c/69647e39-3720-832b-93fd-3d3f29da5518](https://chatgpt.com/c/69647e39-3720-832b-93fd-3d3f29da5518)  

## Prompt:
visual studio
Сборка, выходные данные
@echo off
IF $(ConfigurationName)==Debug (
    copy "$(ProjectDir)\Config\NLog.debug.config" "$(OutDir)\NLog.config"
)
IF $(ConfigurationName)==Release (
    copy "$(ProjectDir)\Config\NLog.release.config" "$(OutDir)\NLog.config"
)
но NLog.debug.config и NLog.release.config к этому проекту подключены как ссылки из другого проекта
	  <None Include="..\Test.OpenDwg.NC.23.1\Config\NLog.debug.config" Link="Config\NLog.debug.config" />
	  <None Include="..\Test.OpenDwg.NC.23.1\Config\NLog.release.config" Link="Config\NLog.release.config" />

## Response:
Проблема здесь не в `copy` как таковом, а в том, **как Visual Studio разворачивает пути для файлов-ссылок** (`Link="..."`) и **когда выполняется Post-build**.

Разберём по шагам и дам **рабочие варианты**, от «быстро» к «правильно по-MSBuild».

* * *

Что происходит сейчас
---------------------

Ты пишешь в **Post-build event**:

```bat
copy "$(ProjectDir)\Config\NLog.debug.config" "$(OutDir)\NLog.config"
```

Но фактически:

```xml
<None Include="..\Test.OpenDwg.NC.23.1\Config\NLog.debug.config"
      Link="Config\NLog.debug.config" />
```

👉 `Link` — **это виртуальный путь только для Solution Explorer**  
👉 **на диске файла по адресу**  
`$(ProjectDir)\Config\NLog.debug.config` **НЕ СУЩЕСТВУЕТ**

Физически файл лежит тут:

```
..\Test.OpenDwg.NC.23.1\Config\NLog.debug.config
```

Поэтому `copy` молча не срабатывает или падает.

* * *

Вариант 1 (быстрый и рабочий) — копировать по реальному пути
------------------------------------------------------------

```bat
@echo off

IF "$(ConfigurationName)"=="Debug" (
    copy "$(ProjectDir)..\Test.OpenDwg.NC.23.1\Config\NLog.debug.config" "$(OutDir)NLog.config"
)

IF "$(ConfigurationName)"=="Release" (
    copy "$(ProjectDir)..\Test.OpenDwg.NC.23.1\Config\NLog.release.config" "$(OutDir)NLog.config"
)
```

⚠ Обрати внимание:

*   кавычки **обязательны**
*   `$(OutDir)` уже содержит `\` в конце → `$(OutDir)NLog.config`

* * *

Вариант 2 (чуть аккуратнее) — через переменную
----------------------------------------------

```bat
@echo off

set SRC=..\Test.OpenDwg.NC.23.1\Config

IF "$(ConfigurationName)"=="Debug" (
    copy "$(ProjectDir)%SRC%\NLog.debug.config" "$(OutDir)NLog.config"
)

IF "$(ConfigurationName)"=="Release" (
    copy "$(ProjectDir)%SRC%\NLog.release.config" "$(OutDir)NLog.config"
)
```

* * *

Вариант 3 ⭐ ПРАВИЛЬНЫЙ (MSBuild, без bat, без copy)
---------------------------------------------------

Если хочешь **нормально по-Visual Studio**, забудь Post-build event и сделай **Target в csproj**.

### 1️⃣ В `.csproj` добавь:

```xml
<Target Name="CopyNLogConfig" AfterTargets="Build">
  <Copy
    SourceFiles="..\Test.OpenDwg.NC.23.1\Config\NLog.$(Configuration).config"
    DestinationFiles="$(OutDir)NLog.config"
    SkipUnchangedFiles="true" />
</Target>
```

### Что это даёт

✔ работает с файлами-ссылками  
✔ не зависит от cmd  
✔ понимает `Debug / Release`  
✔ корректно логируется в Output  
✔ кросс-платформенно (если надо)

* * *

Вариант 4 (ещё чище) — вообще без копирования
---------------------------------------------

Если NLog умеет выбирать конфиг сам:

```csharp
LogManager.Setup()
    .LoadConfigurationFromFile($"NLog.{buildConfig}.config");
```

или через `NLog.config` → `include`

```xml
<include file="NLog.${environment:ASPNETCORE_ENVIRONMENT}.config" />
```

* * *

Почему **НЕ** стоит надеяться на `Copy to Output Directory`
-----------------------------------------------------------

Для linked-файлов:

*   Visual Studio **не гарантирует** порядок
*   нельзя выбрать «один из двух»
*   получишь **оба файла** в `bin`

* * *

Краткий итог
------------

| Способ | Рекомендация |
| --- | --- |
| Post-build + copy | ❌ грязно |
| Реальный путь | ✅ можно |
| MSBuild Target | ⭐ **лучше всего** |
| NLog include | ⭐ если можно |

Если хочешь — покажи свой `.csproj`, я подстрою Target **под nanoCAD / MultiCAD / NC 23/26** и сделаем это «как в SDK-шаблонах».

## Prompt:
для nanocad 26
<Project Sdk="Microsoft.NET.Sdk">
	<PropertyGroup>
		<TargetFramework>net6.0-windows7.0</TargetFramework>
		<ImplicitUsings>disable</ImplicitUsings>
		<Nullable>enable</Nullable>
		<RootNamespace>dRz.Test.OpenDwg</RootNamespace>
		<PlatformTarget>x64</PlatformTarget>
		<UseWindowsForms>true</UseWindowsForms>
		<AppendTargetFrameworkToOutputPath>false</AppendTargetFrameworkToOutputPath>
		<BaseOutputPath>..\..\bin</BaseOutputPath>

		<!--<GenerateAssemblyInfo>False</GenerateAssemblyInfo>
		<OutputType>Library</OutputType>-->
		<!--<AssemblySearchPaths>..\..\..\inc\;$(AssemblySearchPaths)</AssemblySearchPaths>-->
	</PropertyGroup>
	<PropertyGroup Condition="'$(Configuration)|$(Platform)'=='Debug|AnyCPU'">
		<DefineConstants>$(DefineConstants);NC26</DefineConstants>
	</PropertyGroup>
	<PropertyGroup Condition="'$(Configuration)|$(Platform)'=='Release|AnyCPU'">
		<DefineConstants>$(DefineConstants);NC26</DefineConstants>
	</PropertyGroup>
	<ItemGroup>
		<Compile Include="..\Test.OpenDwg.NC.23.1\CommandMC.cs" Link="CommandMC.cs" />
		<Compile Include="..\Test.OpenDwg.NC.23.1\CommandMCD.cs" Link="CommandMCD.cs" />
		<Compile Include="..\Test.OpenDwg.NC.23.1\CommandMC_for.cs" Link="CommandMC_for.cs" />
		<Compile Include="..\Test.OpenDwg.NC.23.1\CommandTG.cs" Link="CommandTG.cs" />
		<Compile Include="..\Test.OpenDwg.NC.23.1\CommandTGMC.cs" Link="CommandTGMC.cs" />
		<Compile Include="..\Test.OpenDwg.NC.23.1\ConfigNLog.cs" Link="ConfigNLog.cs" />
		<Compile Include="..\Test.OpenDwg.NC.23.1\InitCmd.cs" Link="InitCmd.cs" />
		<Compile Include="..\Test.OpenDwg.NC.23.1\Logger.cs" Link="Logger.cs" />
		<Compile Include="..\Test.OpenDwg.NC.23.1\Logging.cs" Link="Logging.cs" />
		<Compile Include="..\Test.OpenDwg.NC.23.1\Services.cs" Link="Services.cs" />
		<Compile Include="..\Test.OpenDwg.NC.23.1\ServicesCAD.cs" Link="ServicesCAD.cs" />
		<Compile Include="..\Test.OpenDwg.NC.23.1\McNotificationServise.cs" Link="McNotificationServise.cs" />
	</ItemGroup>
	<ItemGroup>
		<PackageReference Include="MultiCAD.NET" Version="25.0.6785.4733" />
		<PackageReference Include="nanoCAD.Platform.NET" Version="25.0.6785.4733" />
		<PackageReference Include="NLog" Version="6.0.7" />
	</ItemGroup>
	<!--<ItemGroup>
		<Folder Include="Config\" />
	</ItemGroup>-->
	<ItemGroup>
		<None Include="..\Test.OpenDwg.NC.23.1\Config\NLog - Копировать.config" Link="Config\NLog - Копировать.config" />
		<None Include="..\Test.OpenDwg.NC.23.1\Config\NLog.debug.config" Link="Config\NLog.debug.config" />
		<None Include="..\Test.OpenDwg.NC.23.1\Config\NLog.release.config" Link="Config\NLog.release.config" />
		<None Include="..\Test.OpenDwg.NC.23.1\Config\Target_AutoCadCommandLine.config" Link="Config\Target_AutoCadCommandLine.config" />
	</ItemGroup>
	<Target Name="CopyNLogConfig" AfterTargets="Build">
		<Copy
		  SourceFiles="..\Test.OpenDwg.NC.23.1\Config\NLog.$(Configuration).config"
		  DestinationFiles="$(OutDir)NLog.config"
		  SkipUnchangedFiles="true" />
	</Target>
</Project>
для nanocad 23 
<Project Sdk="Microsoft.NET.Sdk">

	<PropertyGroup>
		<TargetFramework>net6.0-windows</TargetFramework>
		<ImplicitUsings>disable</ImplicitUsings>
		<Nullable>enable</Nullable>
		<RootNamespace>dRz.Test.OpenDwg</RootNamespace>
		<PlatformTarget>x64</PlatformTarget>
		<UseWindowsForms>true</UseWindowsForms>
		<AppendTargetFrameworkToOutputPath>false</AppendTargetFrameworkToOutputPath>
		<BaseOutputPath>..\..\bin</BaseOutputPath>
	</PropertyGroup>

	<PropertyGroup Condition="'$(Configuration)|$(Platform)'=='Debug|AnyCPU'">
		<DefineConstants>$(DefineConstants);NC</DefineConstants>
	</PropertyGroup>

	<PropertyGroup Condition="'$(Configuration)|$(Platform)'=='Release|AnyCPU'">
		<DefineConstants>$(DefineConstants);NC</DefineConstants>
	</PropertyGroup>

	<ItemGroup>
		<PackageReference Include="MultiCAD.NET" Version="23.1.6324.4405" />
		<PackageReference Include="nanoCAD.Platform.NET" Version="23.1.6324.4405" />
		<PackageReference Include="NLog" Version="6.0.7" />
	</ItemGroup>

	<Target Name="CopyNLogConfig" AfterTargets="Build">
		<Copy
		  SourceFiles="..\Test.OpenDwg.NC.23.1\Config\NLog.$(Configuration).config"
		  DestinationFiles="$(OutDir)NLog.config"
		  SkipUnchangedFiles="true" />
	</Target>

</Project>
для Autocad
<Project Sdk="Microsoft.NET.Sdk">
	<PropertyGroup>
		<TargetFramework>net8.0-windows</TargetFramework>
		<ImplicitUsings>disable</ImplicitUsings>
		<Nullable>enable</Nullable>
		<RootNamespace>dRz.Test.OpenDwg</RootNamespace>
		<PlatformTarget>x64</PlatformTarget>
		<UseWindowsForms>true</UseWindowsForms>
		<AppendTargetFrameworkToOutputPath>false</AppendTargetFrameworkToOutputPath>
		<BaseOutputPath>..\..\bin</BaseOutputPath>

		<!--<GenerateAssemblyInfo>False</GenerateAssemblyInfo>
		<OutputType>Library</OutputType>-->
		<!--<AssemblySearchPaths>..\..\..\inc\;$(AssemblySearchPaths)</AssemblySearchPaths>-->
	</PropertyGroup>
	<PropertyGroup Condition="'$(Configuration)|$(Platform)'=='Debug|AnyCPU'">
		<DefineConstants>$(DefineConstants);AC</DefineConstants>
	</PropertyGroup>
	<PropertyGroup Condition="'$(Configuration)|$(Platform)'=='Release|AnyCPU'">
		<DefineConstants>$(DefineConstants);AC</DefineConstants>
	</PropertyGroup>
	<ItemGroup>
		<Compile Include="..\Test.OpenDwg.NC.23.1\CommandMC.cs" Link="CommandMC.cs" />
		<Compile Include="..\Test.OpenDwg.NC.23.1\CommandMCD.cs" Link="CommandMCD.cs" />
		<Compile Include="..\Test.OpenDwg.NC.23.1\CommandMC_for.cs" Link="CommandMC_for.cs" />
		<Compile Include="..\Test.OpenDwg.NC.23.1\CommandTG.cs" Link="CommandTG.cs" />
		<Compile Include="..\Test.OpenDwg.NC.23.1\CommandTGMC.cs" Link="CommandTGMC.cs" />
		<Compile Include="..\Test.OpenDwg.NC.23.1\ConfigNLog.cs" Link="ConfigNLog.cs" />
		<Compile Include="..\Test.OpenDwg.NC.23.1\InitCmd.cs" Link="InitCmd.cs" />
		<Compile Include="..\Test.OpenDwg.NC.23.1\Logger.cs" Link="Logger.cs" />
		<Compile Include="..\Test.OpenDwg.NC.23.1\Logging.cs" Link="Logging.cs" />
		<Compile Include="..\Test.OpenDwg.NC.23.1\Services.cs" Link="Services.cs" />
		<Compile Include="..\Test.OpenDwg.NC.23.1\ServicesCAD.cs" Link="ServicesCAD.cs" />
		<Compile Include="..\Test.OpenDwg.NC.23.1\McNotificationServise.cs" Link="McNotificationServise.cs" />
	</ItemGroup>
	<ItemGroup>
		<PackageReference Include="AutoCAD.NET" Version="25.0.1" />
		<PackageReference Include="AutoCAD.NET.Core" Version="25.0.0" />
		<PackageReference Include="MultiCAD.NET" Version="25.0.6785.4733" />
		<PackageReference Include="NLog" Version="6.0.7" />
	</ItemGroup>
	<ItemGroup>
		<None Include="..\Test.OpenDwg.NC.23.1\Config\NLog - Копировать.config" Link="Config\NLog - Копировать.config" />
		<None Include="..\Test.OpenDwg.NC.23.1\Config\NLog.debug.config" Link="Config\NLog.debug.config" />
		<None Include="..\Test.OpenDwg.NC.23.1\Config\NLog.release.config" Link="Config\NLog.release.config" />
		<None Include="..\Test.OpenDwg.NC.23.1\Config\Target_AutoCadCommandLine.config" Link="Config\Target_AutoCadCommandLine.config" />
	</ItemGroup>
	<Target Name="CopyNLogConfig" AfterTargets="Build">
		<Copy
		  SourceFiles="..\Test.OpenDwg.NC.23.1\Config\NLog.$(Configuration).config"
		  DestinationFiles="$(OutDir)NLog.config"
		  SkipUnchangedFiles="true" />
	</Target>
</Project>

## Response:
Отлично, ты уже почти сделал **идеальную схему** 👍  
Давай я:

1.  Подтвержу, что **текущая конфигурация рабочая**
2.  Покажу, **что можно улучшить для nanoCAD 23 / 26 / AutoCAD**
3.  Дам **рекомендуемый финальный вариант**, который можно копировать как эталон

* * *

1️⃣ Текущий `Target CopyNLogConfig` — ✔ корректный
--------------------------------------------------

Во всех трёх проектах:

```xml
<Target Name="CopyNLogConfig" AfterTargets="Build">
  <Copy
    SourceFiles="..\Test.OpenDwg.NC.23.1\Config\NLog.$(Configuration).config"
    DestinationFiles="$(OutDir)NLog.config"
    SkipUnchangedFiles="true" />
</Target>
```

### Это:

*   ✔ **правильный MSBuild-подход**
*   ✔ работает с linked-файлами
*   ✔ корректно выбирает `Debug / Release`
*   ✔ одинаково работает для:
    *   nanoCAD 23
    *   nanoCAD 26
    *   AutoCAD

Для SDK nanoCAD / AutoCAD **никаких ограничений тут нет** — это обычная MSBuild-логика.

* * *

2️⃣ Главное улучшение №1 — защита от ошибки файла
-------------------------------------------------

Сейчас, если файла нет — сборка упадёт.

Рекомендую **безопасный вариант**:

```xml
<Target Name="CopyNLogConfig" AfterTargets="Build">
  <ItemGroup>
    <_NLogConfig Include="..\Test.OpenDwg.NC.23.1\Config\NLog.$(Configuration).config"
                 Condition="Exists('..\Test.OpenDwg.NC.23.1\Config\NLog.$(Configuration).config')" />
  </ItemGroup>

  <Copy
    SourceFiles="@(_NLogConfig)"
    DestinationFiles="$(OutDir)NLog.config"
    SkipUnchangedFiles="true" />
</Target>
```

✔ сборка не падает  
✔ удобно, если конфиг временно отсутствует

* * *

3️⃣ Главное улучшение №2 — вынести путь в свойство (очень рекомендую)
---------------------------------------------------------------------

Сейчас путь к общему проекту **захардкожен**.

### Правильнее так:

```xml
<PropertyGroup>
  <SharedConfigDir>..\Test.OpenDwg.NC.23.1\Config</SharedConfigDir>
</PropertyGroup>
```

и Target:

```xml
<Target Name="CopyNLogConfig" AfterTargets="Build">
  <Copy
    SourceFiles="$(SharedConfigDir)\NLog.$(Configuration).config"
    DestinationFiles="$(OutDir)NLog.config"
    SkipUnchangedFiles="true"
    Condition="Exists('$(SharedConfigDir)\NLog.$(Configuration).config')" />
</Target>
```

✔ легко менять структуру  
✔ единообразно во всех проектах

* * *

4️⃣ Главное улучшение №3 — общий `Directory.Build.targets` ⭐⭐⭐
--------------------------------------------------------------

Так как **nanoCAD 23 / 26 / AutoCAD** используют **ОДИНАКОВЫЙ Target**,  
лучшее решение — **один файл на всё решение**.

### 📁 В корне solution:

`Directory.Build.targets`

```xml
<Project>
  <PropertyGroup>
    <SharedConfigDir>$(SolutionDir)Test.OpenDwg.NC.23.1\Config</SharedConfigDir>
  </PropertyGroup>

  <Target Name="CopyNLogConfig" AfterTargets="Build">
    <Copy
      SourceFiles="$(SharedConfigDir)\NLog.$(Configuration).config"
      DestinationFiles="$(OutDir)NLog.config"
      SkipUnchangedFiles="true"
      Condition="Exists('$(SharedConfigDir)\NLog.$(Configuration).config')" />
  </Target>
</Project>
```

После этого **УДАЛЯЕШЬ `<Target CopyNLogConfig>` из всех `.csproj`**.

✔ ноль дублирования  
✔ единый стандарт  
✔ добавил новый CAD-проект → всё работает автоматически

* * *

5️⃣ nanoCAD / AutoCAD — нюансы, которые ты учёл правильно
---------------------------------------------------------

✔ `AppendTargetFrameworkToOutputPath=false` — **обязательно для плагинов CAD**  
✔ `BaseOutputPath=..\..\bin` — **правильно**  
✔ `PlatformTarget=x64` — **обязательно**  
✔ NLog 6 — **нормально работает и в NC 23, и в 26, и в AC**

* * *

6️⃣ Итоговая рекомендация (коротко)
-----------------------------------

**Оставить:**

*   linked-файлы в `Test.OpenDwg.NC.23.1`
*   единый набор `NLog.debug / release`

**Сделать:**

*   вынести `CopyNLogConfig` в `Directory.Build.targets`
*   путь — через свойство
*   `Exists()` для защиты

Это будет **максимально чистая, SDK-совместимая и масштабируемая схема**  
— ровно так, как делают плагины под несколько CAD одновременно.

Если хочешь, следующим шагом можем:

*   сделать **NLog include + AutoCAD CommandLine target**
*   или связать `NC / AC` через `DefineConstants` в одном `NLog.config`

## Prompt:
Объединить в один проект эти три проекта хорошая идея?

## Response:
Коротко: **нет, объединять в один проект — плохая идея** ❌  
Длинно и по делу — ниже, с привязкой к **nanoCAD 23 / 26 / AutoCAD**.

* * *

Почему **НЕ стоит** делать один проект
--------------------------------------

### 1️⃣ Разные платформы = разные AppDomain / хосты

| Платформа | Особенности |
| --- | --- |
| nanoCAD 23 | .NET 6, свой загрузчик |
| nanoCAD 26 | .NET 6 + отличия SDK |
| AutoCAD | .NET 8, другой хост |

Даже если код **компилируется**, загрузка может:

*   упасть при старте
*   не загрузить команды
*   конфликтовать по версиям зависимостей

👉 **Один DLL ≠ один плагин**

* * *

### 2️⃣ Нельзя безопасно ссылаться на SDK всех CAD сразу

Если в одном проекте:

```xml
<PackageReference Include="AutoCAD.NET" />
<PackageReference Include="nanoCAD.Platform.NET" />
```

то ты получишь:

*   конфликт типов (`Application`, `Editor`, `Document`)
*   ненадёжную загрузку assembly
*   проблемы при `net8.0` ↔ `net6.0`

**Особенно опасно** для AutoCAD.

* * *

### 3️⃣ Условная компиляция (#if NC / AC) — ловушка

Ты уже используешь:

```csharp
#if NC26
#elif NC
#elif AC
#endif
```

В одном проекте это быстро превращается в:

*   нечитаемый код
*   неотлаживаемые ветки
*   ошибки, которые видны только в одном CAD

> В CAD-плагинах условная компиляция должна быть **межпроектной**, а не внутри всего кода.

* * *

### 4️⃣ Деплой и отладка становятся болью

| Сейчас | Один проект |
| --- | --- |
| 3 DLL | 1 DLL с магией |
| Понятно, куда копировать | Нужно помнить режим |
| Ясный stacktrace | #if-ад |
| Можно грузить параллельно | Нет |

* * *

Как **ПРАВИЛЬНО** объединять (и ты почти так сделал)
----------------------------------------------------

### ⭐ Рекомендуемая архитектура

```
/Core (netstandard2.0 или net6.0)
  - Логика
  - NLog
  - Сервисы
  - DTO

/Adapter.NanoCAD23 (net6.0)
  - Команды
  - SDK nanoCAD 23

/Adapter.NanoCAD26 (net6.0-windows7.0)
  - Команды
  - SDK nanoCAD 26

/Adapter.AutoCAD (net8.0)
  - Команды
  - SDK AutoCAD
```

Ты **уже** используешь общий код через `Link` — это почти Core, просто физически не вынесен.

* * *

Что можно улучшить в твоей схеме
--------------------------------

### 1️⃣ Вместо `Link` → общий проект

Сейчас:

```xml
<Compile Include="..\Test.OpenDwg.NC.23.1\*.cs" Link="..." />
```

Лучше:

```xml
<ProjectReference Include="..\Test.OpenDwg.Core\Test.OpenDwg.Core.csproj" />
```

✔ быстрее сборка  
✔ нормальная навигация  
✔ нет дублирования

* * *

### 2️⃣ Минимум `#if`

Оставить только:

*   точки входа
*   CAD-специфичные сервисы

Вся логика — **без условной компиляции**.

* * *

Когда ОДИН проект всё-таки допустим
-----------------------------------

❗ Только если:

*   один CAD
*   одна версия SDK
*   один TargetFramework
*   нет AutoCAD

👉 **не твой случай**

* * *

Итог (чётко)
------------

**❌ Один проект на всё — плохая идея**  
**✅ Несколько адаптеров + общее ядро — правильная архитектура**

Ты уже интуитивно пошёл **правильным путём**, просто следующий шаг —  
вынести общий код в `Core`.

Если хочешь, могу:

*   предложить **структуру Core-проекта**
*   показать, как вынести `NLog`, `Services`, `InitCmd`
*   показать пример **Adapter для nanoCAD / AutoCAD** без `#if`

## Prompt:
Предложи труктуру

## Response:
Отлично, давай сразу **практичную, «промышленную» структуру** под **nanoCAD 23 / nanoCAD 26 / AutoCAD**, без теории и лишнего абстрактного ООП.

Ниже — структура, которая:

*   убирает `#if` почти полностью
*   упрощает сопровождение
*   хорошо ложится на CAD-SDK
*   масштабируется под новые версии CAD

* * *

🎯 Целевая архитектура
----------------------

**Принцип**  
👉 _один CAD = один адаптер (плагин DLL)_  
👉 _вся логика и инфраструктура — в Core_

```
Solution
│
├─ src
│  │
│  ├─ Core
│  │  └─ Test.OpenDwg.Core
│  │     ├─ Test.OpenDwg.Core.csproj
│  │     │
│  │     ├─ Logging
│  │     │  ├─ ILogger.cs
│  │     │  ├─ Log.cs
│  │     │  └─ NLogBootstrap.cs
│  │     │
│  │     ├─ Services
│  │     │  ├─ INotificationService.cs
│  │     │  ├─ IDocumentService.cs
│  │     │  └─ IEditorService.cs
│  │     │
│  │     ├─ Commands
│  │     │  ├─ CommandContext.cs
│  │     │  └─ BaseCommand.cs
│  │     │
│  │     ├─ Models
│  │     │  └─ CommandResult.cs
│  │     │
│  │     └─ Utils
│  │        └─ Guard.cs
│  │
│  ├─ Adapters
│  │  │
│  │  ├─ Test.OpenDwg.NanoCAD23
│  │  │  ├─ Test.OpenDwg.NanoCAD23.csproj
│  │  │  ├─ References (nanoCAD 23 SDK)
│  │  │  │
│  │  │  ├─ Entry
│  │  │  │  └─ PluginEntry.cs
│  │  │  │
│  │  │  ├─ Commands
│  │  │  │  └─ McCommands.cs
│  │  │  │
│  │  │  ├─ Services
│  │  │  │  ├─ NcEditorService.cs
│  │  │  │  └─ NcNotificationService.cs
│  │  │  │
│  │  │  └─ Bootstrap
│  │  │     └─ NanoCadBootstrap.cs
│  │  │
│  │  ├─ Test.OpenDwg.NanoCAD26
│  │  │  ├─ Test.OpenDwg.NanoCAD26.csproj
│  │  │  └─ (аналогично 23, но SDK 26)
│  │  │
│  │  └─ Test.OpenDwg.AutoCAD
│  │     ├─ Test.OpenDwg.AutoCAD.csproj
│  │     ├─ References (AutoCAD SDK)
│  │     │
│  │     ├─ Entry
│  │     │  └─ PluginEntry.cs
│  │     │
│  │     ├─ Services
│  │     │  ├─ AcEditorService.cs
│  │     │  └─ AcNotificationService.cs
│  │     │
│  │     └─ Bootstrap
│  │        └─ AutoCadBootstrap.cs
│  │
│  └─ Shared
│     └─ Config
│        ├─ NLog.debug.config
│        ├─ NLog.release.config
│        └─ Target_AutoCadCommandLine.config
│
├─ Directory.Build.props
├─ Directory.Build.targets
└─ Test.OpenDwg.sln
```

* * *

🧱 Core — что ТУДА класть
-------------------------

### ✔ МОЖНО

*   бизнес-логика
*   обработка DWG
*   алгоритмы
*   логирование (через абстракции)
*   контракты сервисов

### ❌ НЕЛЬЗЯ

*   ссылки на nanoCAD / AutoCAD
*   `Editor`, `Document`, `Application`
*   `CommandMethod`

* * *

🧩 Пример Core-интерфейсов
--------------------------

```csharp
public interface IEditorService
{
    void Write(string message);
}

public interface INotificationService
{
    void Info(string text);
    void Error(string text);
}
```

* * *

🧩 Реализация в nanoCAD
-----------------------

```csharp
internal sealed class NcEditorService : IEditorService
{
    public void Write(string message)
    {
        Application.DocumentManager.MdiActiveDocument
            ?.Editor.WriteMessage(message);
    }
}
```

* * *

🚀 Bootstrap (ключевой момент)
------------------------------

Каждый CAD сам **инициализирует Core**:

```csharp
public static class NanoCadBootstrap
{
    public static void Init()
    {
        Log.Init(); // NLog
        ServiceLocator.Register<IEditorService>(new NcEditorService());
        ServiceLocator.Register<INotificationService>(new NcNotificationService());
    }
}
```

* * *

🧠 Команды — ТОЛЬКО в адаптерах
-------------------------------

```csharp
[CommandMethod("MC_TEST")]
public void TestCommand()
{
    NanoCadBootstrap.Init();
    CoreCommands.RunTest();
}
```

* * *

🔧 Directory.Build.targets (общий для всех)
-------------------------------------------

```xml
<Project>
  <PropertyGroup>
    <SharedConfigDir>$(SolutionDir)src\Shared\Config</SharedConfigDir>
  </PropertyGroup>

  <Target Name="CopyNLogConfig" AfterTargets="Build">
    <Copy
      SourceFiles="$(SharedConfigDir)\NLog.$(Configuration).config"
      DestinationFiles="$(OutDir)NLog.config"
      SkipUnchangedFiles="true"
      Condition="Exists('$(SharedConfigDir)\NLog.$(Configuration).config')" />
  </Target>
</Project>
```

* * *

🔥 Что ты получаешь
-------------------

✔ минимум `#if`  
✔ независимая сборка CAD-плагинов  
✔ один Core → три адаптера  
✔ понятная отладка  
✔ готовность к nanoCAD 27 / AutoCAD 2026

* * *

Следующий шаг (могу сделать)
----------------------------

1.  Пример **реального Core-Command**
2.  Готовый **Bootstrap для nanoCAD 23/26**
3.  Пример **NLog target для AutoCAD CommandLine**
4.  Миграция твоих текущих файлов в эту структуру

Скажи, с чего начнём.

## Prompt:
Если дам тебе ссылку на гитхаб это поможет?

## Response:
Да — **это очень поможет** 👍  
Причём именно в твоём случае.

### Что даст ссылка на GitHub

Если ты дашь репозиторий (или даже private-ссылку / zip):

#### 1️⃣ Я смогу предложить **структуру не “в вакууме”, а под твой реальный код**

*   какие файлы реально стоит вынести в `Core`
*   что оставить в адаптерах
*   где у тебя уже есть «скрытый Core» через `Link`

#### 2️⃣ Уберу лишние `#if` и покажу **конкретные места**

Не абстрактно «уменьшить условную компиляцию», а:

*   _вот этот класс → Core_
*   _вот этот метод → интерфейс_
*   _вот это → адаптер nanoCAD / AutoCAD_

#### 3️⃣ Смогу:

*   собрать **единый `Directory.Build.targets`**
*   проверить `TargetFramework` / `PackageReference`
*   подсказать, где возможны проблемы при загрузке в CAD

#### 4️⃣ Подготовить **пошаговый план миграции**

Без «переписать всё», а:

1.  вынести логирование
2.  вынести сервисы
3.  заменить `Link` на `ProjectReference`
4.  оставить команды как есть

* * *

### Что можно дать

Подойдёт любой вариант:

*   🔗 ссылка на GitHub (public)
*   🔒 private repo + временный доступ
*   📦 архив (`zip`) проекта
*   даже **один ключевой проект**, не всё решение

* * *

### Что я НЕ буду делать без твоего разрешения

*   не буду «ломать» архитектуру
*   не буду навязывать DI-фреймворки
*   не буду тащить лишние абстракции

* * *

👉 **Итог:**  
Да, ссылка на GitHub позволит сделать **реальную, удобную архитектуру под твой код и CAD-SDK**, а не теоретическую.

Кидай ссылку — и пойдём по взрослому пути 🙂

## Prompt:
https://github.com/doctorRaz/Collection-of-nanoCAD-API-bugs
Смотрим opendwg

## Response:
Да — я вижу репозиторий, и могу ориентироваться по структуре и названию папки **OpenDwg** в нём. Вот краткая визуализация структуры (судя по GitHub-предварительному просмотру):

```
Collection-of-nanoCAD-API-bugs/
├─ ConsoleApp/
├─ OpenDwg/
├─ nanoCAD.Samples.NET/
├─ Bugs_nanoCAD.sln
├─ README.md
```

Содержимое папки **OpenDwg** делится на CAD-специфичные реализации чтения DWG:

*   `CommandTG.cs` — читает Teigha (ODA)
*   `CommandMC.cs` — читает через Multicad API
*   скорее всего другие связанные файлы уровня платформы (AutoCAD / nanoCAD) [GitHub](https://github.com/doctorRaz/Collection-of-nanoCAD-API-bugs)

Это хорошо, потому что показывает **структуру твоего реального проекта**, а значит можно предложить **практичную модульную архитектуру**.

* * *

📌 Предложенная структура, привязанная к содержимому репозитория
----------------------------------------------------------------

```
/src
│
├─ Core
│   ├─ Test.OpenDwg.Core
│   │   ├─ Commands
│   │   │   └─ OpenDwgLogic.cs     # общая логика для DWG
│   │   ├─ Models
│   │   ├─ Services
│   │   │   ├─ IFileReaderService.cs
│   │   │   └─ ILogService.cs
│   │   └─ Utils
│
├─ Adapters
│   ├─ Adapter.NanoCAD23
│   │   ├─ PluginEntry.cs           # nanoCAD 23 загрузчик
│   │   ├─ Services
│   │   │   └─ NcFileReaderService.cs
│   │   └─ Commands
│   │       └─ NcOpenDwgCommands.cs
│   │
│   ├─ Adapter.NanoCAD26
│   │   ├─ PluginEntry.cs
│   │   ├─ Services
│   │   │   └─ Nc26FileReaderService.cs
│   │   └─ Commands
│   │
│   └─ Adapter.AutoCAD
│       ├─ PluginEntry.cs
│       ├─ Services
│       │   └─ AcFileReaderService.cs
│       └─ Commands
│
├─ Shared
│   └─ Config
│       ├─ NLog.debug.config
│       ├─ NLog.release.config
│       └─ Target_AutoCadCommandLine.config
│
├─ Samples
│   ├─ Samples.App.Console        # переносит ConsoleApp сюда
│   └─ Samples.GUI (если есть)
│
├─ Bugs_nanoCAD.sln
```

* * *

🧠 Как мэппить этот шаблон на твой конкретный код
-------------------------------------------------

### 📍 `OpenDwg` → **Core**

Сейчас `OpenDwg` содержит логику открытия/чтения DWG через разные API. Это идеальный кандидат в **Core** — по сути это **независимая логика**, просто через разные абстракции сервиса чтения.

После реорганизации туда попадёт:

```csharp
public interface IFileReaderService
{
    IReadResult Open(string path);
}
```

И общий код, который использует эту абстракцию.  
А конкретные реализации будут стоять в адаптерах.

* * *

### 📍 `CommandTG.cs`, `CommandMC.cs` → **Адаптеры**

Сейчас в OpenDwg они лежат просто рядом, но содержат зависимости:

*   на Teigha/ODA
*   на MultiCAD API

Именно эти внешние зависимости **нужно изолировать** в отдельный проект-адаптер — потому что у NanoCAD и AutoCAD разные API.

* * *

### 📍 `Shared/Config`

Эта папка как раз то, о чём мы говорили про `Directory.Build.targets`:  
в ней хранятся конфигурационные файлы _NLog_, которые потом копируются в выходной каталог (через MSBuild) для каждого адаптера.

* * *

### 📍 `ConsoleApp` → `Samples.App.Console`

Если в консольке тесты/проверки открытий файлов — очень круто выделить это в отдельный проект, который использует **Core** напрямую (без привязки к CAD).  
Это твоё тестирование DWG-чтения:

```
Samples.App.Console
  - Uses Test.OpenDwg.Core
  - Для отладки алгоритмов DWG
```

* * *

🛠 Преимущества такой структуры
-------------------------------

### 🟢 **Модульность**

Каждый CAD имеет свой адаптер, но логика DWG — общая.

### 🟢 **Масштабируемость**

Появляется nanoCAD 27, nanoCAD 28 и т. д. → добавил адаптер, не ломая Core.

### 🟢 **Чистый код**

Убираем `#if NC / AC` в пользу интерфейсов → Core чистый.

* * *

🧱 Пример интерфейса в Core
---------------------------

```csharp
public interface IFileReaderService
{
    bool CanRead(string path);
    DwgDocument Read(string path);
}
```

И конкретная реализация для nanoCAD:

```csharp
public class NcFileReaderService : IFileReaderService
{
    public bool CanRead(string path) => /* проверка формата */;
    public DwgDocument Read(string path) { … }
}
```

* * *

📌 Как начать миграцию сейчас (шаги)
------------------------------------

1.  Создать **Test.OpenDwg.Core** и вынести туда общий код из OpenDwg
2.  В каждом адаптере сделать реализацию `IFileReaderService`
3.  Переместить `Shared/Config` в отдельный каталог и настроить `Directory.Build.targets`
4.  Переместить **ConsoleApp** в `Samples.App.Console`, сделать ссылку на Core

* * *

Если хочешь, я могу:  
✅ показать конкретный **pull-request-style diff** для твоего репо  
— с реальными изменениями файлов и структурой каталогов,  
чтобы было **по шагам делать**.

Хочешь именно **diff-патч** для репо?

## Prompt:
Хочу

## Response:
Отлично 👍 Тогда идём **пошагово, как при реальном рефакторинге**, без «сломать всё сразу».

Я предлагаю такой формат работы 👇  
(если устраивает — сразу начнём с шага 1)

* * *

📋 Формат, который предлагаю
----------------------------

Я буду делать **pull-request-style план**:

*   📁 _какие папки создать_
*   📄 _какие файлы куда перенести_
*   ✂ _что удалить / что оставить_
*   🔁 _что временно оставить через `Link`, а что сразу вынести_
*   🧩 _примеры кода до / после_

Без абстрактных рассуждений — **конкретные действия**.

* * *

🚦 План миграции (предлагаю утвердить)
--------------------------------------

### **Этап 1 — минимальный и безопасный (ничего не ломает)** ⭐

**Цель:** перестать дублировать код, не трогая команды

1.  Создать проект
    ```
    src/Core/Test.OpenDwg.Core
    ```
2.  Вынести туда:
    *   `Logger.cs`
    *   `Logging.cs`
    *   `ConfigNLog.cs`
    *   общие `Services.cs` (без CAD API)
3.  Подключить Core через `ProjectReference`
4.  Старые `Link` **пока оставить** (чтобы всё собиралось)

➡ Результат:  
Core уже есть, плагины работают как раньше.

* * *

### **Этап 2 — убрать CAD-зависимости из Core**

**Цель:** Core вообще не знает, что такое nanoCAD / AutoCAD

1.  В Core:
    *   создать интерфейсы  
        `IEditorService`, `INotificationService`
2.  В nanoCAD / AutoCAD:
    *   сделать реализации (`NcEditorService`, `AcEditorService`)
3.  Ввести простой `Bootstrap`

➡ Результат:  
`#if NC / AC` почти исчезают.

* * *

### **Этап 3 — OpenDwg как модуль**

**Цель:** логика OpenDwg = чистый Core

1.  Вынести `OpenDwg` логику в:
    ```
    Core/Commands/OpenDwgLogic.cs
    ```
2.  `CommandMC.cs`, `CommandTG.cs` оставить **только как точки входа**
3.  Консольное приложение использовать Core напрямую

➡ Результат:  
OpenDwg тестируется **без CAD**.

* * *

### **Этап 4 — финальная чистка**

*   убрать все `Link`
*   каждый CAD = чистый адаптер
*   общий `Directory.Build.targets`

* * *

❓ Перед тем как начать — уточню 2 вещи (важно)
----------------------------------------------

Ответь коротко:

1️⃣ **С какого этапа начинаем?**

*   `1` — максимально безопасно
*   `2` — сразу с интерфейсами
*   `3` — сразу OpenDwg как Core

2️⃣ **Формат результата**

*   A) просто пошаговые инструкции
*   B) инструкции + **готовые `.csproj` и файлы кода**
*   C) инструкции + **diff-блоки (как в PR)** ← _рекомендую_

* * *

Как только ответишь — начинаем **с конкретных файлов твоего репозитория**  
(`OpenDwg`, `Logger`, `Services`, `CommandMC/TG` и т.д.).

## Prompt:
Резюмируй этот чат с примерами  кода и оформи как шпаргалку в docx

## Response:
Готово ✅  
Я сделал **шпаргалку в формате DOCX** с резюме всего чата, архитектурой и **примерами кода**, ориентированную именно на **nanoCAD 23 / nanoCAD 26 / AutoCAD** и твой OpenDwg-кейс.

👉 **Скачать шпаргалку (DOCX)**

### Что внутри документа

*   главный архитектурный вывод (почему не один проект)
*   рекомендуемая структура solution
*   что класть в Core / что в адаптеры
*   примеры интерфейсов и реализаций
*   bootstrap-подход
*   команды CAD
*   единый `Directory.Build.targets` для NLog
*   пошаговый план миграции

Это уже можно:

*   хранить как **шпаргалку**
*   дополнять по мере развития
*   использовать как **эталон для новых проектов**

Если хочешь, следующим шагом могу:

*   расширить docx конкретно под твой **GitHub-репозиторий (OpenDwg)**
*   добавить раздел **“типовые баги nanoCAD API”**
*   или оформить **вторую шпаргалку**: _NLog + CAD (nanoCAD / AutoCAD)_

## Prompt:
.csproj
 Задание Namespase
Лучшие практики

## Response:
Ниже — **лучшие практики задания `RootNamespace` и неймспейсов в `.csproj`** именно для **плагинов (nanoCAD / AutoCAD)** и **многопроектных решений** вроде твоего.

Без воды, с примерами.

* * *

1️⃣ `RootNamespace`: что это и зачем
------------------------------------

`RootNamespace` используется:

*   как **namespace по умолчанию** для новых файлов
*   как база для `$(RootNamespace)` в MSBuild
*   _НЕ влияет напрямую_ на загрузку плагина CAD

```xml
<RootNamespace>dRz.Test.OpenDwg</RootNamespace>
```

✔ допустимо  
❌ не обязано совпадать с именем сборки  
❌ не обязано совпадать с каталогами

* * *

2️⃣ Главное правило №1 — RootNamespace = логический уровень проекта
-------------------------------------------------------------------

❌ Плохо:

```xml
<RootNamespace>dRz</RootNamespace>
```

❌ Тоже плохо:

```xml
<RootNamespace>dRz.Test</RootNamespace>
```

✔ Хорошо:

```xml
<RootNamespace>dRz.Test.OpenDwg.Core</RootNamespace>
<RootNamespace>dRz.Test.OpenDwg.NanoCAD23</RootNamespace>
<RootNamespace>dRz.Test.OpenDwg.NanoCAD26</RootNamespace>
<RootNamespace>dRz.Test.OpenDwg.AutoCAD</RootNamespace>
```

👉 **Один проект = один корневой namespace**

* * *

3️⃣ RootNamespace и AssemblyName — как правильно
------------------------------------------------

### Рекомендовано

```xml
<PropertyGroup>
  <AssemblyName>dRz.Test.OpenDwg.NC26</AssemblyName>
  <RootNamespace>dRz.Test.OpenDwg.NanoCAD26</RootNamespace>
</PropertyGroup>
```

Почему:

*   `AssemblyName` — для загрузчика CAD
*   `RootNamespace` — для кода

Это **нормальная практика**, особенно для плагинов.

* * *

4️⃣ Namespace в коде = RootNamespace + структура папок
------------------------------------------------------

### Структура

```
Core
 ├─ Logging
 │   └─ Log.cs
 └─ Services
     └─ IEditorService.cs
```

### Код

```csharp
namespace dRz.Test.OpenDwg.Core.Logging;

public static class Log { }
```

✔ читаемо  
✔ не зависит от физического пути  
✔ легко рефакторится

* * *

5️⃣ НЕ используй авто-генерацию namespace из пути
-------------------------------------------------

❌ Плохо (Visual Studio default):

```csharp
namespace Test.OpenDwg.Core.Logging;
```

❌ Ещё хуже при `Link`:

```csharp
namespace Test.OpenDwg.NanoCAD26.Logging;
```

✔ Лучше всегда писать явно.

* * *

6️⃣ Общий префикс — но без “Common”, “Shared”
---------------------------------------------

❌ Плохо:

```text
dRz.Common
dRz.Shared
```

✔ Лучше:

```text
dRz.Test.OpenDwg.Core
dRz.Test.OpenDwg.Abstractions (если понадобится)
```

* * *

7️⃣ CAD-адаптеры: правило неймспейсов
-------------------------------------

### ✔ Хорошо

```csharp
namespace dRz.Test.OpenDwg.NanoCAD26.Entry;
namespace dRz.Test.OpenDwg.NanoCAD26.Commands;
namespace dRz.Test.OpenDwg.NanoCAD26.Services;
```

### ❌ Плохо

```csharp
namespace dRz.Test.OpenDwg;
```

(теряется принадлежность к CAD)

* * *

8️⃣ EntryPoint и namespace — критично для CAD
---------------------------------------------

### Рекомендуется

```csharp
namespace dRz.Test.OpenDwg.NanoCAD26.Entry;

[assembly: ExtensionApplication(typeof(PluginEntry))]

public sealed class PluginEntry : IExtensionApplication
{
    public void Initialize() { }
    public void Terminate() { }
}
```

Почему:

*   нет конфликтов при загрузке нескольких DLL
*   можно грузить 23 и 26 одновременно
*   stacktrace сразу понятен

* * *

9️⃣ Multi-Targeting? Namespace не меняется
------------------------------------------

Если вдруг будет:

```xml
<TargetFrameworks>net6.0-windows;net8.0-windows</TargetFrameworks>
```

❗ **НЕ меняй namespace**  
Меняется только адаптер / сборка.

* * *

10️⃣ Итоговая таблица (коротко)
-------------------------------

| Вопрос | Правило |
| --- | --- |
| RootNamespace | \= логическому проекту |
| AssemblyName | можно CAD-специфичный |
| Namespace в коде | явный, стабильный |
| Core | без CAD в namespace |
| Адаптеры | CAD-имя в namespace |
| `Link` | не должен влиять на namespace |

* * *

Рекомендую для твоего решения
-----------------------------

```xml
<!-- Core -->
<RootNamespace>dRz.Test.OpenDwg.Core</RootNamespace>

<!-- nanoCAD -->
<RootNamespace>dRz.Test.OpenDwg.NanoCAD23</RootNamespace>
<RootNamespace>dRz.Test.OpenDwg.NanoCAD26</RootNamespace>

<!-- AutoCAD -->
<RootNamespace>dRz.Test.OpenDwg.AutoCAD</RootNamespace>
```

Если хочешь, следующим шагом могу:

*   проверить **конкретный `.csproj`**
*   предложить **переименование namespace в коде**
*   сделать **миграционный чеклист без поломки бинарной совместимости**

## Prompt:
Намеспасе должно автоматически..
Откуда лучше брать в проекте?

## Response:
Короткий ответ: **да, namespace должен формироваться автоматически**,  
и **единственный корректный источник — `RootNamespace` проекта**.

Ни путь к файлу, ни `AssemblyName` — **не подходят**.

Ниже — чётко и по практике.

* * *

1️⃣ Откуда _правильно_ брать namespace
--------------------------------------

### ✅ Источник №1 (и единственный базовый)

```xml
<RootNamespace>dRz.Test.OpenDwg.NanoCAD26</RootNamespace>
```

Именно:

*   Visual Studio
*   MSBuild
*   `dotnet new`  
    используют **`RootNamespace`** как основу.

* * *

2️⃣ Как должен формироваться namespace автоматически
----------------------------------------------------

### Правильная формула

```
namespace = RootNamespace + относительный путь папки
```

Пример:

**csproj**

```xml
<RootNamespace>dRz.Test.OpenDwg.Core</RootNamespace>
```

**Файл**

```
Services/Logging/NLogBootstrap.cs
```

**Namespace**

```csharp
namespace dRz.Test.OpenDwg.Core.Services.Logging;
```

Это **единственный масштабируемый вариант**.

* * *

3️⃣ Что НЕ использовать как источник
------------------------------------

### ❌ AssemblyName

```xml
<AssemblyName>dRz.OpenDwg.NC26</AssemblyName>
```

Почему нельзя:

*   может отличаться от структуры кода
*   часто CAD-специфичен
*   может меняться для деплоя

* * *

### ❌ Имя проекта (`*.csproj`)

VS может подставить, но:

*   переименование проекта ломает namespace
*   не всегда совпадает с архитектурой

* * *

### ❌ Физический путь файла

Особенно плохо при `Link`:

```csharp
namespace Test.OpenDwg.NanoCAD26.Services; // ❌
```

Файл может физически лежать в другом проекте.

* * *

4️⃣ Практический шаблон для твоих проектов
------------------------------------------

### Core

```xml
<RootNamespace>dRz.Test.OpenDwg.Core</RootNamespace>
```

```csharp
namespace dRz.Test.OpenDwg.Core.Logging;
```

* * *

### nanoCAD 26

```xml
<RootNamespace>dRz.Test.OpenDwg.NanoCAD26</RootNamespace>
```

```csharp
namespace dRz.Test.OpenDwg.NanoCAD26.Services;
```

* * *

### AutoCAD

```xml
<RootNamespace>dRz.Test.OpenDwg.AutoCAD</RootNamespace>
```

```csharp
namespace dRz.Test.OpenDwg.AutoCAD.Entry;
```

* * *

5️⃣ Как добиться _автоматизма_ в Visual Studio
----------------------------------------------

### ✔ Один раз настроить проект

1.  В `.csproj` **явно задать**:

```xml
<RootNamespace>...</RootNamespace>
```

2.  **Всегда создавать файлы через папки проекта**  
    (не перетаскивать из Explorer)
3.  В новых файлах **не редактировать namespace вручную**  
    — VS сам возьмёт `RootNamespace + путь`

* * *

6️⃣ Когда автоматизм ломается (и это нормально)
-----------------------------------------------

| Ситуация | Почему |
| --- | --- |
| `Link` | путь виртуальный |
| старые файлы | namespace задан ранее |
| копипаст | VS не переименовывает |

👉 В этих случаях **правильно не “чинить автоматизм”**,  
а **привести namespace вручную один раз**.

* * *

7️⃣ Итог (как правило)
----------------------

**Правило одного источника истины**:

> 🔹 _RootNamespace — единственный источник базового namespace_  
> 🔹 _Namespace = RootNamespace + папка_  
> 🔹 _AssemblyName — для загрузки, не для кода_

Если хочешь, следующим шагом могу:

*   показать **минимальный шаблон `.csproj`**
*   показать **как безопасно массово выровнять namespace**
*   или разобрать **конкретный файл из твоего репозитория**

## Prompt:
2

## Response:
Ок. **Пункт 2 — минимальный эталон `.csproj`**, с которого namespace будет формироваться **автоматически и правильно**.

Ниже — **шаблон**, который можно копировать без изменений и использовать как базу.

* * *

✅ Минимальный правильный `.csproj`
----------------------------------

### Для **Core**

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net6.0</TargetFramework>

    <!-- ЕДИНСТВЕННЫЙ источник namespace -->
    <RootNamespace>dRz.Test.OpenDwg.Core</RootNamespace>

    <!-- Имя сборки может отличаться -->
    <AssemblyName>dRz.Test.OpenDwg.Core</AssemblyName>

    <Nullable>enable</Nullable>
    <ImplicitUsings>disable</ImplicitUsings>
  </PropertyGroup>

</Project>
```

* * *

### Для **nanoCAD 26**

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net6.0-windows7.0</TargetFramework>

    <!-- БАЗА для namespace -->
    <RootNamespace>dRz.Test.OpenDwg.NanoCAD26</RootNamespace>

    <!-- Имя DLL под загрузчик CAD -->
    <AssemblyName>dRz.Test.OpenDwg.NC26</AssemblyName>

    <PlatformTarget>x64</PlatformTarget>
    <UseWindowsForms>true</UseWindowsForms>
    <AppendTargetFrameworkToOutputPath>false</AppendTargetFrameworkToOutputPath>

    <Nullable>enable</Nullable>
    <ImplicitUsings>disable</ImplicitUsings>
  </PropertyGroup>

</Project>
```

* * *

### Для **AutoCAD**

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net8.0-windows</TargetFramework>

    <RootNamespace>dRz.Test.OpenDwg.AutoCAD</RootNamespace>
    <AssemblyName>dRz.Test.OpenDwg.AC</AssemblyName>

    <PlatformTarget>x64</PlatformTarget>
    <UseWindowsForms>true</UseWindowsForms>
    <AppendTargetFrameworkToOutputPath>false</AppendTargetFrameworkToOutputPath>

    <Nullable>enable</Nullable>
    <ImplicitUsings>disable</ImplicitUsings>
  </PropertyGroup>

</Project>
```

* * *

🧠 Как теперь namespace формируется АВТОМАТИЧЕСКИ
-------------------------------------------------

### Структура проекта

```
Services/
  Editor/
    EditorService.cs
```

### Visual Studio сгенерирует:

```csharp
namespace dRz.Test.OpenDwg.NanoCAD26.Services.Editor;
```

🔹 без ручного ввода  
🔹 без зависимости от пути на диске  
🔹 стабильно при рефакторинге

* * *

❌ Чего в `.csproj` быть НЕ должно
---------------------------------

```xml
<!-- НЕ НУЖНО -->
<GenerateRootNamespace>true</GenerateRootNamespace>
```

```xml
<!-- НЕ НУЖНО -->
<RootNamespace>$(AssemblyName)</RootNamespace>
```

```xml
<!-- НЕ НУЖНО -->
<RootNamespace>$(MSBuildProjectName)</RootNamespace>
```

Это ломает масштабируемость.

* * *

🔒 Золотое правило (коротко)
----------------------------

> **RootNamespace задаётся один раз и никогда не вычисляется.**  
> Всё остальное (папки, файлы) — вторично.

* * *

Следующий логичный шаг:

*   **3️⃣** показать, как _массово выровнять namespace_ в существующем проекте **без поломки кода**
*   **4️⃣** разобрать **конкретный `.csproj` из твоего репо** и привести к этому эталону

Скажи номер.

## Prompt:
3

## Response:
Хорошо. **Пункт 3 — как массово выровнять namespace в существующем проекте**, аккуратно и без «сломать всё».

Ниже — **проверенная последовательность**, именно под большие проекты и плагины CAD.

* * *

🎯 Цель
-------

Привести код к правилу:

```
namespace = RootNamespace + папки проекта
```

без:

*   ручного редактирования сотен файлов
*   поломки сборки
*   изменения логики

* * *

1️⃣ Подготовка (обязательно)
----------------------------

### 1\. Проверить `RootNamespace`

В `.csproj` **должно быть явно**:

```xml
<RootNamespace>dRz.Test.OpenDwg.NanoCAD26</RootNamespace>
```

Если его нет или он вычисляемый — **остановиться и исправить**.

* * *

### 2\. Привести структуру папок в порядок

До:

```
CommandMC.cs
ServicesCAD.cs
Logging.cs
```

После:

```
Commands/
  CommandMC.cs
Services/
  Cad/
    ServicesCAD.cs
Logging/
  Logging.cs
```

❗ Это важно: **VS использует папки для namespace**.

* * *

2️⃣ Массовое выравнивание namespace (БЕЗ расширений)
----------------------------------------------------

### Шаг 1 — Выделить папку проекта

`Right click → Properties → Default namespace`  
(он должен совпадать с `RootNamespace`)

* * *

### Шаг 2 — Rename namespace (Visual Studio)

1.  Открой файл
2.  Поставь курсор на `namespace`
3.  `Ctrl + .`
4.  **Rename namespace to match folder**

Visual Studio:

*   изменит namespace
*   обновит все `using`
*   не тронет логику

👉 Работает **надёжно**, если папки корректны.

* * *

### Шаг 3 — Повторить по папкам (не по файлам)

Делай:

*   `Logging`
*   `Services`
*   `Commands`

Не делай:

*   по одному файлу
*   вперемешку

* * *

3️⃣ Быстрый способ (если файлов много)
--------------------------------------

### Multi-cursor + Replace

Найди:

```csharp
namespace dRz.Test.OpenDwg;
```

Замени на:

```csharp
namespace dRz.Test.OpenDwg.NanoCAD26;
```

⚠ Только если:

*   структура папок уже правильная
*   namespace отличается только корнем

* * *

4️⃣ Что делать с `Link` (важно)
-------------------------------

### ❌ НЕ трогай namespace в linked-файлах

```xml
<Compile Include="..\Core\Logging.cs" Link="Logging\Logging.cs" />
```

Файл **принадлежит Core**, значит:

```csharp
namespace dRz.Test.OpenDwg.Core.Logging;
```

✔ даже если лежит в проекте nanoCAD  
❌ не подстраивать под адаптер

* * *

5️⃣ Как проверить, что всё правильно
------------------------------------

### Чек-лист

*    В проекте **один RootNamespace**
*    В папке `Services` namespace заканчивается на `.Services`
*    Нет namespace без CAD-суффикса в адаптерах
*    Core не содержит `NanoCAD` / `AutoCAD`
*    Нет одинаковых namespace в разных проектах

* * *

6️⃣ Типовые ошибки (из практики)
--------------------------------

### ❌ Ошибка 1

```csharp
namespace dRz.Test.OpenDwg;
```

(теряется принадлежность)

* * *

### ❌ Ошибка 2

```csharp
namespace dRz.Test.OpenDwg.NanoCAD26;
```

в Core-проекте

* * *

### ❌ Ошибка 3

Одинаковый namespace в двух DLL  
→ конфликт при загрузке плагинов

* * *

7️⃣ Когда можно остановиться
----------------------------

Ты всё сделал правильно, если:

*   новый файл **автоматически** получает верный namespace
*   можно удалить файл и создать заново — namespace совпадает
*   `using` стали короче и логичнее

* * *

8️⃣ Рекомендация для твоего репо
--------------------------------

Для `Collection-of-nanoCAD-API-bugs / OpenDwg`:

1.  Сначала **Core**
2.  Потом nanoCAD 23
3.  Потом nanoCAD 26
4.  AutoCAD — в самом конце

Так ты всегда знаешь, где ошибка.

* * *

Если хочешь дальше:

*   могу разобрать **конкретную папку / файл**
*   могу дать **regex для Replace**
*   могу показать, как сделать это через **Roslyn-анализатор**

## Prompt:
Если в папке command есть подпапка  common или share?

## Response:
Коротко: **можно**, но с чётким правилом. Иначе получишь мусор в namespace.

Ниже — **практика, которая работает**.

* * *

Варианты и рекомендации
-----------------------

### ✅ Вариант 1 (РЕКОМЕНДУЕМЫЙ)

**`Commands/Common` — только базовые типы**

```
Commands/
  Common/
    CommandBase.cs
    CommandContext.cs
    ICommandHandler.cs
  Export/
    ExportCommand.cs
  Import/
    ImportCommand.cs
```

Namespace:

```csharp
dRz.Test.OpenDwg.NanoCAD26.Commands.Common
dRz.Test.OpenDwg.NanoCAD26.Commands.Export
```

🔹 `Common` = **инфраструктура команд**  
🔹 не содержит логики конкретной команды  
🔹 не содержит nanoCAD API напрямую

* * *

### ⚠ Вариант 2 (допустим, но осторожно)

**`Shared` — переиспользуемая логика нескольких команд**

```
Commands/
  Shared/
    SelectionHelper.cs
    LayerResolver.cs
  Export/
  Import/
```

Namespace:

```csharp
.Commands.Shared
```

Ограничения:

*   `Shared` **не знает**, кто его использует
*   нет зависимостей `Export → Import`
*   если файл используется вне `Commands` — **это не Shared**

* * *

❌ Чего делать НЕ стоит
----------------------

### ❌ `Commands/Common` с бизнес-логикой

```csharp
// Плохо
Commands/Common/ExportLogic.cs
```

→ это уже `Services` или `UseCases`

* * *

### ❌ `Shared` как свалка

```csharp
Commands/Shared/Utils.cs
```

Если не можешь дать точное имя — файл в неправильном месте.

* * *

### ❌ `Common` + `Shared` одновременно

Выбери **одно**:

*   `Common` — база, контракты
*   `Shared` — конкретные помощники

* * *

🧠 Как выбрать имя (быстрое правило)
------------------------------------

| Вопрос | Да → | Нет → |
| --- | --- | --- |
| Это абстракция? | `Common` | ↓ |
| Используется ≥2 командами? | `Shared` | ↓ |
| Знает про CAD API? | `Commands/*` | `Core/Services` |

* * *

🔒 Жёсткое правило namespace
----------------------------

> **`Common` и `Shared` не должны выходить за `Commands`**

Если их начинают использовать:

*   сервисы
*   bootstrap
*   другие проекты

→ вынести в:

```
Core/
  Commands/
    Abstractions/
```

* * *

Рекомендация для твоего проекта
-------------------------------

Для OpenDwg:

*   `Commands/Common` — **ок**
*   `Commands/Shared` — **если реально есть 2+ команды**
*   иначе сразу `Services`

* * *

Если хочешь:

*   разберём **конкретный файл**: `SelectionHelper.cs`
*   покажу, **как это отразится в namespace**
*   или дам **рефакторинг-решение**, куда лучше вынести сейчас



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)