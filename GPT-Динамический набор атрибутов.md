# Динамический набор атрибутов

**User:** dRz  
**Created:** 1/15/2026 16:03:23  
**Updated:** 1/15/2026 16:03:57  
**Exported:** 1/19/2026 21:23:08  
**Link:** [https://chatgpt.com/c/6968e509-33b0-832b-89e5-4e8c50e3dcb9](https://chatgpt.com/c/6968e509-33b0-832b-89e5-4e8c50e3dcb9)  

## Prompt:
Собираю с объектов свойствав набор
 заранее количество и имена свойств неизвестны.
Потом этот набор будет
Фильтроваться, сортироваться группироваться, некоторые свойства суммироваться.
Посоветуй как лучше сделать?

## Response:
Задача типовая для **динамического набора атрибутов** с последующей аналитикой. Ключевой момент — _имена и состав свойств неизвестны заранее_, но операции над ними известны.

Ниже — практичные варианты, от наиболее универсального к специализированным.

* * *

Рекомендуемый базовый вариант
-----------------------------

### 1\. Модель: `Dictionary<string, object>` + обёртка

```csharp
public sealed class PropertyBag
{
    public ObjectId SourceId { get; }

    private readonly Dictionary<string, object?> _props = new();

    public PropertyBag(ObjectId sourceId)
    {
        SourceId = sourceId;
    }

    public void Set(string name, object? value)
        => _props[name] = value;

    public bool TryGet<T>(string name, out T value)
    {
        if (_props.TryGetValue(name, out var v) && v is T t)
        {
            value = t;
            return true;
        }
        value = default!;
        return false;
    }

    public IReadOnlyDictionary<string, object?> Properties => _props;
}
```

**Почему это оптимально:**

*   неизвестный набор свойств;
*   легко сериализуется (JSON / CSV);
*   удобно фильтровать и агрегировать;
*   не завязан на CAD API.

* * *

Фильтрация
----------

```csharp
var filtered = bags
    .Where(b =>
        b.TryGet<double>("Length", out var len) && len > 10 &&
        b.TryGet<string>("Layer", out var layer) && layer == "Cable");
```

* * *

Сортировка
----------

```csharp
var sorted = bags
    .OrderBy(b => b.TryGet<double>("Length", out var v) ? v : double.MaxValue);
```

* * *

Группировка
-----------

```csharp
var grouped = bags
    .GroupBy(b =>
        b.TryGet<string>("Layer", out var layer) ? layer : "<none>");
```

* * *

Агрегация (суммирование)
------------------------

```csharp
var totalLength = bags
    .Where(b => b.TryGet<double>("Length", out _))
    .Sum(b => b.TryGet<double>("Length", out var v) ? v : 0);
```

* * *

Усиление типизации (опционально)
--------------------------------

Если часть свойств **часто используется**:

```csharp
public static class Props
{
    public const string Length = "Length";
    public const string Power = "Power";
}
```

```csharp
bag.Set(Props.Length, 12.5);
```

Избавляет от «магических строк».

* * *

Альтернатива: `ExpandoObject`
-----------------------------

```csharp
dynamic bag = new ExpandoObject();
bag.Length = 12.5;
bag.Layer = "Cable";
```

### Минусы

*   нет compile-time контроля;
*   LINQ хуже читается;
*   сложно валидировать и сериализовать.

**Рекомендую только для прототипов.**

* * *

Альтернатива: `DataTable`
-------------------------

Подходит, если:

*   нужен экспорт в Excel;
*   табличное представление первично.

### Минусы

*   слабая типизация;
*   много шума в коде;
*   неудобно в доменной логике.

* * *

Когда стоит делать отдельную модель
-----------------------------------

Если позже:

*   свойства стабилизируются;
*   появятся строгие правила валидации;
*   нужны вычисляемые поля,

→ поверх `PropertyBag` можно сделать **projection**:

```csharp
public sealed class CableRow
{
    public double Length { get; init; }
    public string Layer { get; init; }
}
```

* * *

Итоговая рекомендация
---------------------

**Для nanoCAD / MultiCAD сценария:**

| Требование | Решение |
| --- | --- |
| Свойства неизвестны | `Dictionary<string, object>` |
| LINQ, группировки | `PropertyBag` |
| Суммирование | `TryGet<T>` |
| Экспорт | JSON / CSV |
| Эволюция модели | Projection |

Если нужно — покажу:

*   шаблон агрегатора (SUM / MIN / MAX по имени свойства);
*   fluent-API для фильтров;
*   потоковую обработку без хранения всего набора в памяти.



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)