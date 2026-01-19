# Keywords Answer

**User:** dRz  
**Created:** 1/19/2026 15:51:15  
**Updated:** 1/19/2026 15:54:45  
**Exported:** 1/19/2026 21:25:19  
**Link:** [https://chatgpt.com/g/g-p-696bc645681c8191b062ee0233ef0e6c/c/696e28a6-1940-8330-9d5d-f0a438381958](https://chatgpt.com/g/g-p-696bc645681c8191b062ee0233ef0e6c/c/696e28a6-1940-8330-9d5d-f0a438381958)  

## Prompt:
using HostMgd.ApplicationServices;
using HostMgd.EditorInput;

namespace dRz.SpecSPDS.Cad.Commands
{
    public partial class SpecSpdsCmd
    { /// <summary>
      /// Keywords the answer.
      /// </summary>
      /// <param name="doc">The document.</param>
      /// <param name="keywordsList">The keywords list.</param>
      /// <param name="message">The message.</param>
      /// <returns></returns>
        public static Enum KeywordAnswer(Document doc, List<Core.Services.Keywords> keywordsList, string message)
        {
            PromptKeywordOptions options = new PromptKeywordOptions(message);

            foreach (Core.Services.Keywords keyword in keywordsList)
            {
                options.Keywords.Add(keyword.GlobalName,
                                     keyword.LocalName,
                                     keyword.DisplayName,
                                     keyword.IsVisible,
                                     keyword.IsEnabled);

                if (keyword.IsDefault)
                {
                    options.Keywords.Default = keyword.GlobalName;
                }
            }

            PromptResult res = doc.Editor.GetKeywords(options);

            if (res.Status != PromptStatus.OK)
            {
                return null;
            }

            Core.Services.Keywords? keyItem = keywordsList.Find(p => p.GlobalName == res.StringResult);

            if (keyItem == null)//невозможно , но хз его знает)))
            {
                return null;
            }
            return keyItem.Answer;

        }

    }
}
Этот класс сервис, инфраструктура или другое?

## Response:
Коротко: **это сервис прикладного уровня**, но с сильной привязкой к CAD-API.  
В «чистой» архитектуре его **нельзя считать инфраструктурой**, хотя он и не является доменным.

Развернём аккуратно.

* * *

Что делает код фактически
-------------------------

Метод:

```csharp
public static Enum KeywordAnswer(
    Document doc,
    List<Core.Services.Keywords> keywordsList,
    string message)
```

Выполняет:

1.  **Организацию пользовательского ввода**
    *   Формирует `PromptKeywordOptions`
    *   Регистрирует ключевые слова
2.  **Взаимодействие с внешней средой**
    *   `doc.Editor.GetKeywords(...)` — прямой вызов nanoCAD / AutoCAD API
3.  **Преобразование результата**
    *   CAD-ответ → `Enum` доменного смысла

Это **UI-логика + адаптация API**, а не бизнес-правила.

* * *

Почему это не Domain
--------------------

❌ Не домен, потому что:

*   Используется `Document`, `Editor`, `PromptKeywordOptions`
*   Присутствует пользовательский ввод
*   Домен не должен знать о CAD, редакторе и промптах

* * *

Почему это не Infrastructure (строго)
-------------------------------------

В классической Clean Architecture:

**Infrastructure** — это:

*   логгеры
*   файловая система
*   БД
*   сетевые клиенты
*   конкретные реализации интерфейсов

Здесь же:

*   Нет реализации интерфейса
*   Логика _не техническая_, а **пользовательского взаимодействия**
*   Метод вызывается напрямую из команд

➡️ Это **не инфраструктура в строгом смысле**.

* * *

Наиболее точная классификация
-----------------------------

### ✔ Application Service / UI Service / CAD Service

На практике для CAD-плагинов это называют:

*   `Application Service`
*   `UI Service`
*   `CadInteractionService`
*   `EditorInteractionService`

По смыслу:

> **Сервис прикладного уровня, инкапсулирующий взаимодействие с Editor**

* * *

Где ему место в структуре проекта
---------------------------------

Рекомендуемо:

```
SpecSPDS
│
├── Domain
│   └── Keywords (enum, правила, значения)
│
├── Application
│   └── Services
│       └── KeywordPromptService   ← ВОТ ОН
│
├── Cad
│   └── Commands
│       └── SpecSpdsCmd
```

А не внутри `Commands`.

* * *

Что в коде намекает на неправильное размещение
----------------------------------------------

1.  **Static**
    *   Усложняет тестирование
2.  **Enum как возвращаемое значение**
    *   Потеря статической типизации
3.  **Document передаётся напрямую**
    *   Жёсткая сцепка с CAD

* * *

Как бы это выглядело «правильнее»
---------------------------------

```csharp
public interface IKeywordPromptService
{
    T Ask<T>(string message, IReadOnlyList<KeywordItem<T>> keywords);
}
```

CAD-реализация:

```csharp
public class CadKeywordPromptService : IKeywordPromptService
{
    private readonly Editor _editor;

    public CadKeywordPromptService(Editor editor)
    {
        _editor = editor;
    }

    public T Ask<T>(string message, IReadOnlyList<KeywordItem<T>> keywords)
    {
        ...
    }
}
```

* * *

Итог
----

**Ответ кратко:**

*   ❌ не Domain
*   ❌ не Infrastructure (строго)
*   ✅ **Application / UI Service**
*   ⚠️ сейчас расположен как _утилита в Commands_, что допустимо, но не идеально

Если хочешь — в следующем шаге могу:

*   предложить **точную архитектуру под nanoCAD**
*   разобрать, **где заканчивается публичный API Editor**
*   или привести **рефакторинг под DI без overengineering**



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)