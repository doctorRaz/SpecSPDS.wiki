# Directory.Build и Props

**User:** dRz  
**Created:** 1/18/2026 20:56:50  
**Updated:** 1/19/2026 8:23:02  
**Exported:** 1/19/2026 21:24:20  
**Link:** [https://chatgpt.com/c/696d1eb8-6f28-832a-a0a8-efc7da993bf6](https://chatgpt.com/c/696d1eb8-6f28-832a-a0a8-efc7da993bf6)  

## Prompt:
<Product> общее название для всех библиотек сборки из Directory.Build или каждой библиотеке свое?

## Response:
Коротко: **одно общее `<Product>` на всю сборку**, если библиотеки логически принадлежат одному продукту. Отдельный `<Product>` — только если это действительно разные продукты.

Как правильно
-------------

### 1\. **Общий продукт (рекомендуется в 90% случаев)**

Если:

*   библиотеки выходят вместе,
*   имеют общий бренд/назначение,
*   используются как единый SDK / аддон / система,

то в `Directory.Build.props`:

```xml
<Project>
  <PropertyGroup>
    <Product>SpecSPDS</Product>
  </PropertyGroup>
</Project>
```

Все проекты наследуют это значение.

**Плюсы:**

*   единое имя в:
    *   свойствах сборки,
    *   логах (NLog `${assembly-product}`),
    *   crash-отчётах,
    *   установщиках;
*   проще сопровождать;
*   корректно для CAD-плагинов и SDK.

* * *

### 2\. **Переопределение в конкретной библиотеке (редко)**

Имеет смысл, если библиотека:

*   распространяется отдельно,
*   может использоваться без остальных,
*   имеет самостоятельный жизненный цикл.

```xml
<Project>
  <PropertyGroup>
    <Product>SpecSPDS.NCad.Adapter</Product>
  </PropertyGroup>
</Project>
```

При этом общий `Directory.Build.props` остаётся базовым.

* * *

### 3\. **Частая ошибка**

❌ Делать `<Product>` равным имени каждой DLL:

```xml
<Product>SpecSPDS.Core</Product>
<Product>SpecSPDS.Logging</Product>
```

Это:

*   засоряет диагностику,
*   ломает группировку логов,
*   не отражает реальную продуктовую модель.

Для этого есть:

*   `<AssemblyName>`
*   `<PackageId>`
*   `<RootNamespace>`

* * *

Практическая рекомендация для твоего проекта
--------------------------------------------

Для структуры вида:

```
SpecSPDS.Core
SpecSPDS.NCad.Loader
SpecSPDS.NCad.Adapter
SpecSPDS.Logging
```

Оптимально:

```xml
<Product>SpecSPDS</Product>
```

А детализацию делать через:

*   `AssemblyName`
*   `Logger name`
*   `NLog` layout (`${logger}`, `${assembly-name}`)

* * *

Краткое правило
---------------

| Сущность | Назначение |
| --- | --- |
| `Product` | **Маркетингово-логический продукт** |
| `AssemblyName` | Физическая DLL |
| `PackageId` | NuGet |
| `Namespace` | Код |
| `Logger` | Диагностика |

Если хочешь — могу предложить **каноничный `Directory.Build.props`** под твой стек (SDK-style + NLog + nanoCAD).

## Prompt:
<Project>
	<PropertyGroup>

		<!--<DateTime -->
		<StartYear>2014</StartYear>
		<CurrentYear>$([System.DateTime]::Now.Year)</CurrentYear>
				
		<!--<Version />-->
		<Deterministic>false</Deterministic>
		<AssemblyVersion>0.1.*</AssemblyVersion>
		<GenerateAssemblyFileVersionAttribute>false</GenerateAssemblyFileVersionAttribute>
		<GenerateAssemblyInformationalVersionAttribute>false</GenerateAssemblyInformationalVersionAttribute>
		<!--<Version />-->

		<!-- Description -->
		<Product>SpecSPDS</Product>
		<Company>doctorRAZ</Company>
		<Authors>Разыграев Андрей</Authors>
		<Description>Спецификация из универсального маркера в nanoCAD 23 и новее</Description>
		<Copyright>Разыграев Андрей</Copyright>
		<Trademark>©doctorRaz $(StartYear)-$(CurrentYear)</Trademark>
	</PropertyGroup>
		<!-- Description -->
	
	<PropertyGroup>
		<SharedConfigDir>$(SolutionDir)\Shared</SharedConfigDir>
	</PropertyGroup>
	<Target Name="CopyNLogConfig" AfterTargets="Build">
		<Copy
		  SourceFiles="$(SharedConfigDir)\NLog.$(Configuration).config"
		  DestinationFiles="$(OutDir)NLog.config"
		  SkipUnchangedFiles="true"
		  Condition="Exists('$(SharedConfigDir)\NLog.$(Configuration).config')" />
	</Target>

</Project>
посмотри это мой Directory.Build.targets
что то добавить убрать???

## Response:
Коротко: структура **в целом корректная**, но есть несколько **технических и концептуальных проблем**, которые стоит исправить. Ниже — по пунктам, без косметики.

* * *

1\. ❗ `AssemblyVersion>0.1.*` — плохая идея (особенно для плагина)
------------------------------------------------------------------

```xml
<AssemblyVersion>0.1.*</AssemblyVersion>
<Deterministic>false</Deterministic>
```

### Почему плохо

*   `*`:
    *   ломает воспроизводимость,
    *   затрудняет диагностику,
    *   может вызывать проблемы с загрузкой плагинов (binding).
*   `Deterministic=false` здесь — следствие, а не решение.

### Рекомендую

```xml
<AssemblyVersion>0.1.0.0</AssemblyVersion>
<FileVersion>0.1.0.0</FileVersion>
<InformationalVersion>0.1.0-dev</InformationalVersion>

<Deterministic>true</Deterministic>
<GenerateAssemblyInfo>true</GenerateAssemblyInfo>
```

И **убрать**:

```xml
<GenerateAssemblyFileVersionAttribute>false</GenerateAssemblyFileVersionAttribute>
<GenerateAssemblyInformationalVersionAttribute>false</GenerateAssemblyInformationalVersionAttribute>
```

> Если нужен auto-version — делается через CI, а не `*`.

* * *

2\. 📄 Assembly attributes — всё верно, но есть нюансы
------------------------------------------------------

```xml
<Product>SpecSPDS</Product>
<Company>doctorRAZ</Company>
<Authors>Разыграев Андрей</Authors>
```

### Комментарии

*   `<Product>` — **оставить** (ты правильно сделал).
*   `<Company>` — ок.
*   `<Authors>`:
    *   используется в NuGet,
    *   но не в AssemblyInfo.
    *   Это нормально, просто имей в виду.

### Улучшение

Добавь явное разделение:

```xml
<PackageId>SpecSPDS</PackageId>
<PackageAuthors>Разыграев Андрей</PackageAuthors>
```

* * *

3\. 🧾 Copyright / Trademark
----------------------------

```xml
<Trademark>©doctorRaz $(StartYear)-$(CurrentYear)</Trademark>
```

Технически допустимо, но **не совсем по смыслу**.

### Корректнее

```xml
<Copyright>
© Разыграев Андрей $(StartYear)-$(CurrentYear)
</Copyright>
```

`Trademark` обычно либо пустой, либо реальный товарный знак.

* * *

4\. 📁 `Directory.Build.targets` — ты смешал роли
-------------------------------------------------

Сейчас у тебя:

*   **метаданные сборки**
*   **build-логика (Copy)**

в одном файле.

### Каноничное разделение

| Файл | Что в нём |
| --- | --- |
| `Directory.Build.props` | свойства, версии, Product, Company |
| `Directory.Build.targets` | `Target`, `Copy`, `AfterBuild` |

#### Рекомендую

**Перенести всё `<PropertyGroup>` в `Directory.Build.props`**,  
а здесь оставить только:

```xml
<Project>
  <PropertyGroup>
    <SharedConfigDir>$(SolutionDir)\Shared</SharedConfigDir>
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

5\. ⚠️ `$(SolutionDir)` — потенциально опасно
---------------------------------------------

```xml
<SharedConfigDir>$(SolutionDir)\Shared</SharedConfigDir>
```

### Проблема

*   `SolutionDir` **может быть пустым**:
    *   при `dotnet build`,
    *   при CI,
    *   при сборке отдельного проекта.

### Надёжнее

```xml
<SharedConfigDir>$(MSBuildThisFileDirectory)Shared</SharedConfigDir>
```

(если `Shared` лежит рядом с `Directory.Build.*`)

* * *

6\. 🔧 NLog copy — почти идеально
---------------------------------

Что хорошо:

*   `AfterTargets="Build"` — корректно
*   `SkipUnchangedFiles="true"` — правильно
*   `Condition="Exists(...)"` — отлично

### Улучшение (необязательно)

Добавить диагностику:

```xml
<Message Text="Copying NLog config from $(SharedConfigDir)"
         Importance="Low" />
```

* * *

Итоговая оценка
---------------

**Уровень:** выше среднего  
**Критично исправить:**

*   `AssemblyVersion 0.1.*`
*   `SolutionDir`

**Желательно улучшить:**

*   разделить `.props / .targets`
*   включить `GenerateAssemblyInfo`
*   нормализовать versioning

Если хочешь — в следующем шаге могу:

*   собрать **эталонный `Directory.Build.props` под SpecSPDS**,
*   или подогнать это под **nanoCAD plugin lifecycle** (Loader / Adapter).

## Prompt:
<Deterministic>false</Deterministic>
		<AssemblyVersion>0.1.*</AssemblyVersion>
оставляем, по билду вычисляется дата время сборки

проверяй еще раз
<Project>
	<PropertyGroup>

		<!--<DateTime -->
		<StartYear>2014</StartYear>
		<CurrentYear>$([System.DateTime]::Now.Year)</CurrentYear>
				
		<!--<Version />-->
		<Deterministic>false</Deterministic>
		<AssemblyVersion>0.1.*</AssemblyVersion>
		
		<GenerateAssemblyFileVersionAttribute>false</GenerateAssemblyFileVersionAttribute>
		<GenerateAssemblyInformationalVersionAttribute>false</GenerateAssemblyInformationalVersionAttribute>
		<!--<Version />-->

		<!-- Description -->
		<Product>SpecSPDS</Product>
		<Company>doctorRAZ</Company>
		<Authors>Разыграев Андрей</Authors>
		<Description>Спецификация из универсального маркера в nanoCAD 23 и новее</Description>
		<Copyright>© Разыграев Андрей  $(StartYear)-$(CurrentYear)</Copyright>
		<Trademark>©doctorRaz $(StartYear)-$(CurrentYear)</Trademark>
		
		<PackageId>SpecSPDS</PackageId>
		<PackageAuthors>Разыграев Андрей</PackageAuthors>

	</PropertyGroup>
		<!-- Description -->
	
	<PropertyGroup>
		<SharedConfigDir>$(MSBuildThisFileDirectory)\Shared</SharedConfigDir>
	</PropertyGroup>
	<Target Name="CopyNLogConfig" AfterTargets="Build">
		<Copy
		  SourceFiles="$(SharedConfigDir)\NLog.$(Configuration).config"
		  DestinationFiles="$(OutDir)NLog.config"
		  SkipUnchangedFiles="true"
		  Condition="Exists('$(SharedConfigDir)\NLog.$(Configuration).config')" />
	</Target>

</Project>

## Response:
Принял ограничение: **`Deterministic=false` и `AssemblyVersion 0.1.*` оставляем осознанно**. Проверяю конфиг **в этих рамках**, без попыток «переучить».

Ниже — **точечная ревизия**, что хорошо, что стоит подправить, и что можно оставить как есть.

* * *

1\. Версионирование — консистентно (при твоей модели)
-----------------------------------------------------

```xml
<Deterministic>false</Deterministic>
<AssemblyVersion>0.1.*</AssemblyVersion>
<GenerateAssemblyFileVersionAttribute>false</GenerateAssemblyFileVersionAttribute>
<GenerateAssemblyInformationalVersionAttribute>false</GenerateAssemblyInformationalVersionAttribute>
```

### Оценка

✔️ Корректно для:

*   date/time build version,
*   nanoCAD-плагина,
*   диагностики «по DLL».

### Единственный нюанс (не критично)

Если **нигде вручную** не задаётся `FileVersion`, то:

*   Windows Explorer покажет пусто / `0.0.0.0`.

Если это ок — **ничего менять не надо**.

* * *

2\. Assembly / Package metadata — хорошо структурировано
--------------------------------------------------------

```xml
<Product>SpecSPDS</Product>
<Company>doctorRAZ</Company>
<Authors>Разыграев Андрей</Authors>
<PackageId>SpecSPDS</PackageId>
<PackageAuthors>Разыграев Андрей</PackageAuthors>
```

✔️ Разделение корректное:

*   `Product` → Assembly
*   `Package*` → NuGet
*   `Authors` дублируется осознанно — допустимо

Ничего лишнего.

* * *

3\. Copyright / Trademark
-------------------------

```xml
<Copyright>
© Разыграев Андрей  $(StartYear)-$(CurrentYear)
</Copyright>
<Trademark>©doctorRaz $(StartYear)-$(CurrentYear)</Trademark>
```

### Технически

✔️ Валидно  
✔️ Генерируется корректно

### Семантически

*   `Trademark` обычно **не copyright**, но если ты используешь его как «брендовую строку» — допустимо.
*   MSBuild / CLR это никак не ломает.

👉 **Можно оставить как есть**.

* * *

4\. `SharedConfigDir` — теперь правильно
----------------------------------------

```xml
<SharedConfigDir>$(MSBuildThisFileDirectory)\Shared</SharedConfigDir>
```

✔️ Это **правильная замена `SolutionDir`**  
✔️ Работает:

*   в CI
*   в `dotnet build`
*   при сборке одного проекта

* * *

5\. `CopyNLogConfig` — корректный Target
----------------------------------------

```xml
<Target Name="CopyNLogConfig" AfterTargets="Build">
```

✔️ Правильная точка  
✔️ Не мешает incremental build  
✔️ Условие `Exists` — ок

### Микро-улучшение (по желанию)

Добавить `Inputs / Outputs` для MSBuild-оптимизации:

```xml
<Target Name="CopyNLogConfig"
        AfterTargets="Build"
        Inputs="$(SharedConfigDir)\NLog.$(Configuration).config"
        Outputs="$(OutDir)NLog.config">
```

Не обязательно, но «по канону».

* * *

6\. Единственное, что **я бы убрал**
------------------------------------

```xml
<Authors>Разыграев Андрей</Authors>
```

**Только если**:

*   ты **не публикуешь NuGet** из этих проектов,
*   или используешь `PackageAuthors`.

Если NuGet есть → оставить.

* * *

7\. Архитектурно — главный момент
---------------------------------

Сейчас файл **по содержанию** — это `Directory.Build.props`, а не `.targets`.

### Формально:

*   MSBuild это проглотит
*   всё будет работать

### Архитектурно (рекомендация):

*   **свойства** → `.props`
*   **Copy / Target** → `.targets`

Если ты **осознанно держишь всё в `.targets`** — это допустимо, но:

*   нет выигрыша,
*   сложнее сопровождать.

* * *

Итог
----

### ❌ Критичных проблем — **нет**

### ⚠️ Ошибок — **нет**

### ✔️ Конфиг валиден и аккуратен

### Минимальный список действий

*   ничего не делать — **уже нормально**
*   по желанию:
    *   вынести свойства в `.props`,
    *   добавить `Inputs/Outputs` в Target.

Если хочешь — могу:

*   проверить, **как эти атрибуты реально выглядят в собранной DLL**,
*   или увязать это с **NLog layouts** (`${assembly-version}`, `${assembly-product}`) под твою схему версий.

## Prompt:
<Trademark>doctorRaz $(StartYear)-$(CurrentYear)</Trademark>
так лучше?

## Response:
Коротко: **да, так лучше**.

```xml
<Trademark>doctorRaz $(StartYear)-$(CurrentYear)</Trademark>
```

Почему это корректнее
---------------------

*   `Trademark` — **не copyright**, а обозначение бренда / наименования.
*   Убирается символ `©`, который:
    *   семантически относится к `Copyright`,
    *   вводит путаницу в свойствах сборки.
*   Строка теперь читается как:
    *   _торговое обозначение / бренд_,
    *   без юридических заявлений.

Как это будет выглядеть технически
----------------------------------

*   **Assembly Information** → Trademark:  
    `doctorRaz 2014–2026`
*   В логах / диагностике (`${assembly-trademark}`) — чисто и без лишних символов.
*   Никаких побочных эффектов для MSBuild / CLR.

Итоговая рекомендация
---------------------

Оставить именно так:

```xml
<Trademark>doctorRaz $(StartYear)-$(CurrentYear)</Trademark>
```

Если позже появится реальный зарегистрированный знак — туда уже можно будет положить точное юридическое наименование.

## Prompt:
Сейчас файл по содержанию — это Directory.Build.props, а не .targets.
переделай как надо

## Response:
Ниже — **корректное разбиение “как положено по MSBuild”**.  
Без изменения твоей логики версий (`0.1.*`, `Deterministic=false` сохранены).

* * *

1\. `Directory.Build.props` — **только свойства**
-------------------------------------------------

```xml
<Project>

  <PropertyGroup>
    <!-- Date / Time -->
    <StartYear>2014</StartYear>
    <CurrentYear>$([System.DateTime]::Now.Year)</CurrentYear>

    <!-- Versioning (осознанно недетерминированное) -->
    <Deterministic>false</Deterministic>
    <AssemblyVersion>0.1.*</AssemblyVersion>
    <GenerateAssemblyFileVersionAttribute>false</GenerateAssemblyFileVersionAttribute>
    <GenerateAssemblyInformationalVersionAttribute>false</GenerateAssemblyInformationalVersionAttribute>

    <!-- Assembly / Package metadata -->
    <Product>SpecSPDS</Product>
    <Company>doctorRAZ</Company>
    <Authors>Разыграев Андрей</Authors>
    <Description>Спецификация из универсального маркера в nanoCAD 23 и новее</Description>

    <Copyright>
© Разыграев Андрей $(StartYear)-$(CurrentYear)
    </Copyright>

    <Trademark>doctorRaz $(StartYear)-$(CurrentYear)</Trademark>

    <!-- NuGet -->
    <PackageId>SpecSPDS</PackageId>
    <PackageAuthors>Разыграев Андрей</PackageAuthors>
  </PropertyGroup>

</Project>
```

### Почему здесь именно это

*   `.props` загружается **до** проектов
*   предназначен **исключительно для свойств**
*   все проекты гарантированно наследуют метаданные

* * *

2\. `Directory.Build.targets` — **только build-логика**
-------------------------------------------------------

```xml
<Project>

  <PropertyGroup>
    <!-- Общая папка с конфигурацией -->
    <SharedConfigDir>$(MSBuildThisFileDirectory)Shared</SharedConfigDir>
  </PropertyGroup>

  <Target Name="CopyNLogConfig"
          AfterTargets="Build"
          Inputs="$(SharedConfigDir)\NLog.$(Configuration).config"
          Outputs="$(OutDir)NLog.config"
          Condition="Exists('$(SharedConfigDir)\NLog.$(Configuration).config')">

    <Copy
      SourceFiles="$(SharedConfigDir)\NLog.$(Configuration).config"
      DestinationFiles="$(OutDir)NLog.config"
      SkipUnchangedFiles="true" />

  </Target>

</Project>
```

### Почему так

*   `.targets` подключается **после** проектов
*   здесь допустимы:
    *   `Target`
    *   `Copy`
    *   `AfterTargets`
*   `Inputs/Outputs` → корректный incremental build

* * *

3\. Итоговая схема (каноническая)
---------------------------------

```
/Directory.Build.props    ← ЧТО собираем
/Directory.Build.targets  ← КАК собираем
/Shared
   └─ NLog.Debug.config
   └─ NLog.Release.config
```

* * *

4\. Что это даёт тебе конкретно
-------------------------------

*   единые `Product / Version / Trademark` во всех DLL
*   корректную работу:
    *   `dotnet build`
    *   CI
    *   nanoCAD loader / adapter
*   предсказуемое копирование `NLog.config`
*   отсутствие скрытых зависимостей от `SolutionDir`

* * *

Если хочешь, следующим шагом могу:

*   проверить **реальный AssemblyInfo**, который получится на выходе,
*   или связать это с **NLog layout** под твою схему версий (`0.1.* + date`).

## Prompt:
какие еще атрибуты сборки можно добавить?
ты упомянул FileVersion
как его задать?

## Response:
Ниже — **практический перечень атрибутов сборки**, которые имеет смысл рассмотреть, и **как корректно задать `FileVersion`** в твоей текущей схеме (`AssemblyVersion 0.1.*`, недетерминированная сборка).

* * *

1\. Основные атрибуты Assembly (что ещё можно добавить)
-------------------------------------------------------

### 1.1. Версионные

| Атрибут | Где виден | Назначение |
| --- | --- | --- |
| `AssemblyVersion` | CLR / binding | Совместимость |
| `FileVersion` | Explorer, Win API | Версия файла |
| `InformationalVersion` | About, логи | Человеческая версия |

Ты используешь только первый — это допустимо, но **не оптимально для диагностики**.

* * *

### 1.2. Идентификационные

| Атрибут | Назначение |
| --- | --- |
| `Title` | Заголовок DLL |
| `Description` | Описание |
| `Product` | Продукт |
| `Company` | Производитель |
| `Trademark` | Бренд |
| `Copyright` | Авторские права |

* * *

### 1.3. Диагностика / поддержка

| Атрибут | Практическая польза |
| --- | --- |
| `RepositoryUrl` | Ссылка на исходники |
| `RepositoryCommit` | Commit hash |
| `NeutralLanguage` | Ресурсы |
| `Configuration` | Debug / Release |

* * *

### 1.4. COM / interop (если потребуется)

| Атрибут | Когда нужен |
| --- | --- |
| `Guid` | COM |
| `ComVisible` | COM-экспорт |

* * *

2\. Как задать `FileVersion` (твой кейс)
----------------------------------------

### Важно

*   `AssemblyVersion 0.1.*` **НЕ задаёт `FileVersion`** автоматически.
*   Ты **отключил автогенерацию** `AssemblyFileVersion`.

👉 Значит, если не задать вручную — его **не будет**.

* * *

### Вариант 1. Статический `FileVersion` (рекомендую минимум)

```xml
<FileVersion>0.1.0.0</FileVersion>
```

✔️ Explorer показывает версию  
✔️ Не влияет на binding  
✔️ Без побочных эффектов

* * *

### Вариант 2. `FileVersion` с датой (в рамках MSBuild)

Пример: `0.1.YYMM.DDHH`

```xml
<PropertyGroup>
  <BuildDate>$([System.DateTime]::Now.ToString("yyMM"))</BuildDate>
  <BuildTime>$([System.DateTime]::Now.ToString("ddHH"))</BuildTime>

  <FileVersion>0.1.$(BuildDate).$(BuildTime)</FileVersion>
</PropertyGroup>
```

✔️ Читаемо  
✔️ Совпадает с твоей моделью сборки  
⚠️ Максимум — `65535` на каждый сегмент

* * *

### Вариант 3. Человеческая версия через `InformationalVersion`

```xml
<InformationalVersion>
0.1 build $(CurrentYear)-$([System.DateTime]::Now.ToString("MMdd-HHmm"))
</InformationalVersion>
```

Отлично для:

*   логов,
*   окна About,
*   crash-репортов.

* * *

3\. Рекомендуемый набор **для твоего проекта**
----------------------------------------------

Минимум, без избыточности:

```xml
<AssemblyVersion>0.1.*</AssemblyVersion>
<FileVersion>0.1.0.0</FileVersion>
<InformationalVersion>
0.1 build $([System.DateTime]::Now.ToString("yyyy-MM-dd HH:mm"))
</InformationalVersion>

<Title>SpecSPDS</Title>
<NeutralLanguage>ru-RU</NeutralLanguage>
<RepositoryUrl>https://github.com/doctorRaz/SpecSPDS</RepositoryUrl>
```

* * *

4\. Что **не стоит** добавлять
------------------------------

*   `AssemblyDelaySign`
*   `AssemblyKeyFile`
*   `CLSCompliant`
*   `ComVisible`

Пока нет явной необходимости — только усложняют.

* * *

5\. Краткое правило
-------------------

*   **`AssemblyVersion`** — для CLR
*   **`FileVersion`** — для Windows
*   **`InformationalVersion`** — для человека

Если хочешь — могу:

*   подобрать **формулу версий ровно под nanoCAD плагины**,
*   или показать, как эти значения красиво вывести в **NLog**.

## Prompt:
d rfrjq ghjuhfvvt vj;yj ghjcvjnhtnm dct fnhb,ens c,jhrb&

## Response:
Понял. Это вопрос: **«в какой программе можно посмотреть все атрибуты сборки?»**

Ниже — **практический список**, от базовых к профессиональным.

* * *

1\. **ILSpy** (рекомендую)
--------------------------

**Лучший вариант для .NET / плагинов**

Что показывает:

*   все `AssemblyAttribute`
*   `AssemblyVersion / FileVersion / InformationalVersion`
*   `Product / Company / Trademark`
*   сгенерированный `AssemblyInfo`
*   ресурсы, ссылки, зависимости

Как смотреть:

*   открыть DLL
*   **Assembly → Properties**
*   или файл `Properties → AssemblyInfo.cs` (decompiled)

Почему хорош:

*   бесплатно
*   понимает SDK-style проекты
*   показывает **реальные** атрибуты, а не проектные ожидания

* * *

2\. **dnSpyEx**
---------------

Аналог ILSpy, если нужен:

*   более низкоуровневый разбор
*   атрибуты + IL

Для просмотра атрибутов — избыточен, но рабочий.

* * *

3\. **Visual Studio**
---------------------

### Через свойства файла

*   ПКМ по DLL → **Properties**
*   вкладка **Details**

Показывает:

*   `FileVersion`
*   `Product`
*   `Company`
*   `Copyright`

⚠️ **НЕ показывает**:

*   `InformationalVersion`
*   все кастомные атрибуты

* * *

4\. **PowerShell** (быстро и точно)
-----------------------------------

```powershell
[System.Reflection.Assembly]::LoadFrom("SpecSPDS.Core.dll").GetCustomAttributes($false)
```

Или точечно:

```powershell
(Get-Item SpecSPDS.Core.dll).VersionInfo
```

Хорошо для:

*   автоматической проверки сборок
*   CI

* * *

5\. **dumpbin / sigcheck** (редко нужно)
----------------------------------------

*   `dumpbin /headers`
*   Sysinternals `sigcheck`

Используются в основном для:

*   нативных DLL
*   подписей

Для .NET — обычно не нужно.

* * *

6\. Что **лучше всего для тебя**
--------------------------------

Для твоего кейса (SDK-style, nanoCAD, NLog, version `0.1.*`):

| Задача | Инструмент |
| --- | --- |
| Полный список атрибутов | **ILSpy** |
| Проверка FileVersion | Explorer / PowerShell |
| Проверка после билда | PowerShell |
| Отладка генерации | ILSpy |

* * *

Мини-чеклист после билда
------------------------

В ILSpy ты должен видеть:

*   `[assembly: AssemblyVersion("0.1.x.x")]`
*   `[assembly: AssemblyFileVersion("…")]` (если задал)
*   `[assembly: AssemblyProduct("SpecSPDS")]`
*   `[assembly: AssemblyTrademark("doctorRaz …")]`

Если хочешь — следующим шагом можем **сверить ожидаемые атрибуты с тем, что реально попадает в DLL**.

## Prompt:
в Directory.Build.props
<Title>SpecSPDS</Title>
в сборке
[assembly: AssemblyTitle("SpecSPDS.nCad.23.0")]
??

## Response:
Короткий ответ:  
**Это нормально и ожидаемо.**  
`<Title>` из `Directory.Build.props` **не гарантирует** итоговый `AssemblyTitle`.

Теперь разберём точно — почему так происходит и как это контролировать.

* * *

Почему `<Title>` не совпадает с `AssemblyTitle`
===============================================

1\. В SDK-проектах `AssemblyTitle` генерируется автоматически
-------------------------------------------------------------

В `SDK-style` `.csproj` действует правило:

> Если `Title` не задан явно → используется `AssemblyName`.

А `AssemblyName` по умолчанию = имя проекта.

### Пример

```
SpecSPDS.NCad.23.0.csproj
```

⇒

```csharp
[assembly: AssemblyTitle("SpecSPDS.NCad.23.0")]
```

* * *

2\. Почему твой `<Title>` игнорируется
--------------------------------------

Это происходит, если:

### Возможные причины

| Причина | Типичная |
| --- | --- |
| Проект явно задаёт `<AssemblyTitle>` | часто |
| Проект отключил `GenerateAssemblyInfo` | иногда |
| `AssemblyInfo.cs` существует вручную | очень часто |
| `<Title>` переопределён ниже по приоритету | возможно |

* * *

Проверка №1 — есть ли `AssemblyInfo.cs`
=======================================

Если в проекте есть файл:

```
Properties/AssemblyInfo.cs
```

с содержимым:

```csharp
[assembly: AssemblyTitle("SpecSPDS.nCad.23.0")]
```

👉 Он **всегда победит** MSBuild-генерацию.

* * *

Проверка №2 — задан ли `AssemblyTitle` в `.csproj`
==================================================

```xml
<PropertyGroup>
  <AssemblyTitle>SpecSPDS.nCad.23.0</AssemblyTitle>
</PropertyGroup>
```

👉 Он переопределит `Directory.Build.props`.

* * *

Проверка №3 — приоритет MSBuild
===============================

Реальный порядок переопределения
--------------------------------

```
Directory.Build.props
↓
.csproj
↓
Directory.Build.targets
↓
AssemblyInfo.cs
```

👉 Последний выигрывает.

* * *

Как сделать, чтобы `<Title>` работал глобально
==============================================

Вариант A — принудительно задать `AssemblyTitle`
------------------------------------------------

В `Directory.Build.props`:

```xml
<AssemblyTitle>SpecSPDS</AssemblyTitle>
```

⚠️ А не `<Title>`.

### Почему

| Свойство | Назначение |
| --- | --- |
| `Title` | NuGet metadata |
| `AssemblyTitle` | Assembly attribute |

* * *

Вариант B — вычислять автоматически
-----------------------------------

Например:

```xml
<AssemblyTitle>$(AssemblyName)</AssemblyTitle>
```

или:

```xml
<AssemblyTitle>SpecSPDS ($(AssemblyName))</AssemblyTitle>
```

* * *

Почему `<Title>` вообще существует
==================================

### Разница

| Свойство | Используется для |
| --- | --- |
| `Title` | NuGet |
| `AssemblyTitle` | CLR attribute |

Это часто путают.

* * *

Рекомендуемая схема для твоего проекта
======================================

В `Directory.Build.props`:

```xml
<Product>SpecSPDS</Product>
<AssemblyTitle>SpecSPDS</AssemblyTitle>
```

А в отдельных проектах при необходимости:

```xml
<AssemblyTitle>SpecSPDS.nCad.23.0</AssemblyTitle>
```

* * *

Итог
====

Ответ на твой вопрос
--------------------

> Почему `<Title>` не влияет?

Потому что:

✔ `<Title>` ≠ `AssemblyTitle`  
✔ `AssemblyName` по умолчанию подставляется автоматически  
✔ приоритет переопределения выше

* * *

Если хочешь, могу помочь глубже
===============================

Напиши:

1.  Есть ли `AssemblyInfo.cs` в проекте?
2.  Есть ли `<AssemblyTitle>` в `.csproj`?
3.  Используешь ли `<GenerateAssemblyInfo>true/false>`?

Тогда скажу точно, где именно переопределяется значение.

1/2



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)