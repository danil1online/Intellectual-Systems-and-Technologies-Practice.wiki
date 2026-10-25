# Сервисы комплекса

## 1. GitLab CE

```yaml
Build: ./gitlab-custom   # FROM gitlab/gitlab-ce:18.10.4-ce.0 + patch (убран prometheus-client-mmap)
Ports: 80 (HTTP), 2222 (SSH)
Volumes: gitlab-config, gitlab-logs, gitlab-data
Stop grace period: 5m (безопасная остановка postgres — см. Troubleshooting)
```

**Роль:** SCM, CI/CD, файловое хранилище отчётов.

**Авторизация:** Встроенная саморегистрация (форма Sign up на странице входа).

**Группы:** `students` — для всех студенческих проектов; шаблонный проект `students/project`.

**SSH-порты:** `git@gitlab:2222` для SSH-доступа.

> **Важно (GitLab 18):** создание пайплайна на защищённой ветке требует прав Maintainer+ **в проекте**. Для административных операций (триггер пайплайнов, push в защищённые ветки) root должен быть участником проекта — setup/init добавляют его Owner'ом во все проекты. См. [CI-CD-Regrade](CI-CD-Regrade) и [Troubleshooting](Troubleshooting).

## 2. JupyterHub

```yaml
Image: ghcr.io/danil1online/istp-jupyterhub:latest   # prebuilt; сборка описана в Installation
Port: 8000 (по умолчанию)
Auth: NativeAuthenticator (саморегистрация)
Spawner: LocalProcessSpawner
```

**Ключевые компоненты:**
- **NativeAuthenticator** — саморегистрация пользователей, хранение паролей в БД
- **open_signup = True** — регистрация без одобрения администратора
- **LocalProcessSpawner** — создание отдельного Linux-пользователя и процесса для каждого студента
- **pre_spawn_hook** — создание системного пользователя, копирование шаблонов `.ipynb`, генерация SSH-ключей
- **Изоляция** — каждый студент имеет собственный `/home/{username}` с собственными правами

## 3. LLM (опционально, 3 взаимозаменяемых профиля)

**Профиль A — legacy (local-llm)**
```yaml
Build: ./llm (ghcr.io/ggml-org/llama.cpp:server-cuda12)
Port: 8080 (internal only, expose)
Volume: llm-models:/models
Model: model.gguf (загружается из volume)
Args: -ngl 99 -c 65536
```

**Профиль B — GigaChat (local-llm-gigachat)**
```yaml
Image: istp-llm-gigachat:latest (~7.5 ГБ)
Port: 8080 (internal only, expose)
Model: GigaChat3.1-10B-A1.8B-q4_K_M.gguf (встроена в образ, → /models/model.gguf)
Args: /usr/local/bin/start-server.sh (llama-server -ngl 99 -c 65536)
```

**Профиль C — Qwen (local-llm-qwen)**
```yaml
Image: istp-llm-qwen:latest (~3.5 ГБ)
Port: 8080 (internal only, expose)
Model: qwen2.5-3b-instruct-q4_k_m.gguf (встроена в образ, → /models/model.gguf)
Args: /usr/local/bin/start-server.sh (llama-server -ngl 99 -c 65536)
```

**Роль:** Локальный инференс LLM через OpenAI-совместимый API. Профили B и C взаимозаменяемы — используется только один образ с встроенной моделью. Вместо локального контейнера любой компонент (ментор, CI/CD, Langflow) может работать с внешним OpenAI-совместимым сервером (IP:port + ключ + имя модели).

**API Endpoints:**
```
POST /v1/chat/completions
POST /v1/embeddings   # только у отдельного сервиса istp-embeddings
GET  /v1/models
```

## 4. GitLab Runner

```yaml
Image: gitlab/gitlab-runner:alpine-v18.10.1
Docker (job): istp-ci:latest   # собран из runner/Dockerfile.python310 (Python 3.10 + скрипты)
Tags: istp-runner
Concurrent: 1   # GRADE_CONCURRENCY в .env; LLM-инференс последовательный — см. ниже
```

> **Почему concurrency = 1:** llama.cpp обрабатывает запросы по одному, поэтому два параллельных job'а не ускоряют инференс, а только создают очередь на LLM (каждый вызов в 2+ раза дольше → `grader timeout`). Последовательная обработка даёт каждому job'у полную пропускную способность модели.

**Роль:** CI/CD runner для авто-оценки. Image job'а — `istp-ci:latest` (`auto_grade.py` + `grade_md.py` + `grade_notebook.py` + `grade_flow.py` уже внутри, `pip install` в job не требуется).

**Пайплайн (шаблон `students/project`, подставляется из `.env` при инициализации):**
```yaml
stages:
  - grade

grade:
  stage: grade
  # LLM-оценка: до 3 практик × ретраи × длинные ответы модели (RAM-инференс)
  timeout: 90m
  tags:
    - istp-runner
  variables:
    GIT_STRATEGY: none
    LLM_CI_BASE_URL: "<из .env>"
    LLM_CI_API_KEY: "<из .env>"
    LLM_CI_MODEL: "<из .env>"
    # Бюджет одной практики на оценку (сек): потолок subprocess'а = LLM_TIMEOUT_S + 60.
    # LLM-сервер последовательный, при медленном инференсе вызовы занимают минуты.
    LLM_TIMEOUT_S: "900"
  before_script:
    - cd /
    - rm -rf /builds/${CI_PROJECT_PATH}
    - git clone --depth 20 http://job_token:${CI_JOB_TOKEN}@gitlab:80/${CI_PROJECT_PATH}.git /builds/${CI_PROJECT_PATH}
    - cd /builds/${CI_PROJECT_PATH}
  script:
    - python /runner/scripts/auto_grade.py
  after_script:
    - rm -rf /tmp/runner-*
  artifacts:
    paths:
      - ai_report.json
    expire_in: 30 days
  only:
    - main
```

> ⚠️ `timeout` — **job-level** ключ. Верхнеуровневый `timeout:` в корне `.gitlab-ci.yml` невалиден: GitLab трактует его как job без `script:` и отклоняет конфиг (pipeline creation → 400). Проверка конфига: `GET /api/v4/projects/:id/ci/lint`.

**Запуск оценки:** CI запускается на каждый push в `main`. Оценка срабатывает только при наличии файла `.grade-trigger` в репозитории — студенты создают его вручную в финальном действии каждой работы. Это предотвращает ложные оценки на промежуточных push. Job выполняется на образе `istp-ci:latest` (склонирование через `job_token`, `GIT_STRATEGY: none`).

## 5. Admin Dashboard

```yaml
Build: ./dashboard (Flask, python:3.10-slim)
Port: 9000
Refresh: ручная кнопка «↻ Обновить» (re-fetch на клиенте)
```

**Роль:** панель преподавателя — единая таблица оценок и LAZY/SMART-активности, CSV-экспорт. Интерфейс, фильтры и полный REST API — на странице [Dashboard](Dashboard).
