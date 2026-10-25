# Устранение неполадок

## GitLab не стартует

```bash
# GitLab требует 2-3 минуты на первый запуск
docker logs gitlab

# Проверка базы данных
docker exec gitlab gitlab-rake db:status
```

**Длительный crash recovery после неконтролируемого останова.** Если сервер перезагрузили или GitLab остановили принудительно (force-kill, `down` с коротким grace period), postgres при следующем старте выполняет восстановление: в логе видно `database system was interrupted` → `syncing data directory (fsync)`. На диске RAID это может занимать **десятки минут**.

Симптом «зацикливания»: контейнер падает с exit 1 каждые ~30–40 секунд, reconfigure выдаёт `Exhausted service checks and database is still not available` — каждый цикл убивает postgres посреди recovery.

**Что делать:** НЕ убивать и НЕ перезапускать контейнер — дождаться завершения recovery (один успешный прогон делает данные консистентными, следующие старты занимают секунды). В `docker-compose.yml` для gitlab задан `stop_grace_period: 5m`, чтобы при штатной остановке postgres завершался чисто.

## Инициализация GitLab упала (401 / «не удалось создать группу students»)

Скрипт `init_gitlab.sh` идемпотентен — после устранения причины достаточно перезапустить его без полной переустановки:

```bash
bash scripts/init_gitlab.sh
```

Типичные причины: Rails в контейнере ещё поднимался при первом обращении (`gitlab-rails runner` занимает ~45–60 с) или GitLab не был полностью готов. Скрипт сам повторяет получение root-токена 3 раза (timeout 240 с); если установка прервалась на этом шаге, остальные сервисы уже запущены — доведите установку перезапуском `init_gitlab.sh`, а недостающие сервисы поднимите через `docker compose up -d <сервис>`.

## JupyterHub не входит

```bash
# Проверка логов
docker logs jupyterhub

# Проверка статуса контейнера
docker inspect --format='{{.State.Status}}' jupyterhub
```

## Runner не запускает jobs

```bash
# Проверка регистрации
docker exec gitlab-runner gitlab-runner verify

# Логи: успешное опрашивание — POST /api/v4/jobs/request → 204
docker logs gitlab-runner --tail 30

# Проверка SSH-ключа
ls -la shared/data/runner-keys/

# Проверка known_hosts
docker exec gitlab-runner cat ~/.ssh/known_hosts
```

> ⚠️ **GitLab 18:** глобальный `GET /api/v4/runners` может возвращать пустой список даже при живых раннерах (изменение API). Живость проверять по `docker logs gitlab-runner` (204 на jobs/request) или через rails console:
> ```bash
> docker exec gitlab gitlab-rails runner 'Ci::Runner.all.each { |r| puts "#{r.id} #{r.description} contacted=#{r.contacted_at}" }'
> ```

## Пайплайн не создаётся / 400

`POST /api/v4/projects/:id/pipeline` возвращает 400 с JSON `{"errors":[...]}`. Диагностика по порядку:

**1. Конфиг CI инвалиден** — проверить lint (покажет точную ошибку):
```bash
curl -s -H "PRIVATE-TOKEN: $TOK" "http://localhost/api/v4/projects/<id>/ci/lint" | python3 -m json.tool
```
Частая причина: верхнеуровневый `timeout:` в корне `.gitlab-ci.yml` (GitLab трактует его как job без `script:`) — должен быть внутри job.

**2. Не хватает прав на защищённую ветку:**
```
You do not have sufficient permission to run a pipeline on 'main'.
Please select a different branch or contact your administrator for assistance.
```
Создание пайплайна на protected-ветке требует Maintainer+ **как участника проекта**; админ инстанса без участия в проекте не проходит проверку. Фикс — добавить root Owner'ом (см. [CI-CD-Regrade](CI-CD-Regrade#права-root-должен-быть-участником-проектов)).

**3. Неправильный формат запроса.** Тело — строго JSON:
```bash
curl -s -X POST -H "PRIVATE-TOKEN: $TOK" -H "Content-Type: application/json" \
  "http://localhost/api/v4/projects/<id>/pipeline" -d '{"ref":"main"}'
```
Form-данные (`--data "ref=main"` без Content-Type) отклоняются с 400: контроллер ожидает `pipeline[ref]`, который Rails оборачивает только для JSON.

## Оценки 0 с feedback «grader timeout (Ns)»

В логе job'а строка `⏱ grader timeout after Ns` — subprocess оценщика (`grade_md.py`/`grade_notebook.py`) не уложился в потолок `LLM_TIMEOUT_S + 60` секунд на практику.

**Причины и исправления (по частоте):**
1. **Параллельные job'а делят один LLM-сервер.** llama.cpp обрабатывает запросы по одному: при `concurrent > 1` каждый вызов встаёт в очередь другого job'а и занимает в 2+ раза больше времени. Фикс: `concurrent = 1` в `shared/data/runner-config/config.toml` (+ рестарт `gitlab-runner`) и `GRADE_CONCURRENCY=1` в `.env`.
2. **Маленький бюджет `LLM_TIMEOUT_S`.** Переменная задаётся в variables job'а `.gitlab-ci.yml` (шаблон: `900`). При медленном инференсе (RAM-офлоад модели, длинные отчёты) поднять до `1800` скриптом `update_ci_llm_model.py` или правкой шаблона.
3. **Медленный LLM-сервер.** Проверить нагрузку: `curl http://<LLM_IP>:<port>/v1/models` должен отвечать быстро; холодные запросы (первые после простоя) занимают минуты.

**Важно:** timeout-оценка (score 0) **записывается в кэш Dashboard** и при следующем прогоне не пересчитается автоматически. Чтобы пересчитать такие практики — сменить `GRADER_VERSION` в `runner/scripts/grading_common.py`, пересобрать `istp-ci:latest` и перезапустить пайплайны (см. [CI-CD-Regrade](CI-CD-Regrade)).

## LLM не отвечает

```bash
# Проверка контейнера
docker logs llm

# Проверка модели
docker exec llm ls -la /models/

# Проверка API
curl http://llm:8080/v1/models
```

Для внешнего OpenAI-совместимого сервера — проверить доступность `http://<IP>:<port>/v1/models` с сервера стека и правильность `LLM_*_BASE_URL`/`API_KEY`/`MODEL` в `.env`.

## LLM-образ не найден

```bash
# Проверка установленного образа
docker image inspect istp-llm-gigachat:latest
# или
docker image inspect istp-llm-qwen:latest

# Загрузка с GHCR (если есть доступ к интернету)
docker pull ghcr.io/danil1online/istp-llm-gigachat:latest
docker tag ghcr.io/danil1online/istp-llm-gigachat:latest istp-llm-gigachat:latest
# или
docker pull ghcr.io/danil1online/istp-llm-qwen:latest
docker tag ghcr.io/danil1online/istp-llm-qwen:latest istp-llm-qwen:latest

# Сборка образа (если нет доступа к GHCR)
docker build -f llm/Dockerfile.gigachat -t istp-llm-gigachat:latest .
# или
docker build -f llm/Dockerfile.qwen -t istp-llm-qwen:latest .

# Перезапуск с правильным профилем
docker compose --profile local-llm-gigachat up -d
# или
docker compose --profile local-llm-qwen up -d
```

## Dashboard не показывает логи

```bash
# Проверка логов студента (персональные файлы)
ls -la /home/{user}/.logs/grading_log.json

# Проверка агрегации через dashboard
docker exec admin-dashboard ls -la /home/*/.logs/grading_log.json

# Проверка формата
head -5 /home/{user}/.logs/grading_log.json
```

## Langflow / Embeddings не работают

```bash
# Логи сервисов
docker logs langflow | tail -30
docker logs istp-embeddings | tail -10

# Проверка здоровья
curl http://<IP>:8021/health          # embeddings: {"status":"ok","ready":true}
docker exec langflow curl -sf http://localhost:7860 > /dev/null && echo "langflow OK"

# Компоненты/палитра не обновляются после правок Dockerfile — пересобрать образ
docker build -f langflow/Dockerfile -t istp-langflow:latest langflow/
docker compose up -d --force-recreate langflow

# Langflow не подключается к LLM («Could not connect to the OpenAI-compatible endpoint»):
#  - http://llm:8080/v1 — нет локального LLM-контейнера: docker compose --profile local-llm-qwen up -d llm-qwen
#  - внешний IP — хост не в LANGFLOW_SSRF_ALLOWED_HOSTS (.env): добавить IP и перезапустить langflow
docker compose up -d langflow

# Pr_31: «attempt to write a readonly database» — компонент SQL Database читает БД с ro-маунта,
# а глобальный listener Langflow пытается включить WAL (пишет -wal рядом с файлом).
# Проверьте, что LANGFLOW_SQLITE_PRAGMAS в compose задан БЕЗ journal_mode (см. раздел Langflow)
```

## Full restart

```bash
# Остановить всё (включая LLM в выбранном профиле)
docker compose --profile local-llm-gigachat down -v

# Очистить volumes (⚠️ удалит все данные!)
docker volume prune -f

# Перезапустить
sudo ./scripts/setup.sh
```

## Остановка LLM

```bash
# Для профиля GigaChat:
docker compose --profile local-llm-gigachat down llm-gigachat
# Для профиля Qwen:
docker compose --profile local-llm-qwen down llm-qwen
# Для legacy-профиля:
docker compose --profile local-llm down llm

# Ручная остановка (универсально)
docker stop llm && docker rm llm
```

## Health check

```bash
bash scripts/healthcheck.sh

# Ручная проверка каждого сервиса
docker compose ps
docker compose logs --tail=20
```
