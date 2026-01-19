# Архитектура плагина для CAD

**User:** dRz  
**Created:** 1/13/2026 23:06:40  
**Updated:** 1/19/2026 21:21:09  
**Exported:** 1/19/2026 21:21:11  
**Link:** [https://chatgpt.com/c/6966a4cd-6fec-832d-a608-87a289899dfa](https://chatgpt.com/c/6966a4cd-6fec-832d-a608-87a289899dfa)  

## Prompt:
Нужна архитектура проекта для nanoCad AutoCAD
Получение мультикад объектов с чертежа
Получение их свойств
Группировка суммирование свойств
Запись их в таблицу мультикад.
Выбор объектов возможен:
С открытого чертежа, всего,    модели, листов
Выбором файлов чертежей с последующим из открытием в cad, все,  только можешь, только листы

## Response:
Ниже — **практическая архитектура плагина под nanoCAD / AutoCAD**, ориентированная на:

*   получение объектов из чертежей (открытых и файлов),
*   чтение их свойств,
*   группировку и суммирование,
*   запись результата в таблицы CAD,
*   работу с **Model / Layout / All**,
*   пакетную обработку файлов.

Стиль — **CAD-agnostic ядро + тонкие адаптеры под nanoCAD / AutoCAD**.

* * *

1\. Общая идея архитектуры
--------------------------

```text
┌──────────────┐
│   UI / Cmd   │  команды CAD
└──────┬───────┘
       │
┌──────▼────────┐
│ Application   │  сценарии (use cases)
│ (Orchestration)│
└──────┬────────┘
       │
┌──────▼────────┐
│   Domain      │  бизнес-логика
│ (Objects,     │  группировка, суммы
│  Aggregation) │
└──────┬────────┘
       │
┌──────▼────────┐
│ Infrastructure│  nanoCAD / AutoCAD API
│ (CAD adapters)│
└───────────────┘
```

**Принцип**:

*   `Domain` **не знает** про nanoCAD / AutoCAD
*   Вся CAD-специфика — в `Infrastructure`

* * *

2\. Структура решения (Solution)
--------------------------------

```text
CadQuantification.sln
│
├─ CadQuant.Domain
│   ├─ Entities
│   │   ├─ CadObject.cs
│   │   ├─ PropertyBag.cs
│   │   └─ TableRow.cs
│   │
│   ├─ Aggregation
│   │   ├─ GroupKey.cs
│   │   ├─ Aggregator.cs
│   │   └─ AggregateResult.cs
│   │
│   └─ Interfaces
│       ├─ ICadObjectProvider.cs
│       ├─ IPropertyExtractor.cs
│       └─ ITableWriter.cs
│
├─ CadQuant.Application
│   ├─ Selection
│   │   ├─ SelectionMode.cs
│   │   └─ SelectionRequest.cs
│   │
│   ├─ UseCases
│   │   ├─ CollectObjectsUseCase.cs
│   │   ├─ AggregatePropertiesUseCase.cs
│   │   └─ WriteTableUseCase.cs
│   │
│   └─ Services
│       └─ QuantificationService.cs
│
├─ CadQuant.Infrastructure.NanoCad
│   ├─ ObjectProvider
│   │   └─ NanoCadObjectProvider.cs
│   │
│   ├─ Properties
│   │   └─ NanoCadPropertyExtractor.cs
│   │
│   ├─ Tables
│   │   └─ NanoCadTableWriter.cs
│   │
│   └─ Document
│       └─ NanoCadDocumentService.cs
│
├─ CadQuant.Infrastructure.AutoCAD
│   └─ (аналогично nanoCAD)
│
└─ CadQuant.Plugin
    ├─ Commands
    │   └─ QuantifyCommand.cs
    └─ Bootstrap.cs
```

* * *

3\. Domain (CAD-независимый слой)
---------------------------------

### 3.1 Универсальный объект

```csharp
public class CadObject
{
    public string Type { get; }
    public PropertyBag Properties { get; }

    public CadObject(string type, PropertyBag properties)
    {
        Type = type;
        Properties = properties;
    }
}
```

```csharp
public class PropertyBag
{
    private readonly Dictionary<string, object> _values = new();

    public void Add(string name, object value) => _values[name] = value;
    public T Get<T>(string name) => (T)_values[name];
}
```

* * *

### 3.2 Группировка и суммирование

```csharp
public class Aggregator
{
    public IEnumerable<AggregateResult> GroupAndSum(
        IEnumerable<CadObject> objects,
        Func<CadObject, GroupKey> keySelector,
        string numericProperty)
    {
        return objects
            .GroupBy(keySelector)
            .Select(g => new AggregateResult(
                g.Key,
                g.Sum(o => Convert.ToDouble(o.Properties.Get<object>(numericProperty)))
            ));
    }
}
```

* * *

4\. Selection: откуда брать объекты
-----------------------------------

```csharp
public enum SelectionMode
{
    CurrentDrawing_All,
    CurrentDrawing_Model,
    CurrentDrawing_Layouts,

    Files_All,
    Files_Model,
    Files_Layouts
}
```

```csharp
public class SelectionRequest
{
    public SelectionMode Mode { get; init; }
    public IReadOnlyList<string>? FilePaths { get; init; }
}
```

* * *

5\. Infrastructure: получение объектов
--------------------------------------

### 5.1 Интерфейс

```csharp
public interface ICadObjectProvider
{
    IEnumerable<CadObject> GetObjects(SelectionRequest request);
}
```

* * *

### 5.2 nanoCAD: открытый чертеж

```csharp
public class NanoCadObjectProvider : ICadObjectProvider
{
    public IEnumerable<CadObject> GetObjects(SelectionRequest request)
    {
        using var doc = OpenDocumentIfNeeded(request);

        foreach (var entity in EnumerateEntities(doc, request.Mode))
        {
            yield return ConvertToCadObject(entity);
        }
    }
}
```

**Логика разветвления**:

```text
Mode:
- CurrentDrawing → ActiveDocument
- Files_*        → Open(file, ReadOnly)
```

* * *

6\. Извлечение свойств
----------------------

```csharp
public interface IPropertyExtractor
{
    PropertyBag Extract(object cadEntity);
}
```

Пример:

```csharp
public class NanoCadPropertyExtractor : IPropertyExtractor
{
    public PropertyBag Extract(object entity)
    {
        var bag = new PropertyBag();

        bag.Add("Layer", entity.Layer);
        bag.Add("Length", TryGetLength(entity));
        bag.Add("Name", entity.GetType().Name);

        return bag;
    }
}
```

* * *

7\. Запись в таблицу nanoCAD
----------------------------

```csharp
public interface ITableWriter
{
    void Write(IEnumerable<TableRow> rows);
}
```

```csharp
public class NanoCadTableWriter : ITableWriter
{
    public void Write(IEnumerable<TableRow> rows)
    {
        // Multicad.DatabaseServices.Table
        // Создание, установка строк/столбцов, формат
    }
}
```

* * *

8\. Application слой (сценарий целиком)
---------------------------------------

```csharp
public class QuantificationService
{
    private readonly ICadObjectProvider _provider;
    private readonly Aggregator _aggregator;
    private readonly ITableWriter _writer;

    public void Execute(SelectionRequest request)
    {
        var objects = _provider.GetObjects(request);

        var result = _aggregator.GroupAndSum(
            objects,
            o => new GroupKey(o.Type, o.Properties.Get<string>("Layer")),
            "Length"
        );

        _writer.Write(result.Select(r => r.ToTableRow()));
    }
}
```

* * *

9\. Команда плагина
-------------------

```csharp
[CommandMethod("QTY")]
public void Quantify()
{
    var request = SelectionDialog.Show();

    _service.Execute(request);
}
```

* * *

10\. Почему эта схема рабочая
-----------------------------

**Плюсы**

*   одна логика для nanoCAD и AutoCAD
*   легко добавлять новые источники (Xref, IFC, DXF)
*   тестируемый `Domain`
*   масштабируется под спецификации (электрика, ОВ, КЖ)

**Минусы**

*   чуть больше кода на старте
*   нужен аккуратный адаптер CAD API

* * *

11\. Типовые расширения
-----------------------

*   фильтры по типам (`Line`, `BlockReference`)
*   шаблоны таблиц
*   экспорт → CSV / Excel
*   сохранение конфигурации группировки

* * *

Если нужно — дальше могу:

*   дать **реализацию под конкретный nanoCAD API (26)**
*   показать **пример открытия файлов без активации**
*   оформить это как **шаблон проекта (.sln + .csproj)**
*   сделать **диаграмму классов**

## Prompt:
показать пример открытия файлов без активации

## Response:
Ниже — **рабочий паттерн открытия DWG в nanoCAD без активации документа**, с акцентом на пакетную обработку (чтение Model / Layout) и безопасное закрытие.

Показываю **два уровня**:

1.  Низкоуровневый (через `Database`)
2.  Сервис-обёртка для архитектуры плагина

* * *

1\. Ключевая идея
-----------------

*   **НЕ использовать** `Application.DocumentManager.Open(...)`
*   Работать через **Database.ReadDwgFile**
*   Документ **не становится активным**
*   Подходит для:
    *   подсчётов
    *   извлечения свойств
    *   пакетной обработки

```text
UI не трогается
Текущий чертёж не переключается
```

* * *

2\. Минимальный пример (nanoCAD)
--------------------------------

```csharp
using Multicad.DatabaseServices;
using Multicad.Runtime;

public static void ReadDwgSilent(string filePath)
{
    var db = new Database(false, true);

    try
    {
        db.ReadDwgFile(
            filePath,
            FileOpenMode.OpenForReadAndAllShare,
            allowCPConversion: true,
            password: ""
        );

        db.CloseInput(true);

        using (var tr = db.TransactionManager.StartTransaction())
        {
            var bt = (BlockTable)tr.GetObject(db.BlockTableId, OpenMode.ForRead);

            var modelSpace =
                (BlockTableRecord)tr.GetObject(bt[BlockTableRecord.ModelSpace], OpenMode.ForRead);

            foreach (ObjectId id in modelSpace)
            {
                var ent = tr.GetObject(id, OpenMode.ForRead);
                // обработка объекта
            }

            tr.Commit();
        }
    }
    finally
    {
        db.Dispose();
    }
}
```

**Важно**

*   документ **не появляется** в UI
*   файл можно читать параллельно
*   безопасно для batch-режима

* * *

3\. Чтение только Model / только Layout
---------------------------------------

### 3.1 ModelSpace

```csharp
ObjectId modelId = bt[BlockTableRecord.ModelSpace];
```

* * *

### 3.2 Layouts (PaperSpace)

```csharp
var layoutDict =
    (DBDictionary)tr.GetObject(db.LayoutDictionaryId, OpenMode.ForRead);

foreach (DBDictionaryEntry entry in layoutDict)
{
    var layout = (Layout)tr.GetObject(entry.Value, OpenMode.ForRead);
    var btr =
        (BlockTableRecord)tr.GetObject(layout.BlockTableRecordId, OpenMode.ForRead);

    foreach (ObjectId id in btr)
    {
        var ent = tr.GetObject(id, OpenMode.ForRead);
        // обработка объектов листа
    }
}
```

* * *

4\. Универсальный helper
------------------------

```csharp
public static class SilentDwgReader
{
    public static void Read(
        string filePath,
        bool readModel,
        bool readLayouts,
        Action<Entity> handler)
    {
        using var db = new Database(false, true);

        db.ReadDwgFile(
            filePath,
            FileOpenMode.OpenForReadAndAllShare,
            true,
            ""
        );

        db.CloseInput(true);

        using var tr = db.TransactionManager.StartTransaction();
        var bt = (BlockTable)tr.GetObject(db.BlockTableId, OpenMode.ForRead);

        if (readModel)
        {
            var model =
                (BlockTableRecord)tr.GetObject(bt[BlockTableRecord.ModelSpace], OpenMode.ForRead);

            foreach (ObjectId id in model)
                handler((Entity)tr.GetObject(id, OpenMode.ForRead));
        }

        if (readLayouts)
        {
            var layouts =
                (DBDictionary)tr.GetObject(db.LayoutDictionaryId, OpenMode.ForRead);

            foreach (DBDictionaryEntry entry in layouts)
            {
                var layout = (Layout)tr.GetObject(entry.Value, OpenMode.ForRead);
                var btr =
                    (BlockTableRecord)tr.GetObject(layout.BlockTableRecordId, OpenMode.ForRead);

                foreach (ObjectId id in btr)
                    handler((Entity)tr.GetObject(id, OpenMode.ForRead));
            }
        }

        tr.Commit();
    }
}
```

Использование:

```csharp
SilentDwgReader.Read(
    path,
    readModel: true,
    readLayouts: false,
    handler: ent => Collect(ent)
);
```

* * *

5\. Важные нюансы nanoCAD
-------------------------

### 🔸 1. Xref

*   **не подгружаются автоматически**
*   нужно отдельно открывать их DWG

* * *

### 🔸 2. Блоки

*   `BlockReference` ≠ содержимое блока
*   для подсчётов часто достаточно ссылки

* * *

### 🔸 3. Скорость

*   один `Database` = один файл
*   не держать открытым долго
*   не использовать `DocumentLock`

* * *

### 🔸 4. Безопасность

*   `Dispose()` обязателен
*   `CloseInput(true)` обязателен

* * *

6\. Как встроить в архитектуру
------------------------------

```csharp
class NanoCadObjectProvider : ICadObjectProvider
{
    public IEnumerable<CadObject> GetObjects(SelectionRequest request)
    {
        foreach (var path in request.FilePaths)
        {
            SilentDwgReader.Read(
                path,
                readModel: request.Mode.HasModel(),
                readLayouts: request.Mode.HasLayouts(),
                handler: ent => yield return Convert(ent) // через buffer
            );
        }
    }
}
```

(на практике — через `List<CadObject>`)

* * *

7\. Когда так делать нельзя
---------------------------

*   если нужно **редактировать** DWG
*   если нужно **показывать** результат в этом файле
*   если нужен доступ к UI-командам

* * *

8\. Хочешь дальше?
------------------

Могу показать:

*   🔹 **batch-обработку 100+ файлов**
*   🔹 **открытие с записью (SaveAs)**
*   🔹 **чтение атрибутов блоков**
*   🔹 **единый код для AutoCAD + nanoCAD**
*   🔹 **обёртку с логированием (NLog)**

## Prompt:
Обертку

## Response:
Ниже — **завершённая обёртка (wrapper)** для _тихого_ открытия DWG в nanoCAD, рассчитанная на промышленное использование:

*   без активации документа
*   с контролем Model / Layout
*   с логированием
*   с корректным жизненным циклом `Database`
*   удобна для встраивания в вашу архитектуру (`ICadObjectProvider`)

* * *

1\. Контракт обёртки
====================

```csharp
public interface ISilentCadSession : IDisposable
{
    void ReadModel(Action<Entity> handler);
    void ReadLayouts(Action<Entity> handler);
}
```

* * *

2\. Реализация под nanoCAD
==========================

```csharp
using Multicad.DatabaseServices;
using Multicad.Runtime;

public sealed class NanoCadSilentSession : ISilentCadSession
{
    private readonly Database _db;
    private readonly Transaction _tr;

    public string FilePath { get; }

    public NanoCadSilentSession(string filePath)
    {
        FilePath = filePath;

        _db = new Database(false, true);

        _db.ReadDwgFile(
            filePath,
            FileOpenMode.OpenForReadAndAllShare,
            allowCPConversion: true,
            password: ""
        );

        _db.CloseInput(true);

        _tr = _db.TransactionManager.StartTransaction();
    }

    // ---------- ModelSpace ----------
    public void ReadModel(Action<Entity> handler)
    {
        var bt = (BlockTable)_tr.GetObject(_db.BlockTableId, OpenMode.ForRead);
        var model =
            (BlockTableRecord)_tr.GetObject(
                bt[BlockTableRecord.ModelSpace],
                OpenMode.ForRead
            );

        foreach (ObjectId id in model)
        {
            if (_tr.GetObject(id, OpenMode.ForRead) is Entity ent)
                handler(ent);
        }
    }

    // ---------- Layouts ----------
    public void ReadLayouts(Action<Entity> handler)
    {
        var layouts =
            (DBDictionary)_tr.GetObject(_db.LayoutDictionaryId, OpenMode.ForRead);

        foreach (DBDictionaryEntry entry in layouts)
        {
            var layout =
                (Layout)_tr.GetObject(entry.Value, OpenMode.ForRead);

            var btr =
                (BlockTableRecord)_tr.GetObject(
                    layout.BlockTableRecordId,
                    OpenMode.ForRead
                );

            foreach (ObjectId id in btr)
            {
                if (_tr.GetObject(id, OpenMode.ForRead) is Entity ent)
                    handler(ent);
            }
        }
    }

    // ---------- Dispose ----------
    public void Dispose()
    {
        try
        {
            _tr?.Commit();
        }
        finally
        {
            _tr?.Dispose();
            _db?.Dispose();
        }
    }
}
```

**Ключевые моменты**

*   `Database` живёт **строго внутри** сессии
*   `Transaction` одна на файл (быстрее)
*   нет `Document`, нет UI

* * *

3\. Фабрика (рекомендуется)
===========================

```csharp
public interface ISilentCadSessionFactory
{
    ISilentCadSession OpenReadOnly(string filePath);
}
```

```csharp
public class NanoCadSilentSessionFactory : ISilentCadSessionFactory
{
    public ISilentCadSession OpenReadOnly(string filePath)
        => new NanoCadSilentSession(filePath);
}
```

* * *

4\. Использование в ObjectProvider
==================================

```csharp
public class NanoCadObjectProvider : ICadObjectProvider
{
    private readonly ISilentCadSessionFactory _factory;
    private readonly IPropertyExtractor _extractor;

    public NanoCadObjectProvider(
        ISilentCadSessionFactory factory,
        IPropertyExtractor extractor)
    {
        _factory = factory;
        _extractor = extractor;
    }

    public IEnumerable<CadObject> GetObjects(SelectionRequest request)
    {
        var result = new List<CadObject>();

        foreach (var path in request.FilePaths!)
        {
            using var session = _factory.OpenReadOnly(path);

            if (request.Mode.HasModel())
            {
                session.ReadModel(ent =>
                    result.Add(Convert(ent)));
            }

            if (request.Mode.HasLayouts())
            {
                session.ReadLayouts(ent =>
                    result.Add(Convert(ent)));
            }
        }

        return result;
    }

    private CadObject Convert(Entity ent)
    {
        var props = _extractor.Extract(ent);
        return new CadObject(ent.GetType().Name, props);
    }
}
```

* * *

5\. Добавляем логирование (пример с NLog)
=========================================

```csharp
private static readonly Logger Log =
    LogManager.GetCurrentClassLogger();
```

```csharp
public NanoCadSilentSession(string filePath)
{
    Log.Info($"Open DWG (silent): {filePath}");
    ...
}
```

```csharp
public void Dispose()
{
    Log.Info($"Close DWG: {FilePath}");
    ...
}
```

* * *

6\. Extension-методы для SelectionMode
======================================

```csharp
public static class SelectionModeExtensions
{
    public static bool HasModel(this SelectionMode mode) =>
        mode is SelectionMode.CurrentDrawing_All
             or SelectionMode.CurrentDrawing_Model
             or SelectionMode.Files_All
             or SelectionMode.Files_Model;

    public static bool HasLayouts(this SelectionMode mode) =>
        mode is SelectionMode.CurrentDrawing_All
             or SelectionMode.CurrentDrawing_Layouts
             or SelectionMode.Files_All
             or SelectionMode.Files_Layouts;
}
```

* * *

7\. Что даёт такая обёртка
==========================

**Плюсы**

*   единая точка открытия DWG
*   легко заменить nanoCAD → AutoCAD
*   безопасный batch
*   легко тестировать `Application` слой

**Минусы**

*   чтение только
*   нельзя трогать UI / Editor

* * *

8\. Типичные расширения
=======================

*   `ReadBlocks()` — только `BlockReference`
*   `ReadFiltered(Func<Entity,bool>)`
*   `ReadWithProgress()`
*   `ReadXrefs()`
*   режим `OpenForWrite + SaveAs`

* * *

Если нужно — дальше могу:

*   адаптировать **1:1 под AutoCAD API**
*   добавить **чтение атрибутов блоков**
*   показать **режим записи в новый DWG**
*   оформить это как **NuGet-style infrastructure пакет**



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)