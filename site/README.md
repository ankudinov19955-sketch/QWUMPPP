# QWUMPPP — локальный сайт

## Быстрый старт

```bash
cd /workspace
python3 -m http.server 8080
```

Открыть:

- http://127.0.0.1:8080/site/ — хаб
- http://127.0.0.1:8080/site/plans.html — свап-планы
- http://127.0.0.1:8080/site/book.html — книга запуска
- http://127.0.0.1:8080/site/admin/ — админка

Пароль админки: `qwumppp`

## Что было сломано

Файл `QWUMPPP_WEB` без расширения `.html` отдавался Python HTTP-сервером как `application/octet-stream`, из‑за чего браузер показывал пустую страницу. Теперь рабочие страницы лежат в `site/` с корректными расширениями. Корневой `QWUMPPP_WEB.html` редиректит на планы.
