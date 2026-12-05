# Page Analyzer

[![Hexlet check](https://github.com/adakhor/page-analyzer/actions/workflows/hexlet-check.yml/badge.svg)](https://github.com/adakhor/page-analyzer/actions/workflows/hexlet-check.yml)
[![Lint](https://github.com/adakhor/page-analyzer/actions/workflows/my_workflow.yml/badge.svg)](https://github.com/adakhor/page-analyzer/actions/workflows/my_workflow.yml)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=kamusia_python-project-83&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=kamusia_python-project-83)

**Page Analyzer** — веб-сервис для проверки доступности сайта и его основных SEO-данных. Он проверяет главную страницу и сохраняет HTTP-статус, тег `<title>`, первый заголовок `<h1>` и метаописание. История проверок помогает отслеживать изменения при SEO-оптимизации сайта.

## Стек

Python, Flask, PostgreSQL и Beautiful Soup.

## Локальный запуск

Нужны Python 3.12+, `uv` и PostgreSQL. Создай пустую базу и добавь в `.env` строку подключения `DATABASE_URL` и свой локальный `SECRET_KEY`.

```dotenv
DATABASE_URL=postgresql://user:password@localhost:5432/page_analyzer
SECRET_KEY=replace-with-your-local-key
```

Примени схему к пустой базе. Файл `database.sql` пересоздаёт таблицы.

```bash
uv sync
psql "postgresql://user:password@localhost:5432/page_analyzer" -f database.sql
uv run flask --debug --app page_analyzer:app run
```

Открой [локальную страницу](http://127.0.0.1:5000/), добавь URL и запусти проверку.

[Демо на Render](https://python-project-83-sqza.onrender.com) · [Проект курса Python-разработчика на Хекслете](https://hexlet.io/programs/python)
