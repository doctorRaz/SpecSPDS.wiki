# Проблемы с Directory.Build.props

**User:** dRz  
**Created:** 1/19/2026 11:52:32  
**Updated:** 1/19/2026 11:53:07  
**Exported:** 1/19/2026 21:24:28  
**Link:** [https://chatgpt.com/c/696df0af-1d8c-832f-91a5-2e5e5da73a5b](https://chatgpt.com/c/696df0af-1d8c-832f-91a5-2e5e5da73a5b)  

## Prompt:
Directory.build.props ломает обновление nuget

## Response:
Коротко: **`Directory.Build.props` часто ломает обновление NuGet из-за свойств, которые влияют на `restore` глобально**. Ниже — систематизировано, без «магии».

* * *

Типовые причины, почему `Directory.Build.props` ломает NuGet restore/update
---------------------------------------------------------------------------

### 1\. Переопределение путей вывода

Самая частая причина.

```xml
<BaseOutputPath>..\bin.NET\</BaseOutputPath>
<BaseIntermediateOutputPath>..\obj.NET\</BaseIntermediateOutputPath>
```

**Почему ломает:**

*   NuGet использует `obj` для:
    *   `project.assets.json`
    *   lock-файлов
    *   временных restore-артефактов
*   Общий `obj` на несколько проектов ⇒ конфликты
*   Restore может:
    *   падать
    *   «не видеть» обновления
    *   писать пакеты не в тот TFM

**Симптомы:**

*   Пакеты «обновляются», но версии не меняются
*   Ошибки вида:
    ```
    Assets file ... doesn't have a target for 'netX'
    ```
*   Restore проходит, но build нет

**Правильно:**

```xml
<BaseOutputPath>$(MSBuildThisFileDirectory)bin\</BaseOutputPath>
<BaseIntermediateOutputPath>$(MSBuildThisFileDirectory)obj\</BaseIntermediateOutputPath>
```

или **НЕ трогать вообще** в `Directory.Build.props`.

* * *

### 2\. Жёстко заданный `TargetFramework`

Если в `Directory.Build.props` есть:

```xml
<TargetFramework>net6.0-windows</TargetFramework>
```

**Почему плохо:**

*   NuGet restore вычисляет зависимости по TFM
*   Проекты с другим TFM:
    *   получают неправильный restore
    *   игнорируют свои `.csproj` настройки

**Правило:**

*   `TargetFramework` / `TargetFrameworks`  
    ❌ **Никогда** в `Directory.Build.props`
*   Только в `.csproj`

* * *

### 3\. Версии пакетов не там

Если версии пакетов задаются так:

```xml
<ItemGroup>
  <PackageReference Include="NLog" Version="5.2.0" />
</ItemGroup>
```

в `Directory.Build.props`

**Проблемы:**

*   Rider / VS не могут корректно обновить
*   Версии «возвращаются назад»
*   Central Package Management не работает

**Правильно (современно):**

`Directory.Packages.props`

```xml
<Project>
  <ItemGroup>
    <PackageVersion Include="NLog" Version="5.2.0" />
  </ItemGroup>
</Project>
```

А в проектах:

```xml
<PackageReference Include="NLog" />
```

* * *

### 4\. `RestoreSources` / `RestorePackagesPath`

Если есть:

```xml
<RestoreSources>...</RestoreSources>
<RestorePackagesPath>...</RestorePackagesPath>
```

**Почему ломает обновление:**

*   NuGet UI ожидает стандартный global-packages
*   Пакеты скачиваются, но IDE их «не видит»
*   Обновление есть, но версия не применяется

**Рекомендация:**

*   Не задавать в `Directory.Build.props`
*   Если нужно — только в `NuGet.config`

* * *

### 5\. Условий (`Condition`) нет или они слишком общие

Пример плохого кода:

```xml
<Deterministic>false</Deterministic>
<AssemblyVersion>1.1.*</AssemblyVersion>
```

**Почему влияет на NuGet:**

*   Меняется identity сборки
*   IDE считает проект «грязным»
*   Restore/Update может не фиксироваться

**Лучше:**

```xml
<PropertyGroup Condition="'$(IsPackable)' == 'true'">
  ...
</PropertyGroup>
```

* * *

Минимально безопасный `Directory.Build.props`
---------------------------------------------

```xml
<Project>
  <PropertyGroup>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>

    <Company>doctorRAZ</Company>
    <Product>SpecSPDS</Product>

    <Deterministic>false</Deterministic>
  </PropertyGroup>
</Project>
```

**Без:**

*   TargetFramework
*   BaseOutputPath
*   PackageReference
*   Restore\*

* * *

Как быстро диагностировать
--------------------------

1.  Удали `bin/` и `obj/` **везде**
2.  Выполни:
    ```bash
    dotnet restore --force-evaluate
    ```
3.  Временно переименуй:
    ```
    Directory.Build.props → _Directory.Build.props
    ```
4.  Если NuGet «ожил» — проблема точно там

* * *

Резюме (жёстко)
---------------

*   `Directory.Build.props` — **только общие метаданные**
*   Пути, TFM, NuGet — **нет**
*   Версии пакетов — **Directory.Packages.props**
*   Общий `obj` — **зло**

Если хочешь — можешь **скинуть свой `Directory.Build.props`**, разберу построчно и укажу, что именно ломает restore в твоей конфигурации.



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)