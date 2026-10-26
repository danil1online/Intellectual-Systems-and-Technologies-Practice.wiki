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

## A/B-тест промптов оценщика (`scripts/eval_prompts.py`)

Стенд для сравнения вариантов промпта LLM-оценки на живом сервере без изменения production. Варианты: **V0** — текущий production (эталон + отчёт + чеклист), **V1** — обрезанный эталон, **V2** — без эталона, **V3** — V1 + умная обрезка длинного отчёта (сохраняет начало и конец). Метрики: латентность, доля strict-JSON, `hallucinated` (LLM true + regex false — нейтрализуются AND-grounding, на баллы не влияют) и `undercounted` (LLM false + regex true — **реальная потеря баллов**).

```bash
cd /path/to/istp0808 && set -a; source .env; set +a
python3 ../Intellectual-Systems-and-Technologies-Practice/scripts/eval_prompts.py \
  --students student_ita_01 student_ita_03 student_ita_05 student_ita_06 \
  --practices 1 22 23 --variants V0 V1 V2 --cooldown 120
```

Результаты пишутся в JSONL (crash-safe, resume по ключам), сводка — `eval_summary.txt`.

### Результаты прогона (GigaChat3.1-10B-A1.8B, temperature=0, n=12 на вариант)

| var | strict% | under (потеря баллов) | halluc* |
|---|---|---|---|
| V0 (production) | 100% | **0** | 18 |
| V1 (обрезанный эталон) | 100% | **0** | 20 |
| V2 (без эталона) | 92% | **21** | 20 |
| V3 (=V1, n=1) | 100% | **0** | 2 |

\* нейтрализуются AND-grounding (`final = LLM AND regex`).

### Выводы

1. **Эталон обязателен для GigaChat**: без него (V2) модель системно «не видит» выполненные шаги Pr_23 — 3 из 4 студентов получили all-false по task'ам (в проде это 0/5 вместо 3/5). V2 отклонён.
2. **Обрезка эталона почти не помогает**: промпт экономит лишь −0…2.8% (эталон и так компактен), качество = V0.
3. **Production v8 оставлен без изменений** — баллы Pr_1=2/5, Pr_22=2/5, Pr_23=3/5 корректны, пересчёт не нужен.

### Нюанс: KV-кэш llama.cpp (APC)

llama-server кэширует префиксы по содержимому токенов и переиспользует их между запросами. Так как отчёты студентов практически идентичны (единая методичка), **первый** студент каждой практики оценивается «холодно» (Pr_1 ~60с, Pr_22 ~375с, Pr_23 ~550с), а последующие — за 9–20с. Это ускоряет серийную переоценку в проде, но **портит сравнение латентности** в A/B: быстрые ответы (< 25% медианы варианта) помечаются в сводке колонкой `cache?` и исключаются из статистики. Для чистых замеров варианты запускаются блоками с паузой (`--cooldown`).

## Контрольные вопросы были 0 баллов: причина и фикс (v9-answer-format)

Формула оценки вопроса: `question[j] = LLM_correct[j] AND present(j) AND keywords_ok(j)` (детерминированный grounding поверх булевых LLM). Nоль давал **не LLM**, а два слишком строгих regex'а детерминированного слоя (`runner/scripts/grading_common.py`):

1. `ANSWERS_BLOCK_RE` не находил блок ответов: студенты пишут **нумерованные** секции — «## 3. Контрольные вопросы», «## 5. Контрольные вопросы и ответы», «### 4. Ответы на контрольные вопросы» — а regex требовал заголовок без номера.
2. `ANSWER_ITEM_RE` принимал только «голые» пункты `1)` / `1.` / `1:`, тогда как студенты оформляли ответы заголовками `### 1. <вопрос>` и жирным `**1) <вопрос>**`.

Итог: блок не находился или пункты не парсились → `present=False` у всех вопросов → 0/2 независимо от LLM.

Фикс (коммит `3ae2059`, `GRADER_VERSION = v9-answer-format`):

- оба regex'а расширены под нумерованные секции и форматы `### N.` / `**N)**`;
- дублирующиеся номера секций после ответов («## 4. Вывод») отбрасываются fallback'ом `map_answer_items` («первое вхождение»);
- keywords в `practice_specs.py` расширены синонимами под парефразированные ответы (min=2 сохранён; ни один вопрос не содержит ≥2 своих keywords — чистое копирование вопроса не засчитывается).

Результат после переоценки (14/14 пайплайнов success): вопросы **5/5, 14/14, 6/6** у всех студентов, `question_score = 2.0`; итоговые баллы Pr_1: 2→4/5, Pr_22: 2→4/5, Pr_23: 3→5/5.
