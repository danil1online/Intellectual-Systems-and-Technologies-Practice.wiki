# Мультисистемный учебный комплекс с ИИ-ментором

Docker Compose-развёртывание полного учебного класса для курса «Интеллектуальные системы и технологии» с контролируемым ИИ-помощником, GitLab CI/CD автооценки и low-code платформой Langflow.

## Страницы Wiki

| Раздел | Содержание |
|---|---|
| [Installation](Installation) | Системные требования, полный setup.sh (шаги 0–11), ручная установка, повторная установка и режимы сохранения данных |
| [Services](Services) | Подробное описание всех сервисов: GitLab CE, JupyterHub, LLM-профили, Runner, Admin Dashboard |
| [AI-Mentor](AI-Mentor) | Магия `%%ask_mentor`, классификация LAZY/SMART, persona @mentor, логи, конфигурация LLM |
| [CI-CD](CI-CD) | Пайплайн автооценки, `.gitlab-ci.yml`, `auto_grade.py`, оценка MD/notebook/flow, практики Pr_29–31 |
| [CI-CD-Regrade](CI-CD-Regrade) | Переоценка отчётов и смена LLM-модели: `update_ci_llm_model.py`, GRADER_VERSION, триггер пайплайнов по API |
| [Dashboard](Dashboard) | Панель преподавателя: интерфейс, фильтры, REST API, CSV-экспорт |
| [Langflow](Langflow) | Графические практики Pr_29–Pr_31: сервисы, особенности развёртывания, автооценка flow |
| [Usage](Usage) | Пошаговые инструкции для студента и преподавателя |
| [Configuration](Configuration) | Все переменные `.env`, compose-профили LLM, образы из GHCR |
| [Troubleshooting](Troubleshooting) | Устранение неполадок: GitLab, Runner, LLM, Langflow, пайплайны |
| [Licensing](Licensing) | Лицензирование используемых ИИ-моделей и датасетов |

## Архитектура

```
┌────────────────────────────────────────────────────────────────┐
│             HOST (Linux, 32+ GB RAM)                           │
│                                                                │
│  Внешние порты:                                                │
│  GitLab:       80 (HTTP) / 2222 (SSH)                          │
│  JupyterHub:   8000 (по умолчанию)                             │
│  Dashboard:    9000 (по умолчанию)                             │
│  Langflow:     7860 (визуальный конструктор, Pr_29–Pr_31)      │
│  Embeddings:   8021 (OpenAI-совместимый /v1/embeddings)        │
│                                                                │
│  Internal bridge network:                                      │
│  ┌──────────┐ ┌──────────┐ ┌──────────────┐                    │
│  │ GitLab   │ │ Jupyter  │ │  Dashboard   │                    │
│  │  :80/22  │ │  :8000   │ │   (opt.)     │                    │
│  └──────────┘ └──────────┘ └──────────────┘                    │
│        │Local auth    │Local auth    │Basic Auth               │
│  ┌──────────┐ ┌──────────┐ ┌──────────────┐                    │
│  │ GitLab   │ │  LLM     │ │  Admin       │                    │
│  │ Runner   │ │ (opt.)   │ │  Dashboard   │                    │
│  └──────────┘ └──────────┘ └──────────────┘                    │
│  ┌──────────┐ ┌──────────┐ ┌──────────────┐                    │
│  │ Langflow │ │ Embedd.  │ │ User-home    │                    │
│  │   :7860  │ │   :8021  │ │ volumes      │                    │
│  └──────────┘ └──────────┘ └──────────────┘                    │
│                                                                │
│  Shared Volumes:                                               │
│    /shared/data        → материалы преподавателя               │
│    /shared/student-work→ репозитории студентов                 │
│    User homes          → ~/.logs/grading_log.json              │
└────────────────────────────────────────────────────────────────┘
```

**Базовые сервисы (6):** GitLab CE, GitLab Runner, JupyterHub, Admin Dashboard, Langflow, istp-embeddings. Плюс один из трёх взаимозаменяемых LLM-профилей (`llm`, `llm-gigachat`, `llm-qwen`) — см. [Configuration](Configuration).

## Быстрый старт

```bash
git clone https://github.com/danil1online/Intellectual-Systems-and-Technologies-Practice.git
cd Intellectual-Systems-and-Technologies-Practice
sudo chmod +x scripts/setup.sh
sudo ./scripts/setup.sh
```

Скрипт интерактивно задаст внешний адрес, порты JupyterHub/Dashboard, LLM для ментора и CI/CD (OpenAI API или встроенный образ GigaChat3.1 / Qwen2.5-3B) и SSH-ключ Runner'а. После установки выведет все доступы. Подробности — [Installation](Installation).

## Функционал

**Студентам:** саморегистрация в GitLab/JupyterHub, ИИ-ментор `%%ask_mentor` с классификацией LAZY/SMART, личный git-репозиторий, автоматическая CI/CD-оценка отчётов (Markdown, ipynb, flow JSON), визуальные практики на Langflow.

**Преподавателю:** единая панель мониторинга (оценки + LAZY/SMART по практикам), фильтры и CSV-экспорт, автооценка через CI/CD, группы студентов.

Подробности — [Usage](Usage), [Dashboard](Dashboard), [CI-CD](CI-CD).
