# Проверка открытого файла

**User:** dRz  
**Created:** 1/14/2026 6:48:23  
**Updated:** 1/14/2026 6:59:49  
**Exported:** 1/19/2026 21:21:35  
**Link:** [https://chatgpt.com/c/696711e8-8494-8331-841a-08ce3510d98a](https://chatgpt.com/c/696711e8-8494-8331-841a-08ce3510d98a)  

## Prompt:
NanoCad sdk26
Multicad
Проверить открыт ли файл

## Response:
Ниже — практические способы **проверить, открыт ли чертёж в nanoCAD 26 (MultiCAD SDK)**.

* * *

1\. Проверка: есть ли активный документ
---------------------------------------

Самый простой и безопасный вариант.

```csharp
using Multicad.ApplicationServices;

bool isAnyDocumentOpen = Application.DocumentManager.MdiActiveDocument != null;
```

*   `true` — хотя бы один файл открыт
*   `false` — nanoCAD запущен, но документов нет

* * *

2\. Проверка: открыт ли конкретный файл (по пути)
-------------------------------------------------

Если нужно определить, открыт ли **конкретный DWG**:

```csharp
using Multicad.ApplicationServices;
using System.IO;
using System.Linq;

bool IsFileOpen(string filePath)
{
    string fullPath = Path.GetFullPath(filePath);

    return Application.DocumentManager
        .Cast<Document>()
        .Any(d => 
            !string.IsNullOrEmpty(d.Name) &&
            Path.GetFullPath(d.Name)
                .Equals(fullPath, StringComparison.OrdinalIgnoreCase));
}
```

Использование:

```csharp
bool opened = IsFileOpen(@"D:\Projects\Test.dwg");
```

* * *

3\. Проверка внутри команды (UI-safe)
-------------------------------------

Если код вызывается из команды:

```csharp
[CommandMethod("CHECKDOC")]
public void CheckDoc()
{
    var doc = Application.DocumentManager.MdiActiveDocument;

    if (doc == null)
    {
        Application.ShowAlertDialog("Нет открытого чертежа");
        return;
    }

    Application.ShowAlertDialog($"Открыт файл:\n{doc.Name}");
}
```

* * *

4\. Проверка без активации документа (batch / фон)
--------------------------------------------------

Важно: **документ может быть открыт, но не активен**.

```csharp
var docs = Application.DocumentManager;

foreach (Document doc in docs)
{
    // doc.Name — полный путь к файлу
}
```

* * *

5\. Типовые ошибки
------------------

| Ошибка | Причина |
| --- | --- |
| `MdiActiveDocument == null` | Нет открытых файлов |
| `doc.Name == ""` | Новый, ещё не сохранённый чертёж |
| `File.Exists(doc.Name) == false` | Файл открыт, но был удалён |

* * *

Рекомендация по архитектуре
---------------------------

Для SDK 26 лучше иметь единый helper:

```csharp
public static class DocumentHelper
{
    public static bool HasActiveDocument =>
        Application.DocumentManager.MdiActiveDocument != null;

    public static IEnumerable<Document> OpenDocuments =>
        Application.DocumentManager.Cast<Document>();
}
```

* * *

Если нужно:

*   🔹 **проверить файл, открытый через `ReadDwgFile`**
*   🔹 **работать с документами без UI**
*   🔹 **безопасно писать (LockDocument / Transaction)**

— скажи, покажу корректный шаблон под nanoCAD 26.

## Prompt:
Проверить по полному имени файла

## Response:
Ниже — **корректная проверка по полному имени файла** для **nanoCAD 26 / MultiCAD**.

* * *

Базовый вариант (рекомендуется)
-------------------------------

```csharp
using Multicad.ApplicationServices;
using System.IO;
using System.Linq;

public static bool IsDrawingOpenByFullPath(string fullFileName)
{
    if (string.IsNullOrWhiteSpace(fullFileName))
        return false;

    string targetPath = Path.GetFullPath(fullFileName);

    return Application.DocumentManager
        .Cast<Document>()
        .Any(doc =>
            !string.IsNullOrEmpty(doc.Name) &&
            Path.GetFullPath(doc.Name)
                .Equals(targetPath, StringComparison.OrdinalIgnoreCase));
}
```

Использование:

```csharp
bool isOpen = IsDrawingOpenByFullPath(@"D:\Projects\Test.dwg");
```

* * *

С учётом несохранённых чертежей
-------------------------------

```csharp
.Any(doc =>
    !string.IsNullOrEmpty(doc.Name) &&
    Path.IsPathRooted(doc.Name) &&
    Path.GetFullPath(doc.Name)
        .Equals(targetPath, StringComparison.OrdinalIgnoreCase))
```

* * *

Версия с возвратом `Document`
-----------------------------

Если нужен сам документ:

```csharp
public static Document? GetOpenDocumentByFullPath(string fullFileName)
{
    string targetPath = Path.GetFullPath(fullFileName);

    return Application.DocumentManager
        .Cast<Document>()
        .FirstOrDefault(doc =>
            !string.IsNullOrEmpty(doc.Name) &&
            Path.GetFullPath(doc.Name)
                .Equals(targetPath, StringComparison.OrdinalIgnoreCase));
}
```

* * *

Важные нюансы nanoCAD
---------------------

### 1\. `Document.Name`

*   содержит **полный путь**
*   для нового файла → `""`
*   может содержать старый путь до `SaveAs`

### 2\. Сетевые пути

Сравнение корректно работает и для:

*   `Z:\proj\file.dwg`
*   `\\server\proj\file.dwg`

(если маппинг одинаков)

* * *

Что **НЕ** нужно делать
-----------------------

❌ `File.Exists(doc.Name)`  
— файл может быть открыт, но удалён или не сохранён

❌ сравнение только по имени файла  
— возможны дубликаты

* * *

Итог
----

**Единственно безопасный критерий** —  
`Path.GetFullPath(doc.Name) + OrdinalIgnoreCase`

* * *

Если хочешь — сделаю:

*   общий `DocumentResolver`
*   вариант с auto-activation
*   проверку + безопасное открытие (open-or-attach)

Скажи, в каком сценарии используешь (UI / batch / плагины).

## Prompt:
Teiga sdk26
Проверить открыт ли файл по полному имени файла

## Response:
Ниже — **правильный способ для Teigha SDK 26 (ODA / nanoCAD)** проверить, **открыт ли DWG по полному имени файла**.

Речь именно о **`Teigha.DatabaseServices.Database`**, а не `Multicad.Document`.

* * *

Ключевой момент (важно)
-----------------------

В **Teigha** нет глобального `DocumentManager`, как в MultiCAD.  
Проверка возможна **только через уже загруженные `Database`**, которыми вы управляете сами **или** которые предоставляет хост (nanoCAD).

👉 Поэтому есть **2 корректных сценария**.

* * *

1\. Если вы работаете ВНУТРИ nanoCAD (Teigha + UI)
--------------------------------------------------

nanoCAD хранит соответствие:

```
Document ↔ Database
```

### Проверка через `DocumentManager`

```csharp
using Multicad.ApplicationServices;
using Teigha.DatabaseServices;
using System.IO;
using System.Linq;

public static bool IsDwgOpen_Teigha(string fullFileName)
{
    string targetPath = Path.GetFullPath(fullFileName);

    return Application.DocumentManager
        .Cast<Document>()
        .Any(doc =>
        {
            Database db = doc.Database;
            return !string.IsNullOrEmpty(db.Filename) &&
                   Path.GetFullPath(db.Filename)
                       .Equals(targetPath, StringComparison.OrdinalIgnoreCase);
        });
}
```

### Почему это правильно

*   `Database.Filename` — **реальный путь DWG**
*   работает для активных и неактивных документов
*   корректно для MDI

* * *

2\. Если Teigha используется БЕЗ UI (batch / engine)
----------------------------------------------------

В чистом Teigha **нет понятия «открыт»** — есть только **экземпляры `Database`**, которые вы создали.

### Пример: собственный реестр БД

```csharp
static readonly List<Database> _openedDatabases = new();

public static bool IsDatabaseLoaded(string fullFileName)
{
    string targetPath = Path.GetFullPath(fullFileName);

    return _openedDatabases.Any(db =>
        !string.IsNullOrEmpty(db.Filename) &&
        Path.GetFullPath(db.Filename)
            .Equals(targetPath, StringComparison.OrdinalIgnoreCase));
}
```

👉 **Это единственно возможная модель** в чистом Teigha.

* * *

3\. Что НЕ работает в Teigha
----------------------------

❌ `File.Exists()`  
— файл может быть открыт эксклюзивно

❌ повторный `ReadDwgFile()`  
— может привести к:

*   двойной загрузке
*   блокировке
*   падению nanoCAD

❌ сравнение только по имени файла  
— конфликт одинаковых DWG

* * *

4\. Подводные камни Teigha
--------------------------

| Ситуация | Комментарий |
| --- | --- |
| `Database.Filename == ""` | Новая БД (unsaved) |
| `SaveAs()` | `Filename` меняется |
| `ReadDwgFile()` | не регистрирует БД в nanoCAD |
| `CloseInput()` | файл больше не «занят» |

* * *

Рекомендуемый helper (универсальный)
------------------------------------

```csharp
public static class TeighaDbHelper
{
    public static bool IsOpenByFullPath(string fullFileName)
    {
        string target = Path.GetFullPath(fullFileName);

        return Application.DocumentManager
            .Cast<Document>()
            .Any(d =>
                d.Database != null &&
                !string.IsNullOrEmpty(d.Database.Filename) &&
                Path.GetFullPath(d.Database.Filename)
                    .Equals(target, StringComparison.OrdinalIgnoreCase));
    }
}
```

* * *

Коротко
-------

*   **Teigha сам по себе не знает, что «открыто»**
*   В nanoCAD:
    *   источник истины → `Document.Database.Filename`
*   В batch:
    *   только ваш собственный реестр `Database`

* * *

Если нужно:

*   🔹 проверить + безопасно открыть (open-or-reuse)
*   🔹 отличить UI-документ от batch-БД
*   🔹 корректно закрывать `Database`

— скажи, покажу **правильный lifecycle под SDK 26**.



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)