# Python · автоматизация и тестирование API

До разработки я работал инженером-метрологом. Там я сравнивал результаты измерений с требованиями к детали. В коде мне особенно интересно проверять, что происходит с данными, когда операция прерывается или выполняется дважды.

Ищу работу в Python-разработке, автоматизации и QA. Ниже — мои учебные и самостоятельные проекты. При разработке использую ИИ.

### Что произойдёт при повторном импорте?

[Запустить пример на Python и SQLite](https://github.com/Kolfetgee/ai-automation-portfolio#run-the-demos) · [Посмотреть тесты](https://github.com/Kolfetgee/ai-automation-portfolio/blob/main/tests/test_autoscout.py)

Первый запуск добавляет три записи, второй пропускает три совпадения. Если данные под тем же ID изменились, импорт отменяется. Пример работает без сторонних библиотек.

### Как проверить результат в браузере?

- **[Своя лавка](https://fullstack-500-production.up.railway.app/)** — купите товар, затем сверьте остаток на складе и запись в журнале операций. [FastAPI, PostgreSQL и React](https://github.com/Kolfetgee/fullstack-500)
- **[Список задач](https://kolfetgee.github.io/todo-list/)** — удалите задачу, отмените удаление и обновите страницу. [Сценарии Playwright](https://github.com/Kolfetgee/todo-list/tree/develop/e2e)

### Как отличить отказ базы от сбоя API?

[FastAPI и PostgreSQL в Docker Compose](https://github.com/Kolfetgee/compose-fastapi-postgre) · [Проверки отказа](https://github.com/Kolfetgee/compose-fastapi-postgre/blob/main/tests/test_health.py)

Маршрут `/` проверяет сам сервис. Маршрут `/db-check` выполняет запрос к PostgreSQL и возвращает HTTP 503, если подключиться не удалось.
