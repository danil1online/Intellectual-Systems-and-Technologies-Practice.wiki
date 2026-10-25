# Конфигурация

## Переменные `.env`

| Переменная | Описание | По умолчанию |
|---|---|---|
| `JUPYTERHUB_PORT` | Порт JupyterHub | `8000` |
| `DASHBOARD_PORT` | Порт Dashboard | `9000` |
| `LLM_MENTOR_TYPE` | Тип LLM для ментора | `local` |
| `LLM_MENTOR_BASE_URL` | Endpoint LLM ментора | `http://llm:8080/v1` |
| `LLM_MENTOR_API_KEY` | API ключ для ментора | `local-api-key` |
| `LLM_MENTOR_MODEL` | Модель для ментора | `gpt-4o` (для openai) / имя GGUF (для local) |
| `LLM_CI_TYPE` | Тип LLM для CI/CD | `local` |
| `LLM_CI_BASE_URL` | Endpoint LLM CI/CD | `http://llm:8080/v1` |
| `LLM_CI_API_KEY` | API ключ для CI/CD | `local-api-key` |
| `LLM_CI_MODEL` | Модель для CI/CD | `gpt-4o` (для openai) / имя GGUF (для local) |
| `LLM_USE_LOCAL` | Использовать локальную LLM | `true` |
| `GITLAB_ROOT_PASSWORD` | Пароль GitLab root | auto-generated |
| `GITLAB_EXTERNAL_URL` | Внешний URL GitLab | `http://localhost` (или `http://<server-ip>`) |
| `GGUF_PATH` | Путь к GGUF (legacy-профиль LLM) | `/models/model.gguf` |
| `LECTURER_01_PASSWORD` | Пароль лектора 1 (GitLab-юзер `lecturer_1`) | auto-generated |
| `LECTURER_02_PASSWORD` | Пароль лектора 2 (GitLab-юзер `lecturer_2`) | auto-generated |
| `LANGFLOW_PORT` | Порт веб-интерфейса Langflow | `7860` |
| `EMBEDDINGS_PORT` | Порт OpenAI-совместимого сервера эмбеддингов | `8021` |
| `LANGFLOW_SECRET` | JWT-секрет Langflow | auto-generated |
| `LANGFLOW_SSRF_ALLOWED_HOSTS` | Хосты, доступные Langflow (SSRF-allowlist); сюда же добавляется хост LLM для Pr_29–Pr_31 (`llm` или внешний IP) | `llm,istp-embeddings,<IP>` |
| `GITLAB_HOST` | IP/домен GitLab (SSH-доступ) | `localhost` (или `<server-ip>`) |
| `GITLAB_ADMIN_TOKEN` | Root-токен GitLab API | `glpat-placeholder` (авто-выставляется `init_gitlab.sh`) |
| `GRADE_CONCURRENCY` | Число параллельных CI-job'ов у Runner'а. **1** — рекомендовано: LLM-инференс последовательный, concurrency > 1 создаёт очередь на LLM и вызывает `grader timeout` | `1` |

> Все пароли генерируются при запуске `setup.sh`. Просмотр после установки: `cat .env | grep -E "GITLAB_ROOT_PASSWORD|LECTURER_"`. Пароли Langflow — в `credentials.env` (`LANGFLOW_SUPERUSER_PASSWORD`).

## docker-compose profile

Профили LLM взаимозаменяемы — используется только один.

```bash
# Без LLM (OpenAI API)
docker compose up -d

# С локальной LLM — GigaChat3.1 (рекомендуется для ментора)
docker compose --profile local-llm-gigachat up -d

# С локальной LLM — Qwen2.5-3B (легче, подходит для CI/CD)
docker compose --profile local-llm-qwen up -d

# legacy-профиль (требует GGUF модель в Docker volume)
docker compose --profile local-llm up -d

# Остановить все сервисы (включая LLM)
docker compose --profile local-llm-gigachat down -v

# Остановить только LLM
docker compose --profile local-llm-gigachat down llm-gigachat
# или
docker stop llm && docker rm llm
docker compose down
```

> **Важно:** Профили `local-llm-gigachat` и `local-llm-qwen` используют образы с встроенными моделями. Образы доступны в GHCR:
> ```bash
> # Вариант 1: setup.sh сам загрузит образы при запуске
> # Вариант 2: загрузить вручную
> docker pull ghcr.io/danil1online/istp-llm-gigachat:latest
> docker tag ghcr.io/danil1online/istp-llm-gigachat:latest istp-llm-gigachat:latest
> # или
> docker pull ghcr.io/danil1online/istp-llm-qwen:latest
> docker tag ghcr.io/danil1online/istp-llm-qwen:latest istp-llm-qwen:latest
> # Вариант 3: собрать локально (если нет доступа к GHCR)
> docker build -f llm/Dockerfile.gigachat -t istp-llm-gigachat:latest .
> docker build -f llm/Dockerfile.qwen -t istp-llm-qwen:latest .
> ```

## Остановка GitLab (важно)

В `docker-compose.yml` для сервиса `gitlab` задан `stop_grace_period: 5m` — этого хватает postgres на чистое завершение. При остановке **не используйте** `--timeout 10`/force-kill: неконтролируемое завершение postgres приводит к длительному crash recovery при следующем старте (см. [Troubleshooting](Troubleshooting)).
