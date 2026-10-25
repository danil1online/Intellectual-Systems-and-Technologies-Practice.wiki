# GitLab CI/CD — автоматическая оценка

## Структура пайплайна

```
┌─────────────────────────────────────────────┐
│  Студент пушит отчёт в main + .grade-trigger │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
          ┌────────────────┐
          │  CI/CD Trigger │
          └───────┬────────┘
                  │
                  ▼
          ┌────────────────┐
          │  Runner Job    │
          │  1. Clone      │
          │  2. Execute    │
          │  3. Grade      │
          │  4. Artifact   │
          └───────┬────────┘
                  │
                  ▼
          ┌────────────────┐
          │  LLM Review    │
          │  AI Report     │
          └────────────────┘
```

## .gitlab-ci.yml (студенческий)

Шаблон создаётся `scripts/init_gitlab.sh` в `students/project` и наследуется всеми студенческими проектами; значения `LLM_CI_*` подставляются из `.env`:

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

> ⚠️ `timeout` должен быть **внутри job**. Верхнеуровневый `timeout:` в корне файла GitLab трактует как job без `script:` → конфиг инвалиден → создание пайплайна падает с 400. Диагностика: `GET /api/v4/projects/:id/ci/lint`.

## Оценка ноутбука

`grade_notebook.py` проверяет:
1. **executes** — выполняется ли код без ошибок
2. **has_explanation** — есть ли поясняющие ячейки
3. **score** — оценка 0-5
4. **feedback** — детальный отзыв
5. **issues** — список проблем
6. **recommendations** — рекомендации

## Оценка Markdown-отчёта

`grade_md.py` (через общий слой `grading_common.py`) проверяет:
1. **Задания (tasks)** — детерминированная проверка по маркерам из спека (`practice_specs.py`) + подтверждение LLM; итог = ЛЛМ AND regex-маркер (анти-галлюцинационный grounding)
2. **Контрольные вопросы** — наличие ответа в отчёте + ключевые слова концепта + подтверждение LLM
3. **score** — оценка 0–5 (сумма частей), feedback/issues/recommendations

Спеки оценки (`runner/scripts/practice_specs.py`) покрывают Pr_1..Pr_31: для каждой практики заданы tasks с regex-маркерами и контрольные вопросы с ключевыми словами. Эталонные отчёты `runner/scripts/ideal_reports/` используются как few-shot примеры в промпте LLM.

## Auto-grade (CI/CD пайплайн)

`auto_grade.py` — запускается job'ом на `istp-ci:latest` при push в `main`:
1. Проверяет наличие `.grade-trigger` (иначе — skip)
2. **Student identity** = `CI_PROJECT_NAMESPACE` (fallback: `STUDENT_ID` → `CI_PROJECT_NAMESPACE` → `CI_PROJECT`/basename)
3. Собирает deliverables `Pr_<N>_*.{md,ipynb}` и flow-экспорт JSON для Pr_29–31 (N=1..31); требования — из `docs/Pr_<N>.md` и спеков `practice_specs.py`
4. Для каждой практики запускает `grade_md.py` / `grade_notebook.py` / `grade_flow.py` (score 0-5)
5. **Persist**: `POST /api/grade` → Dashboard пишет `/home/<student>/.grades/pr_<N>.json`
6. Debug-артефакт `ai_report.json` (в artifacts job'а)

**Кэш оценок:** результат кешируется по `(file_sha, requirement_sha, GRADER_VERSION)` — повторный push без изменений не вызывает новых LLM-вызовов. Смена `GRADER_VERSION` в `grading_common.py` инвалидирует весь кэш (см. [CI-CD-Regrade](CI-CD-Regrade)).

> 💡 Оценка запускается только при наличии `.grade-trigger` — студенты пушат промежуточные изменения без нагрузки на CI.

## Шаблон проекта

При создании группы `students` автоматически создаётся шаблонный проект `project` со структурой: `docs/`, `notebooks/`, `reports/`.

## Графические практики Pr_29–Pr_31

Оценка flow-экспортов из Langflow (`grade_flow.py`) и особенности развёртывания — на странице [Langflow](Langflow).
