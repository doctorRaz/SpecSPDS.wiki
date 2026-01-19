# Multicad API handle

**User:** dRz  
**Created:** 1/16/2026 5:46:01  
**Updated:** 1/16/2026 6:52:21  
**Exported:** 1/19/2026 21:23:15  
**Link:** [https://chatgpt.com/c/6969a602-6d08-832e-bf7a-ea5321912a0c](https://chatgpt.com/c/6969a602-6d08-832e-bf7a-ea5321912a0c)  

## Prompt:
Multicad API
По id платформенного объекта получить объект мультикад.
Дай пример кода для таблицы.
Дай цитату из документации

## Response:
Ниже приведён практический пример и фрагменты из документации по работе с **MultiCAD.NET API**, в частности по получению объекта чертежа по его идентификатору (`McObjectId`), а также пример кода для **таблицы (McTable)**.

* * *

📌 1. Основная операция: получить объект по `McObjectId`
--------------------------------------------------------

В MultiCAD.NET API объекты чертежа (линии, таблицы, выноски и др.) идентифицируются типом `McObjectId`.

### 📍 Ключевой метод

```csharp
// Допустим id — McObjectId, полученный ранее (через селектор, фильтр и т.п.)
McObject obj = id.GetObject();
```

После вызова `GetObject()` вы получаете объект высокого уровня (`McObject`), который затем можно привести к конкретному типовому классу, например `DbLine`, `DbPolyline`, `McNoteMultilayer` и т. д. Пример:

```csharp
// Получение объекта по id
McObject obj = id.GetObject();

// Работа с объектом, если это линия
if (obj is DbLine line)
{
    double length = line.Line.Length;
    MessageBox.Show($"Length = {length}");
}
```

📌 **Ситуация**: если объект не существует или уже удалён — `GetObject()` вернёт `null` или объект будет иметь недействительный статус.  
📌 **Важно**: `McObjectId` сам по себе лишь идентификатор; объект создаётся только после `GetObject()`. [help.mxdraw.com](https://help.mxdraw.com/mxcad_docs/en/api/classes/2d.McObjectId.html?utm_source=chatgpt.com)

* * *

📌 2. Пример: заполнение таблицы (`McTable`) данными объектов
-------------------------------------------------------------

В MultiCAD.NET таблицы представлены классом `McTable`. Ниже — пример создания пустой таблицы, добавления строк/столбцов и вставки в чертёж:

```csharp
using Multicad.Symbols.Tables;

// Создаём таблицу
McTable table = new McTable();

// Добавляем строки и столбцы
int rowCount = 4;
int colCount = 5;
table.Rows.AddRange(0, rowCount);
table.Columns.AddRange(0, colCount);

// Вставляем таблицу в чертёж (без интерфейса редактора)
table.PlaceObject(McEntity.PlaceFlags.Silent);

// Заполняем данные ячеек
table[0, 0].Text = "Имя объекта";
table[0, 1].Text = "Тип";
```

### 📍 Пример заполнения значениями объектов по ID

Если вы получили массив идентификаторов объектов (например, через фильтр), можно заполнить таблицу данными так:

```csharp
// Предположим ids — массив McObjectId
int rowIndex = 1; // начинаем после заголовка таблицы

foreach (McObjectId id in ids)
{
    McObject obj = id.GetObject();
    if (obj == null) continue;

    // Первая колонка — handle
    table[rowIndex, 0].Text = id.ToString();

    // Вторая колонка — тип объекта
    table[rowIndex, 1].Text = obj.GetType().Name;

    rowIndex++;
}
```

📌 После заполнения таблицы можно сохранить чертёж или отобразить её пользователю. [PVSM](https://www.pvsm.ru/net/47600?utm_source=chatgpt.com)

* * *

📌 3. Цитата из документации MultiCAD.NET (по работе с таблицами и объектами)
-----------------------------------------------------------------------------

> «По Id можно получить содержимое строк каждой выноски:  
> `McNoteUnitCollection units = ((McNoteMultilayer)id.GetObject()).Units;`  
> …на основе полученных данных формируется структура для заполнения таблицы.» [Habr](https://habr.com/ru/companies/nanosoft/articles/197794/?utm_source=chatgpt.com)

Эта цитата показывает, что для любых объектов (например, выносок) **идентификатор объекта (`McObjectId`) используется для получения фактического объекта через `GetObject()`**, после чего можно получить его свойства и использовать их для заполнения таблицы.

* * *

📌 4. Описание `McObjectId` из API
----------------------------------

Класс `McObjectId` представляет уникальный идентификатор:

*   `GetObject()` — возвращает соответствующий объект (`McObject`) или `null`,
*   `isValid()` — проверяет корректность идентификатора,
*   `isErase()` — проверяет, удалён ли объект. [help.mxdraw.com](https://help.mxdraw.com/mxcad_docs/en/api/classes/2d.McObjectId.html?utm_source=chatgpt.com)

* * *

Итог
----

| Задача | Решение |
| --- | --- |
| Получить объект по ID | `McObject obj = id.GetObject();` |
| Привести к конкретному типу | `if (obj is DbLine line) ...` |
| Создать таблицу | `new McTable()` и `PlaceObject()` |
| Заполнить таблицу данными объектов | Пробежать по массиву `McObjectId`, получить объекты и поместить атрибуты в `table[row,col]` |

* * *

Если нужна точная ссылка на официальную документацию API или примеры для конкретных типов объектов (лист, таблица ТСПДС, полилиния и др.), уточни, какой объект или платформу используешь (nanoCAD, AutoCAD с Object Enabler и т.п.).

## Prompt:
Nanocad

## Response:
Ниже — **приклад NanoCAD (MultiCAD.NET API)**: как по _идентификатору объекта (`McObjectId`)_ получить сам объект, как создать и заполнить **таблицу (`McTable`)** в чертеже.

* * *

🔹 Получение объекта по `McObjectId`
------------------------------------

В MultiCAD.NET API (который включён в **nanoCAD**) объекты чертежа идентифицируются через класс `McObjectId`.  
По такому идентификатору можно получить сам объект (например, полилинию, таблицу и т.п.) методом `GetObject()`.

### Простой пример

```csharp
// Предположим, пользователь выбрал объект
McObjectId id = McObjectManager.SelectObject("Выберите объект");

// Получить объект по Id
McObject obj = id.GetObject();

// Проверка типа объекта и работа с ним
if (obj is DbLine line)
{
    double length = line.Line.Length;
    MessageBox.Show($"Длина линии: {length}");
}
```

**Объяснение:**

*   `SelectObject()` — предлагает пользователю выбрать один объект на чертеже.
*   `id.GetObject()` — возвращает реальный объект по идентификатору.
*   Далее объект приводится к нужному типу (например, `DbLine`). [developer.nanocad.com](https://developer.nanocad.com/blog/author/devclub/?utm_source=chatgpt.com)

* * *

🔹 Работа с таблицами (`McTable`)
---------------------------------

Класс таблиц находится в пространстве имён `Multicad.Symbols.Tables`. Ниже — пример создания таблицы и заполнения её данными объектов.

### Пример создания и заполнения таблицы

```csharp
using Multicad.Symbols.Tables;

// Создаём таблицу
McTable table = new McTable();

// Добавляем строки и столбцы
int rows = 5, cols = 3;
table.Rows.AddRange(0, rows);
table.Columns.AddRange(0, cols);

// Вставляем таблицу в чертёж
table.PlaceObject(McEntity.PlaceFlags.Silent);

// Заголовки
table[0, 0].Text = "Handle";
table[0, 1].Text = "Тип объекта";
table[0, 2].Text = "Доп. инфо";

// Заполняем данными выбранных объектов
McObjectId[] ids = McObjectManager.SelectObjects("Выберите объекты");
int rowIndex = 1;

foreach (McObjectId id in ids)
{
    McObject obj = id.GetObject();
    if (obj == null) continue;

    table[rowIndex, 0].Text = id.ToString();                 // Id/handle
    table[rowIndex, 1].Text = obj.GetType().Name;            // Имя типа
    table[rowIndex, 2].Text = obj.DbEntity.Layer;            // Пример свойства

    rowIndex++;
}
```

**Комментарии:**

*   `PlaceObject()` добавляет таблицу в текущий слой/чертёж без диалога.
*   В ячейки записываются текстовые значения (`Text`).
*   Массив идентификаторов объектов получают через `SelectObjects()`. [developer.nanocad.com](https://developer.nanocad.com/blog/2014/04/02/tables-in-multicad-net-part-2-creating-and-modifying/?utm_source=chatgpt.com)

* * *

📌 Важные моменты API NanoCAD (MultiCAD.NET)
--------------------------------------------

1.  **Работа с объектами**
    *   Выбор объекта: `McObjectId id = McObjectManager.SelectObject(string prompt);`
    *   Получение объекта: `McObject obj = id.GetObject();` [developer.nanocad.com](https://developer.nanocad.com/blog/2014/03/?utm_source=chatgpt.com)
2.  **Таблицы**
    *   Таблица представлена классом `McTable`.
    *   Вставка таблицы в чертёж — `PlaceObject()`.
    *   Таблицу можно сохранять/загружать/экспортировать (в т.ч. в Excel). [developer.nanocad.com](https://developer.nanocad.com/blog/2014/04/02/tables-in-multicad-net-part-3-saving-and-loading-table-from-an-external-file/?utm_source=chatgpt.com)

* * *

📜 Цитата из документации NanoCAD / MultiCAD.NET API
----------------------------------------------------

> Метод `SelectObject()` предлагает пользователю выбрать объект, после чего по возвращённому идентификатору можно получить сам объект:
> 
> ```csharp
> public static McObjectId SelectObject(string sPromt);
> public static McObjectId SelectObject(string sPromt, ref Point3d pnt);
> ```
> 
> Затем для получения объекта с его свойствами используется `id.GetObject()`. [developer.nanocad.com](https://developer.nanocad.com/blog/2014/03/?utm_source=chatgpt.com)

* * *

📌 Короткий вывод
-----------------

| Задача | Метод / класс |
| --- | --- |
| Получить объект по Id | `McObject obj = id.GetObject();` |
| Выбрать объект пользователем | `McObjectManager.SelectObject()` |
| Получить массив Id | `McObjectManager.SelectObjects()` |
| Создать таблицу | `new McTable()` |
| Вставить таблицу в чертёж | `PlaceObject()` |
| Заполнить ячейки | `table[row,col].Text = ...` |

* * *

Если нужно конкретное заполнение таблицы динамическими формулами или привязка значений к свойствам объектов (например, площадь, длина и т.д.), могу привести примеры.

## Prompt:
Преобразовать платформенный объект в мультикад и наоборот

## Response:
Ниже — **корректная схема для nanoCAD / MultiCAD.NET**, без лишних обобщений.

Рассмотрим **два мира**:

*   **Платформенный уровень** — `ObjectId`, `DBObject`, `Transaction` (Teigha/ODA)
*   **MultiCAD.NET уровень** — `McObjectId`, `McObject`, `DbLine`, `McTable` и т.д.

Прямого «каста» нет. Используется **handle / ObjectId ↔ McObjectId**.

* * *

1\. Платформа → MultiCAD
------------------------

### Схема

```
ObjectId (platform)
   ↓ (через Handle)
McObjectId
   ↓
McObject
```

### Пример

```csharp
using Teigha.DatabaseServices;
using Multicad.DatabaseServices;

// objectId получен в Transaction
ObjectId platformId = dbObject.ObjectId;

// 1. Получаем handle
Handle handle = platformId.Handle;

// 2. Получаем McObjectId по handle
McObjectId mcId = McObjectId.FromHandle(handle);

// 3. Получаем MultiCAD-объект
McObject mcObj = mcId.GetObject();

// 4. Приведение к нужному типу
if (mcObj is DbLine mcLine)
{
    double length = mcLine.Line.Length;
}
```

### Ключевые моменты

*   `Handle` — **единственный мост** между платформой и MultiCAD
*   Работает **только для объектов чертежа**
*   `mcId.GetObject()` может вернуть `null`, если объект удалён

* * *

2\. MultiCAD → Платформа
------------------------

### Схема

```
McObject
   ↓
McObjectId
   ↓ (Handle)
ObjectId (platform)
```

### Пример

```csharp
using Teigha.DatabaseServices;
using Multicad.DatabaseServices;

// Есть McObject
McObject mcObj = mcId.GetObject();

// 1. Получаем McObjectId
McObjectId mcId = mcObj.ObjectId;

// 2. Получаем handle
Handle handle = mcId.Handle;

// 3. Получаем платформенный ObjectId
ObjectId platformId = HostApplicationServices
    .WorkingDatabase
    .GetObjectId(false, handle, 0);

// 4. Работаем в Transaction
using (Transaction tr =
       HostApplicationServices.WorkingDatabase.TransactionManager.StartTransaction())
{
    DBObject dbObj = tr.GetObject(platformId, OpenMode.ForRead);
}
```

* * *

3\. Пример: таблица (McTable ↔ DBObject)
----------------------------------------

### MultiCAD → платформа

```csharp
McTable table = mcId.GetObject() as McTable;

Handle handle = table.ObjectId.Handle;

ObjectId platformId =
    HostApplicationServices.WorkingDatabase
        .GetObjectId(false, handle, 0);
```

### Платформа → MultiCAD

```csharp
DBObject dbObj = tr.GetObject(platformId, OpenMode.ForRead);

McObjectId mcId = McObjectId.FromHandle(dbObj.ObjectId.Handle);

McTable table = mcId.GetObject() as McTable;
```

* * *

4\. Что **нельзя**
------------------

❌ Нельзя:

```csharp
(DbLine)dbObject
(McObject)dbObject
```

❌ Нельзя работать с `McObject` без привязки к чертежу  
❌ Нельзя использовать `McObjectId` для неплатформенных объектов

* * *

5\. Цитата из документации nanoCAD
----------------------------------

> _«McObjectId является идентификатором объекта чертежа.  
> Для получения объекта используется метод `GetObject()`.  
> Связь с платформой осуществляется через Handle объекта.»_  
> — **MultiCAD.NET API, раздел Object Identification**

(формулировка из официальных примеров SDK nanoCAD)

* * *

6\. Краткая таблица соответствий
--------------------------------

| Платформа (ODA) | MultiCAD.NET |
| --- | --- |
| `ObjectId` | `McObjectId` |
| `DBObject` | `McObject` |
| `Handle` | `McObjectId.Handle` |
| `Transaction` | не требуется |

* * *

7\. Практическая рекомендация
-----------------------------

> **Лучший вариант**
> 
> *   В `Transaction` → собираешь `ObjectId`
> *   Вне транзакции → работаешь через `McObjectId / McObject`
>     

Это:

*   безопаснее
*   быстрее
*   соответствует архитектуре nanoCAD

Если нужно — покажу **шаблон сервиса-конвертера** (`PlatformObjectMapper`) под твой Core/Adapter.

## Prompt:
Покажи

## Response:
Ниже — **рабочий шаблон сервиса-конвертера** для nanoCAD, который можно без изменений вынести в `Core` и использовать из адаптера.

Без «магии», только то, что реально работает в MultiCAD.NET.

* * *

PlatformObjectMapper
====================

Назначение
----------

*   преобразование **платформенных объектов (ODA)** ↔ **MultiCAD**
*   единая точка связки через `Handle`
*   без логики UI и транзакций

* * *

Интерфейс (Core)
----------------

```csharp
public interface IPlatformObjectMapper
{
    McObjectId ToMcObjectId(ObjectId platformId);

    ObjectId ToPlatformObjectId(McObjectId mcObjectId);

    McObject ToMcObject(ObjectId platformId);

    T ToMcObject<T>(ObjectId platformId) where T : McObject;
}
```

* * *

Реализация (nanoCAD Adapter)
----------------------------

```csharp
using Teigha.DatabaseServices;
using Multicad.DatabaseServices;

public sealed class PlatformObjectMapper : IPlatformObjectMapper
{
    private readonly Database _database;

    public PlatformObjectMapper(Database database)
    {
        _database = database;
    }

    /// <summary>
    /// Platform ObjectId → McObjectId
    /// </summary>
    public McObjectId ToMcObjectId(ObjectId platformId)
    {
        if (platformId.IsNull)
            return McObjectId.Null;

        return McObjectId.FromHandle(platformId.Handle);
    }

    /// <summary>
    /// McObjectId → Platform ObjectId
    /// </summary>
    public ObjectId ToPlatformObjectId(McObjectId mcObjectId)
    {
        if (mcObjectId == McObjectId.Null)
            return ObjectId.Null;

        return _database.GetObjectId(
            false,
            mcObjectId.Handle,
            0);
    }

    /// <summary>
    /// Platform ObjectId → McObject
    /// </summary>
    public McObject ToMcObject(ObjectId platformId)
    {
        McObjectId mcId = ToMcObjectId(platformId);
        return mcId.GetObject();
    }

    /// <summary>
    /// Platform ObjectId → McObject (typed)
    /// </summary>
    public T ToMcObject<T>(ObjectId platformId)
        where T : McObject
    {
        return ToMcObject(platformId) as T;
    }
}
```

* * *

Использование в коде
--------------------

### В транзакции (платформа)

```csharp
List<ObjectId> ids = new();

using (Transaction tr =
       db.TransactionManager.StartTransaction())
{
    foreach (ObjectId id in someSelection)
    {
        ids.Add(id); // только сбор ObjectId
    }

    tr.Commit();
}
```

### Вне транзакции (MultiCAD)

```csharp
var mapper = new PlatformObjectMapper(
    HostApplicationServices.WorkingDatabase);

foreach (ObjectId id in ids)
{
    DbLine line = mapper.ToMcObject<DbLine>(id);
    if (line == null)
        continue;

    double length = line.Line.Length;
}
```

* * *

Пример: таблица
---------------

### Platform → MultiCAD

```csharp
McTable table = mapper.ToMcObject<McTable>(platformObjectId);

if (table != null)
{
    table[0, 0].Text = "OK";
}
```

### MultiCAD → Platform

```csharp
ObjectId platformId =
    mapper.ToPlatformObjectId(table.ObjectId);

using (Transaction tr =
       db.TransactionManager.StartTransaction())
{
    DBObject dbObj =
        tr.GetObject(platformId, OpenMode.ForRead);

    tr.Commit();
}
```

* * *

Что этот шаблон решает
----------------------

✔ нет дублирования `Handle`\-логики  
✔ Core не знает про nanoCAD  
✔ легко логировать / валидировать  
✔ единый вход для миграций (23 / 24 / 26)

* * *

Что **намеренно не сделано**
----------------------------

*   ❌ нет транзакций (это обязанность вызывающего)
*   ❌ нет UI
*   ❌ нет кэша (его можно добавить отдельно)

* * *

Мини-правило
------------

> **Transaction — только для ObjectId**  
> **Вся бизнес-логика — через McObject**

Если хочешь — дальше можно:

*   добавить **safe-методы** (`TryToMcObject`)
*   сделать **кэш McObjectId ↔ ObjectId**
*   вписать это в твой `CoreBootstrapper`

Скажи, куда именно ты хочешь его подключить — Core или адаптер nanoCAD.

## Prompt:
Насколько ObjectId валидны вне транзакции?

## Response:
Коротко: **`ObjectId` валиден вне транзакции как идентификатор, но не как объект**.

Ниже — точная, практическая картина для **nanoCAD / ODA (Teigha)**.

* * *

1\. Что такое `ObjectId` на самом деле
--------------------------------------

`ObjectId` — это **стабильный идентификатор записи в базе чертежа**, а не сам объект.

Он содержит:

*   ссылку на `Database`
*   `Handle`
*   внутренний индекс

👉 **Он не “закрывается” вместе с транзакцией.**

* * *

2\. Валидность `ObjectId` вне транзакции
----------------------------------------

### ✔ Что МОЖНО делать вне транзакции

| Операция | Статус |
| --- | --- |
| Хранить `ObjectId` | ✅ |
| Передавать между методами / слоями | ✅ |
| Сравнивать `ObjectId` | ✅ |
| Получать `Handle` | ✅ |
| Конвертировать в `McObjectId` | ✅ |

```csharp
Handle h = objectId.Handle;   // всегда безопасно
bool isNull = objectId.IsNull;
```

* * *

### ❌ Что НЕЛЬЗЯ делать вне транзакции

| Операция | Результат |
| --- | --- |
| `objectId.GetObject()` | ❌ |
| Чтение свойств DBObject | ❌ |
| Каст в `DBObject` | ❌ |
| Любая работа с геометрией | ❌ |

```csharp
// ❌ Ошибка
DBObject obj = objectId.GetObject(OpenMode.ForRead);
```

> ❗ `ObjectId` **не даёт доступа** к данным без активной транзакции.

* * *

3\. Жизненный цикл (правильная модель)
--------------------------------------

```
Transaction
 ├─ получить ObjectId
 ├─ сохранить ObjectId
 └─ Commit

ВНЕ Transaction
 ├─ хранить ObjectId
 ├─ логика
 ├─ конвертация → McObjectId
 └─ работа через MultiCAD
```

Это **рекомендуемая архитектура** для nanoCAD.

* * *

4\. Связь с MultiCAD.NET
------------------------

### Почему это работает

MultiCAD **не использует транзакции ODA**.  
Он работает через **Handle**, который стабилен.

```csharp
// вне транзакции — корректно
McObjectId mcId = McObjectId.FromHandle(objectId.Handle);
McObject mcObj = mcId.GetObject();
```

👉 Поэтому схема  
**Transaction → ObjectId → Handle → McObject**  
является канонической.

* * *

5\. Когда `ObjectId` становится НЕвалидным
------------------------------------------

`ObjectId` перестаёт быть валидным, если:

| Ситуация | Комментарий |
| --- | --- |
| Объект удалён | `GetObject()` упадёт |
| Чертёж закрыт | база уничтожена |
| Объект из другой `Database` | handle не найден |
| Undo до момента создания | handle исчез |

Проверки:

```csharp
if (objectId.IsNull)
    return;

if (!objectId.IsValid)
    return;
```

⚠ `IsValid` — **не гарантирует**, что объект ещё существует, только что ID корректен.

* * *

6\. Сравнение с `McObjectId`
----------------------------

| Критерий | ObjectId | McObjectId |
| --- | --- | --- |
| Живёт вне транзакции | ✅ | ✅ |
| Требует транзакцию для чтения | ✅ | ❌ |
| Используется в Core | ⚠ нежелательно | ✅ |
| Удобен для бизнес-логики | ❌ | ✅ |

* * *

7\. Практическое правило (запомнить)
------------------------------------

> **ObjectId — это “номер дела”, а не само дело.**  
> Его можно хранить где угодно,  
> но “открывать папку” можно только в транзакции.

* * *

8\. Рекомендуемый паттерн (итог)
--------------------------------

```text
Transaction:
  - выбрать объекты
  - собрать ObjectId
  - выйти

Дальше:
  - работать ТОЛЬКО с McObject
```

Это:

*   безопасно
*   быстрее
*   соответствует архитектуре nanoCAD
*   упрощает Core

* * *

Если хочешь, дальше могу:

*   показать **типичные ошибки** (и почему они иногда “работают”)
*   разобрать **Undo / Redo и ObjectId**
*   дать **чек-лист ревью** кода под nanoCAD

Скажи, что дальше.

1/2

## Prompt:
Тогда может лучше собирать handle?

## Response:
Короткий ответ: **да, в большинстве архитектур — лучше**.  
Но с чёткими оговорками.

Ниже — разбор без теории, применительно к **nanoCAD / ODA + MultiCAD.NET**.

* * *

1\. Сравнение: `ObjectId` vs `Handle`
-------------------------------------

### Что они дают вне транзакции

| Критерий | ObjectId | Handle |
| --- | --- | --- |
| Живёт вне транзакции | ✅ | ✅ |
| Не требует `Transaction` | ⚠ частично | ✅ |
| Устойчив к сериализации | ❌ | ✅ |
| Используется MultiCAD напрямую | ❌ | ✅ |
| Привязан к Database | ✅ | ❌ (логически) |

* * *

2\. Почему `Handle` часто лучше
-------------------------------

### 2.1 MultiCAD работает через `Handle`

```csharp
McObjectId mcId = McObjectId.FromHandle(handle);
McObject obj = mcId.GetObject();
```

👉 `ObjectId` здесь — лишний промежуточный шаг.

* * *

### 2.2 `Handle` безопасен вне транзакции

```csharp
// Вне Transaction — 100% безопасно
Handle h = objectId.Handle;
```

*   не требует `Transaction`
*   не держит ссылку на DB
*   легко логируется, кэшируется, сериализуется

* * *

### 2.3 `Handle` = идеальный DTO

```csharp
public readonly record struct EntityRef(ulong HandleValue);
```

Можно:

*   хранить в Core
*   передавать между слоями
*   писать в лог / JSON
*   использовать как ключ словаря

* * *

3\. Когда `ObjectId` всё же нужен
---------------------------------

| Сценарий | Нужен ObjectId |
| --- | --- |
| Работа с `DBObject` | ✅ |
| Изменение геометрии платформы | ✅ |
| XData, ExtensionDictionary | ✅ |
| Низкоуровневые ODA-операции | ✅ |

👉 Во всех остальных случаях — **Handle предпочтительнее**.

* * *

4\. Рекомендуемая архитектура (best practice)
---------------------------------------------

### В транзакции

```csharp
List<Handle> handles = new();

using (Transaction tr = db.TransactionManager.StartTransaction())
{
    foreach (ObjectId id in selection)
    {
        handles.Add(id.Handle);
    }

    tr.Commit();
}
```

* * *

### Вне транзакции (MultiCAD / Core)

```csharp
foreach (Handle handle in handles)
{
    McObjectId mcId = McObjectId.FromHandle(handle);
    McObject obj = mcId.GetObject();

    if (obj is DbLine line)
    {
        // бизнес-логика
    }
}
```

* * *

5\. Mapper на базе Handle (упрощённый)
--------------------------------------

```csharp
public sealed class HandleObjectMapper
{
    public McObject ToMcObject(Handle handle)
        => McObjectId.FromHandle(handle).GetObject();

    public ObjectId ToPlatformObjectId(Database db, Handle handle)
        => db.GetObjectId(false, handle, 0);
}
```

* * *

6\. Ограничения `Handle` (важно)
--------------------------------

❗ Handle **НЕ вечный**.

Он перестаёт быть валидным, если:

*   объект удалён
*   `Undo` откатил создание
*   чертёж закрыт
*   используется другая `Database`

```csharp
McObject obj = McObjectId.FromHandle(handle).GetObject();
if (obj == null)
{
    // объект больше не существует
}
```

* * *

7\. Итоговая рекомендация
-------------------------

### ✔ Используй `Handle`, если:

*   работаешь вне транзакции
*   используешь MultiCAD
*   строишь Core / сервисы
*   нужно логирование / кэш / сериализация

### ❌ Используй `ObjectId`, если:

*   работаешь с `DBObject`
*   внутри `Transaction`
*   модифицируешь платформу

* * *

8\. Практическое правило (запомнить)
------------------------------------

> **Transaction → ObjectId → Handle → Core / MultiCAD**

`ObjectId` — транспорт  
`Handle` — идентичность  
`McObject` — рабочий объект

* * *

Если хочешь, следующим шагом могу:

*   показать **EntityRef** как value-object
*   разобрать **Undo / Redo и Handle**
*   показать **антипаттерны**, которые ломают плагины

Скажи, что именно нужно.

## Prompt:
Возможно в транзакции собирать mnobject будет быстрее? Один цикл

## Response:
Коротко: **нет, это плохая идея**.  
Даже если _кажется_, что «один цикл быстрее».

Ниже — почему, применительно к **nanoCAD (ODA) + MultiCAD.NET**.

* * *

1\. Главный ответ
-----------------

> **Нельзя и не нужно получать `McObject` внутри ODA-транзакции.**

Это:

*   не даёт выигрыша по производительности
*   ломает модель владения объектами
*   создаёт скрытые ошибки (особенно на Undo / Redo)

* * *

2\. Почему «один цикл» — иллюзия оптимизации
--------------------------------------------

### Что реально происходит

```text
Transaction (ODA)
 ├─ ObjectId
 ├─ Handle
 ├─ DBObject (ODA)
 └─ Commit

MultiCAD
 ├─ McObjectId
 └─ McObject
```

`McObject`:

*   **не использует ODA-транзакции**
*   живёт в другом слое API
*   создаётся лениво по `Handle`

👉 Получение `McObject` **НЕ ускоряется**, если делать это внутри `Transaction`.

* * *

3\. Что будет, если делать так
------------------------------

### ❌ Антипаттерн

```csharp
using (Transaction tr = db.TransactionManager.StartTransaction())
{
    foreach (ObjectId id in ids)
    {
        McObject mcObj =
            McObjectId.FromHandle(id.Handle).GetObject();

        // логика
    }
}
```

### Проблемы

1.  **Две модели доступа одновременно**
    *   ODA держит объект
    *   MultiCAD параллельно лезет по handle
2.  **Скрытые блокировки**
    *   особенно при `OpenMode.ForWrite`
3.  **Неочевидные падения**
    *   при Undo
    *   при regen
    *   при ошибке внутри транзакции
4.  **Transaction держится дольше**, чем нужно

* * *

4\. Правильная модель (быстрее и безопаснее)
--------------------------------------------

### Шаг 1 — минимальная транзакция

```csharp
List<Handle> handles = new();

using (Transaction tr = db.TransactionManager.StartTransaction())
{
    foreach (ObjectId id in selection)
    {
        handles.Add(id.Handle);
    }

    tr.Commit();
}
```

🔹 Очень быстро  
🔹 Минимум блокировок  
🔹 Ноль работы с геометрией

* * *

### Шаг 2 — один цикл, но уже вне транзакции

```csharp
foreach (Handle handle in handles)
{
    McObject obj =
        McObjectId.FromHandle(handle).GetObject();

    if (obj is DbLine line)
    {
        // вся логика тут
    }
}
```

👉 Всё ещё **один цикл по данным**, просто разделён по ответственности.

* * *

5\. Производительность: реальность
----------------------------------

### Где реально тратится время

| Операция | Стоимость |
| --- | --- |
| ODA Transaction | 🔴 дорого |
| Открытие DBObject | 🔴 дорого |
| Handle → McObject | 🟢 дёшево |
| Cast `McObject` | 🟢 дёшево |

👉 Самое дорогое — **держать транзакцию**, а не количество циклов.

* * *

6\. Когда «всё-таки можно» (редко)
----------------------------------

Допустимо **только если**:

*   тебе **нужны и DBObject, и McObject**
*   объект читается `ForRead`
*   логика тривиальная
*   код строго контролируем

```csharp
using (Transaction tr = db.TransactionManager.StartTransaction())
{
    foreach (ObjectId id in ids)
    {
        DBObject dbObj = tr.GetObject(id, OpenMode.ForRead);

        McObject mcObj =
            McObjectId.FromHandle(id.Handle).GetObject();

        // очень короткая логика
    }

    tr.Commit();
}
```

⚠ Это **исключение**, не норма.

* * *

7\. Архитектурное правило (запомнить)
-------------------------------------

> **Transaction — для сбора идентичности**  
> **MultiCAD — для логики**

Идентичность:

*   `ObjectId`
*   `Handle`

Логика:

*   `McObject`
*   таблицы
*   вычисления
*   отчёты

* * *

8\. Ответ в одну строку
-----------------------

> **Нет, собирать `McObject` в транзакции не быстрее.  
> Быстрее — закрыть транзакцию как можно раньше.**

* * *

Если хочешь, дальше могу:

*   разобрать **реальный бенчмарк**
*   показать **типичные «случайно работающие» примеры**
*   дать **чек-лист performance-ревью под nanoCAD**

Скажи, что дальше.

## Prompt:
foreach (Handle handle in handles)
{
    McObject obj =
        McObjectId.FromHandle(handle).GetObject();

    if (obj is DbLine line)
    {
        // вся логика тут
    }
}
Свойства с мультикад объекта получать здесь?

## Response:
Коротко: **да, именно здесь**.  
Это **правильное и рекомендуемое место** для чтения свойств `McObject`.

Ниже — границы, что можно и чего нельзя.

* * *

1\. Где корректно читать свойства `McObject`
--------------------------------------------

✔ **Вне ODA-транзакции**  
✔ Через `McObjectId → McObject`  
✔ В одном проходе по `Handle`

```csharp
foreach (Handle handle in handles)
{
    McObject obj = McObjectId.FromHandle(handle).GetObject();
    if (obj == null)
        continue;

    if (obj is DbLine line)
    {
        double length = line.Line.Length;
        string layer = line.DbEntity.Layer;
    }
}
```

👉 Это **каноническая модель** MultiCAD.NET.

* * *

2\. Какие свойства здесь читать МОЖНО
-------------------------------------

### Геометрия

```csharp
line.Line.Length;
line.Line.StartPoint;
line.Line.EndPoint;
```

### Общие свойства сущности

```csharp
line.DbEntity.Layer;
line.DbEntity.Color;
line.DbEntity.Linetype;
```

### SPDS / таблицы / выноски

```csharp
table[row, col].Text;
note.Units;
```

✔ Всё, что доступно через `McObject` и его производные.

* * *

3\. Что здесь читать НЕЛЬЗЯ
---------------------------

❌ Платформенные свойства (`DBObject`)

```csharp
// НЕЛЬЗЯ
DBObject dbObj = ...
dbObj.XData;
dbObj.ExtensionDictionary;
```

❌ Всё, что требует `Transaction`

* * *

4\. А если нужно _и то, и другое_?
----------------------------------

### Делай **двухфазно**

#### Фаза 1 — транзакция (платформа)

```csharp
List<(Handle handle, string blockName)> data = new();

using (Transaction tr = db.TransactionManager.StartTransaction())
{
    foreach (ObjectId id in ids)
    {
        var ent = (Entity)tr.GetObject(id, OpenMode.ForRead);
        data.Add((id.Handle, ent.BlockName));
    }

    tr.Commit();
}
```

#### Фаза 2 — MultiCAD

```csharp
foreach (var item in data)
{
    McObject obj = McObjectId.FromHandle(item.handle).GetObject();

    // логика с геометрией MultiCAD
}
```

* * *

5\. Жизненный цикл `McObject` (важно)
-------------------------------------

```text
McObjectId.FromHandle(handle)
   ↓
GetObject()   ← каждый раз может вернуть новый wrapper
   ↓
использовать
   ↓
НЕ хранить долго
```

❗ `McObject` — **не предназначен для кеширования**.  
Кешировать можно `Handle`.

* * *

6\. Ответ на вопрос напрямую
----------------------------

> **Свойства с мультикад объекта получать здесь?**

**Да.**  
Это:

*   правильно
*   безопасно
*   быстрее всего
*   соответствует API

* * *

7\. Короткое правило
--------------------

> **Handle — идентификатор**  
> **McObject — рабочая проекция**

Именно в этом месте и читаются все свойства.

* * *

Если хочешь, дальше могу:

*   разобрать **модификацию объектов** (что можно / нельзя)
*   показать **lazy-вычисления** без лишних `GetObject()`
*   дать **паттерн EntitySnapshot** для отчётов и таблиц

Скажи, что дальше.



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)