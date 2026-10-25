# ИИ-Ментор

Контролируемый ИИ-помощник в JupyterLab: помогает студенту, но классифицирует каждый запрос — «ленивые» (LAZY) фиксируются как штраф, самостоятельные (SMART) — как поощрение.

## Магическая команда `%%ask_mentor`

```python
%%ask_mentor
Я пытаюсь написать цикл для сортировки, вот мой код:
def sort_list(arr):
    for i in range(len(arr)+1):
        min_idx = i
        ...
Почему возникает IndexError?
```

## Как работает

```
Студент → %%ask_mentor → LLM → Классификация
                        │     ├─ LAZY (штраф)
                        │     └─ SMART (поощрение)
                        │
                        ├→ /home/{user}/.logs/grading_log.json
                        └→ Ответ студенту
```

## Системный промпт ментора

```python
SYSTEM_PROMPT = """Ты — строгий ментор по программированию.
Классифицируй запрос студента:
1. "LAZY": просит готовый код без усилий.
2. "SMART": размышляет, прикрепляет свой ошибочный код.
Отвечай СТРОГО в формате JSON:
{"category": "LAZY"|"SMART", "penalty": true|false, 
 "reason": "...", "assistant_response": "..."}"""
```

## Лог-файл (JSON Lines)

Каждый запрос пишется в персональный файл студента `/home/{username}/.logs/grading_log.json` — Dashboard агрегирует их в единую таблицу:

```json
{"timestamp": "2025-09-15T14:30:00", "student": "student_pia_01", "prompt": "...", "category": "SMART", "penalty": false, "reason": "Студент приложил свой код и спросил про ошибку"}
{"timestamp": "2025-09-15T14:35:00", "student": "student_pia_01", "prompt": "...", "category": "LAZY", "penalty": true, "reason": "Просит написать весь код"}
```

## AI Persona @mentor

Помимо ячейковой магии, студенты могут использовать чат Jupyter-AI с персонажем:

```
@mentor Как мне решить задачу 3?
```

Персона регистрируется через `persona_mentor.py` с жёстко заданным системным промптом.

## Конфигурация LLM

Через переменные окружения в `.env`:

```bash
# Для ментора
LLM_MENTOR_TYPE=local           # или "openai"
LLM_MENTOR_BASE_URL=http://llm:8080/v1
LLM_MENTOR_API_KEY=local-api-key

# Для CI/CD
LLM_CI_TYPE=local
LLM_CI_BASE_URL=http://llm:8080/v1
LLM_CI_API_KEY=local-api-key
```

Для внешнего OpenAI-совместимого сервера `*_TYPE=openai`, `*_BASE_URL=http://<IP>:<port>/v1`, `*_API_KEY=<ключ>`, `*_MODEL=<имя модели>`. Полная таблица переменных — [Configuration](Configuration).
