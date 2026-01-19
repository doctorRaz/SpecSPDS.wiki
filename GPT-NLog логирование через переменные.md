# NLog логирование через переменные

**User:** dRz  
**Created:** 1/13/2026 11:56:53  
**Updated:** 1/14/2026 6:21:06  
**Exported:** 1/19/2026 21:21:28  
**Link:** [https://chatgpt.com/c/696608b9-ae40-8333-bb46-6f71c87d885d](https://chatgpt.com/c/696608b9-ae40-8333-bb46-6f71c87d885d)  

## Prompt:
NLog
Пути для логов через переменные окружения

## Response:
В NLog это делается **штатно и правильно** — через **environment variables** и/или **SpecialFolder**. Ниже — практическая шпаргалка с реальными примерами под .NET / Windows (в т.ч. для плагинов CAD).

* * *

1️⃣ Использование переменных окружения ОС (Environment Variables)
-----------------------------------------------------------------

NLog понимает их **из коробки**:

```xml
${environment:variable=TEMP}
${environment:variable=APPDATA}
${environment:variable=LOCALAPPDATA}
${environment:variable=PROGRAMDATA}
${environment:variable=USERNAME}
${environment:variable=COMPUTERNAME}
```

### Пример: лог в `%LOCALAPPDATA%`

```xml
<target xsi:type="File"
        name="file"
        fileName="${environment:variable=LOCALAPPDATA}/MyApp/logs/app.log"
        layout="${longdate}|${level}|${message}" />
```

Фактически:

```
C:\Users\Andrey\AppData\Local\MyApp\logs\app.log
```

* * *

2️⃣ Через SpecialFolder (рекомендуется 👍)
------------------------------------------

Это **более надежно**, чем environment variables:

```xml
${specialfolder:folder=LocalApplicationData}
${specialfolder:folder=ApplicationData}
${specialfolder:folder=CommonApplicationData}
${specialfolder:folder=Desktop}
${specialfolder:folder=MyDocuments}
```

### Пример (идеально для пользовательских логов)

```xml
fileName="${specialfolder:folder=LocalApplicationData}/MyApp/logs/app.log"
```

Соответствие:

| Folder | Реальный путь |
| --- | --- |
| `LocalApplicationData` | `%LOCALAPPDATA%` |
| `ApplicationData` | `%APPDATA%` |
| `CommonApplicationData` | `%PROGRAMDATA%` |

* * *

3️⃣ Свои переменные окружения
-----------------------------

### Установка переменной (один раз)

```bat
setx MYAPP_LOG_DIR "D:\Logs\MyApp"
```

### Использование в NLog

```xml
fileName="${environment:variable=MYAPP_LOG_DIR}/app.log"
```

* * *

4️⃣ Условная логика (если переменной нет)
-----------------------------------------

```xml
fileName="${environment:variable=MYAPP_LOG_DIR:whenEmpty=${specialfolder:folder=LocalApplicationData}/MyApp}/app.log"
```

📌 **Best practice**  
Если администратор задал переменную — используем её, иначе fallback в профиль пользователя.

* * *

5️⃣ Переменные NLog (глобально)
-------------------------------

```xml
<variable name="LogRoot"
          value="${specialfolder:folder=LocalApplicationData}/MyApp/logs" />
```

Использование:

```xml
fileName="${var:LogRoot}/app.log"
```

Можно комбинировать:

```xml
<variable name="LogRoot"
          value="${environment:variable=MYAPP_LOG_DIR:whenEmpty=${specialfolder:folder=LocalApplicationData}/MyApp/logs}" />
```

* * *

6️⃣ Разделение по пользователю / машине
---------------------------------------

```xml
fileName="${specialfolder:folder=LocalApplicationData}/MyApp/logs/${machinename}/${username}/app.log"
```

или

```xml
fileName="${var:LogRoot}/${username}/app.log"
```

* * *

7️⃣ Для плагинов (nanoCAD / AutoCAD / MultiCAD)
-----------------------------------------------

❗ **Никогда не логируй в каталог установки CAD**  
✔ Используй:

```xml
${specialfolder:folder=LocalApplicationData}
${specialfolder:folder=CommonApplicationData}
```

Пример:

```xml
<variable name="LogRoot"
          value="${specialfolder:folder=LocalApplicationData}/nanoCAD/plugins/MyPlugin/logs" />
```

* * *

8️⃣ Проверка и отладка путей
----------------------------

```xml
<target xsi:type="Console"
        layout="LogPath=${var:LogRoot}" />
```

или временно:

```xml
layout="File=${filename}"
```

* * *

🧠 Рекомендованная схема (итог)
-------------------------------

```xml
<variable name="LogRoot"
          value="${environment:variable=MYAPP_LOG_DIR:
                  whenEmpty=${specialfolder:folder=LocalApplicationData}/MyApp/logs}" />

<target xsi:type="File"
        name="file"
        fileName="${var:LogRoot}/app-${shortdate}.log"
        archiveEvery="Day"
        layout="${longdate}|${level}|${logger}|${message}${exception}" />
```

* * *

Если хочешь — могу:

*   подобрать **идеальную схему именно под nanoCAD 23/26**
*   сделать **dev/prod** пути
*   показать, как **переопределять путь из кода**
*   совместить **CSV + JSON** в этих каталогах

## Prompt:
ббб

## Response:
Сообщение не содержит запроса.

Уточни, что именно нужно:

*   продолжить тему **NLog и путей логов**;
*   разобрать **конкретный конфиг**;
*   показать **пример из кода**;
*   или это было отправлено случайно.



---
Powered by [ChatGPT Exporter](https://www.chatgptexporter.com)