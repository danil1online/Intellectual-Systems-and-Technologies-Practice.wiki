# Langflow и графические практики Pr_29–Pr_31

С 4-й волны практик в комплекс включена low-code платформа **Langflow 1.12.6** для визуального конструирования AI-систем. Три новые работы выполняются студентами в веб-интерфейсе Langflow, а отчёт — это Markdown + экспорт flow (JSON).

## Практики

| № | Название | Ключевые компоненты flow |
|---|---|---|
| **Pr_29** | Базовый чат с локальной LLM | Chat Input → Prompt Template → OpenAI (llama.cpp) → Chat Output; эксперимент с Temperature |
| **Pr_30** | Локальная RAG-система | Read File → Recursive Character Text Splitter → Embedding Model → Knowledge Base (векторное хранилище) → Prompt → LLM |
| **Pr_31** | NLPtoSQLtoNLP | Chat Input → Prompt (DDL-схема) → LLM → SQL Database (SQLite `students.db`) → Prompt → LLM → Chat Output |

## Сервисы

```yaml
langflow:          # istp-langflow:latest (FROM langflowai/langflow:1.12.6)
  Port: 7860       # веб-интерфейс для студентов (логин admin, пароль из credentials.env)
  Data: ./langflow/data → /app/data (ro): knowledge_base.txt, students.db
  Env: LANGFLOW_SECRET, LANGFLOW_SUPERUSER(_PASSWORD), LANGFLOW_SSRF_ALLOWED_HOSTS
       LANGFLOW_SQLITE_PRAGMAS (без WAL — см. особенности), LANGFLOW_DATABASE_URL
       HOME/LANGFLOW_CONFIG_DIR → /app/.langflow (writable; в образе HOME=/app/data — ro)
  Volume: langflow-data → /app/.langflow (БД, flow, кэш, knowledge bases)

istp-embeddings:  # OpenAI-совместимый сервер эмбеддингов (CPU, sentence-transformers)
  Port: 8021       # /v1/embeddings — модель paraphrase-multilingual-MiniLM-L12-v2 вшита в образ
```

## Особенности развёртывания

- **Данные Langflow вне read-only каталога** — в официальном образе `HOME=/app/data`, а `/app/data` смонтирован read-only (тестовые файлы); поэтому `HOME`, `LANGFLOW_CONFIG_DIR` и `LANGFLOW_KNOWLEDGE_BASES_DIR` переопределены на writable-том `/app/.langflow` (БД, кэш, `.gunicorn`, knowledge bases).
- **Администратор** — Langflow 1.12.6 требует учётные данные при старте: `LANGFLOW_SUPERUSER=admin` + сгенерированный `LANGFLOW_SUPERUSER_PASSWORD` (в `credentials.env`).
- **Embeddings отдельным сервисом** — llama-server не предоставляет `/v1/embeddings`, поэтому для RAG используется отдельный CPU-сервер с мультиязычной моделью.
- **SSRF**: в учебном контуре Langflow разрешены обращения только к хостам из `LANGFLOW_SSRF_ALLOWED_HOSTS` (по умолчанию `llm`, `istp-embeddings` + IP сервера); локальные sqlite-файлы разрешены (`LANGFLOW_RESTRICT_LOCAL_FILE_ACCESS=false`) для Pr_31.
- **LLM для Langflow** — setup.sh спрашивает, какой LLM указывать студентам в Base URL: LLM ИИ-Ментора, LLM CI/CD или внешний IP:PORT. Для локального контейнера это `http://llm:8080/v1` (у всех LLM-профилей один `container_name: llm`), для внешнего — его IP; этот хост автоматически добавляется в `LANGFLOW_SSRF_ALLOWED_HOSTS` при установке (без него Langflow заблокировал бы запросы). Выбранный адрес подставляется в методички `docs/Pr_29–31.md` (плейсхолдер `<IP_LLM>`) до копирования в шаблон студентов.
- **SQLite без WAL** — Langflow глобально применяет `sqlite_pragmas` к *каждому* sqlite-подключению процесса, включая БД студентов (компонент «SQL Database»). По умолчанию там `journal_mode=WAL`, а WAL пишет `-wal`/`-shm` рядом с файлом → на read-only маунте `/app/data` это `attempt to write a readonly database` (Pr_31). Поэтому `LANGFLOW_SQLITE_PRAGMAS` задан без `journal_mode`.
- **БД Langflow в volume** — по умолчанию основная БД (пользователи + flow) создаётся в каталоге пакета (слой контейнера) и теряется при пересоздании контейнера. `LANGFLOW_DATABASE_URL=sqlite:////app/.langflow/langflow.db` переносит её в volume `langflow-data`.

## Автоматическая оценка (Pr_29–Pr_31)

Отчёт студента = два файла:

```
reports/Pr_<N>/Pr_<N>_report.md    # описание работы + ответы на 5 контрольных вопросов
reports/Pr_<N>/Pr_<N>_<имя>.json   # экспорт flow из Langflow (кнопка Export)
```

Баллы (0–5) складываются из двух частей:

| Часть | Баллы | Метод |
|---|---|---|
| **Задание** (структура flow) | 0–3 | **Детерминированно** (`grade_flow.py`): наличие компонентов, ключевые параметры (Base URL, chunk_size, database_url), связность графа (упорядоченная достижимость по рёбрам). LLM не используется. |
| **Контрольные вопросы** (5 шт.) | 0–2 | LLM по MD-отчёту с анти-галлюцинационным grounding (наличие ответа + ключевые слова концепта) |

Сопоставление блоков в flow выполняется терпимо к версиям: алиасы — подстроки имени класса компонента или display_name (например, `openaimodel` ловит `OpenAIModelComponent`, но не `EmbeddingModelComponent`). Для отладки имён блоков после обновления Langflow:

```bash
python runner/scripts/debug_flow.py <экспорт.json> 30   # структура flow + сверка со спеком Pr_30
```

Эталонные flow (`runner/scripts/ideal_flows/pr{29..31}_ideal.json`) — реальные экспорты из UI Langflow 1.12.6 (образцовые решения); используются как эталон формата экспорта и для сверки при отладке (`debug_flow.py`).

## Проверка развёртывания Langflow-стека

```bash
docker compose ps langflow istp-embeddings
curl http://<IP>:8021/health                                   # embeddings
docker exec langflow curl -sf http://localhost:7860 > /dev/null && echo "langflow OK"
```
