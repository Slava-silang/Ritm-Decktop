# Проверки desktop

```sh
uv run --locked --no-sync pytest
uv run --locked --no-sync ruff check src tests scripts
uv run --locked --no-sync pytest tests/test_release_inputs.py -q
```

Тесты синхронизации устройств и их фикстуры исключены из этой копии.
GUI проверяется с временным профилем. Некоторым тестам клиентских подключений
нужны localhost или графическое окружение; настоящие аккаунты не требуются.
Проверка компиляции: сначала --prepare-only, затем check_prepared.py и --dry-run
по инструкции packaging/README.md. Это не заменяет запуск готового приложения
на чистой ОС. Windows проверяется отдельно.
