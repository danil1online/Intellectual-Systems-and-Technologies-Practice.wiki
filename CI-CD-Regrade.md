# Переоценка и смена модели

Как пересчитать оценки существующих отчётов (после смены LLM-модели, обновления спеков или фикса оценщика) без повторных push'ей студентов.

## Когда нужна переоценка

- Сменилась LLM-модель для CI (например, qwen → GigaChat);
- Обновлены спеки `practice_specs.py` / эталонные отчёты;
- Исправлен баг в оценщике (`grading_common.py`, `grade_*.py`).

## Механизм кэша

Ключ кэша = `(file_sha, requirement_sha, GRADER_VERSION)`. Чтобы пересчитать **все** оценки, достаточно сменить константу `GRADER_VERSION` в `runner/scripts/grading_common.py` (например, `"v7-gigachat-json"`) и пересобрать образ `istp-ci:latest`:

```bash
cd /path/to/repo
docker build -f runner/Dockerfile.python310 -t istp-ci:latest .
# при необходимости — публикация для чистых установок:
docker tag istp-ci:latest ghcr.io/danil1online/istp-ci:latest && docker push ghcr.io/danil1online/istp-ci:latest
```

После этого любой новый запуск пайплайна пересчитает отчёты заново (кэш по старой версии не сработает).

## Смена модели во всех проектах

Скрипт `scripts/update_ci_llm_model.py` обновляет `LLM_CI_MODEL` (и job-level `timeout: 90m`) в `.gitlab-ci.yml` **всех** проектов GitLab. Студенческие проекты защищены (main: push=Maintainers), а root не всегда участник — скрипт сам временно снимает защиту ветки, пушит коммит и восстанавливает protection (try/finally).

Запуск с сервера стека:

```bash
cd /path/to/istp0808
set -a; source .env; set +a
python3 ../Intellectual-Systems-and-Technologies-Practice/scripts/update_ci_llm_model.py [новая_модель]
# модель по умолчанию: GigaChat3.1-10B-A1.8B-q4_K_M.gguf
```

Ожидаемый вывод: список проектов `✓ <ns>/project` + счётчики «Обновлено / Без изменений / Нет .gitlab-ci.yml».

## Запуск переоценки (триггер пайплайнов по API)

Для каждого студенческого проекта создаётся пайплайн на `main`. **Важно: тело запроса — строго JSON** (`Content-Type: application/json`); form-данные (`--data "ref=main"`) отклоняются с 400, т.к. контроллер ожидает параметр вложенный `pipeline[ref]`, который Rails оборачивает только для JSON-запросов.

```bash
TOK=$(grep '^GITLAB_ADMIN_TOKEN=' .env | cut -d= -f2)
for PID in $(curl -s -H "PRIVATE-TOKEN: $TOK" "http://localhost/api/v4/projects?per_page=100" \
     | python3 -c "import json,sys; [print(p['id']) for p in json.load(sys.stdin) if p['path_with_namespace'] != 'students/project']"); do
  curl -s -X POST -H "PRIVATE-TOKEN: $TOK" -H "Content-Type: application/json" \
    "http://localhost/api/v4/projects/$PID/pipeline" -d '{"ref":"main"}' \
    | python3 -c "import json,sys; d=json.load(sys.stdin); print(d.get('id'), d.get('status'))"
done
```

Успех — строки вида `128 created`. Ошибка — JSON с полем `errors` (см. [Troubleshooting](Troubleshooting#пайплайн-не-создаётся--400)).

## Права: root должен быть участником проектов

В GitLab 18 создание пайплайна на защищённой ветке проверяет `can_update_branch?` — нужен уровень Maintainer+ **как участник проекта**; админ инстанса без участия в проекте получает:

```
You do not have sufficient permission to run a pipeline on 'main'.
Please select a different branch or contact your administrator for assistance.
```

Это же ограничение даёт push 403 («not allowed to push into this branch»). Фикс — добавить root Owner'ом во все проекты (одна команда):

```bash
docker exec gitlab gitlab-rails runner '
root = User.find(1)
Project.all.each do |p|
  next if p.project_members.exists?(user_id: root.id)
  p.project_members.create!(user: root, access_level: ::Gitlab::Access::OWNER)
  puts "owner added: #{p.path_with_namespace}"
end
puts "done"
'
```

После этого push в защищённую `main` и триггер пайплайнов работают напрямую (unprotect/restore в скрипте выше остаётся страховкой).

## Мониторинг переоценки

Глобальный эндпоинт `GET /api/v4/jobs` в GitLab 18 **удалён** — статусы смотреть per-project:

```bash
TOK=$(grep '^GITLAB_ADMIN_TOKEN=' .env | cut -d= -f2)
for PID in $(curl -s -H "PRIVATE-TOKEN: $TOK" "http://localhost/api/v4/projects?per_page=100" \
     | python3 -c "import json,sys; [print(p['id']) for p in json.load(sys.stdin) if p['path_with_namespace'] != 'students/project']"); do
  curl -s -H "PRIVATE-TOKEN: $TOK" "http://localhost/api/v4/projects/$PID/pipelines?per_page=1" \
    | python3 -c "import json,sys; p=json.load(sys.stdin)[0]; print(p['id'], p['status'])"
done
```

Runner работает с `concurrent = 1` (LLM-инференс последовательный — параллельные job'а только создают очередь на LLM и вызывают `grader timeout`), поэтому полная переоценка потока (14 студентов × до 3 практик) идёт последовательно: ~1–1.5 часа в зависимости от скорости инференса. Успешно оценённые практики берутся из кэша и не нагружают LLM повторно. Лог конкретного job'а: `GET /api/v4/projects/:id/jobs/:job_id/trace`.

**Таймауты:** бюджет одной практики задаётся переменной CI `LLM_TIMEOUT_S` (по умолчанию в шаблоне `900`): потолок subprocess'а оценщика = `LLM_TIMEOUT_S + 60`, а HTTP-таймаут одного LLM-вызова — не меньше `max(600, LLM_TIMEOUT_S)`. Job-level `timeout: 90m` покрывает худший случай (3 практики × бюджет).
