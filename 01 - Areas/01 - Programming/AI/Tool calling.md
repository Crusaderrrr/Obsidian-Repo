There is a loop in which all the requests are handled (**agentic loop**):

1. **Описание инструментов.** В каждом запросе к API Claude Code передаёт список инструментов: имя, описание и JSON Schema параметров. Это `Read`, `Edit`, `Write`, `Bash`, `Grep`, `Glob`, `WebFetch`, `Task` (сабагенты) и инструменты MCP-серверов.
2. **Ответ модели.** Вместо обычного текста модель возвращает блок `tool_use`, например `{name: "Bash", input: {command: "mvn test"}}`, и `stop_reason: "tool_use"`. Если вызовы не зависят друг от друга, их может быть несколько сразу, и тогда они идут параллельно.
3. **Проверка прав.** До выполнения Claude Code смотрит на правила allow/ask/deny из `settings.json` и на режим разрешений. Отсюда вопросы вида «Разрешить выполнить `rm ...`?». Здесь же срабатывают хуки `PreToolUse`: твой скрипт может заблокировать или изменить вызов.
4. **Выполнение.** Claude Code запускает команду или читает файл, а затем вызывает хуки `PostToolUse`.
5. **Результат.** Вывод возвращается модели как блок `tool_result`, вместе со всей историей диалога.
6. **Повтор.** Модель решает, что делать дальше. Цикл заканчивается, когда она отвечает обычным текстом без `tool_use`.

*Example*:
```
Ты:     почини падающий тест
Модель: tool_use → Bash("mvn test")
CLI:    tool_result → "UserServiceTest: expected 2, got 3"
Модель: tool_use → Read("UserService.java")
CLI:    tool_result → <код файла>
Модель: tool_use → Edit(... исправляет off-by-one ...)
CLI:    tool_result → "ok"
Модель: tool_use → Bash("mvn test")
CLI:    tool_result → "BUILD SUCCESS"
Модель: "Готово, ошибка была в цикле"  ← нет tool_use, цикл заканчивается
```
