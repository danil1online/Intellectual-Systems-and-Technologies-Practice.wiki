# Использование комплекса

## Студентом

### Пошаговый алгоритм

```
Шаг 1. Регистрация
  └→ Открыть JupyterHub: http://<IP>:8000
  └→ Нажать "Sign Up" → Register → student_<группа>_<номер>
  └→ Войти с теми же данными

Шаг 2. Пароль для Git-клиента
  └→ Открыть GitLab: http://<IP>
  └→ Зарегистрироваться через форму Sign up (или войти через JupyterHub если логин совпадает)
  └→ GitLab → Settings (иконка профиля) → Password
  └→ Установить пароль
  └→ Теперь git clone/push/pull по HTTP работает

Шаг 3. Клонирование проекта
  └→ Терминал JupyterLab: git clone http://<IP>/students/project.git
  └→ Или: git clone https://oauth2:<PAT>@<IP>/students/project.git

Шаг 4. SSH-ключ (опционально)
  └→ JupyterLab Terminal → ssh-keygen -t ed25519 -C student@pc
  └→ GitLab → Settings → SSH Keys → добавить ключ
  └→ Использовать: git clone git@gitlab.<IP>:students/project.git

Шаг 5. Практическая 1 (Git)
  └→ Fork students/project → clone → CLI-операции
  └→ Отчёт: Pr_1_<группа>_<номер>.md → reports/ → git push
  └→ LLM_Help.ipynb → reports/practice1/

Шаг 6. Практические 2+ (ipynb)
  ├── ИИ-Ментор: %%ask_mentor в ячейках
  ├── Отчёт: practiceN.ipynb → git push
  └── CI/CD: Runner автоматически оценивает (0-5)

Шаг 7. Графические практики Pr_29–31 (Langflow)
  ├── Открыть Langflow: http://<IP>:7860
  ├── Собрать flow по методичке, проверить работу
  ├── Экспорт flow (кнопка Export) → reports/Pr_<N>/Pr_<N>_<имя>.json
  ├── Отчёт: reports/Pr_<N>/Pr_<N>_report.md (+ ответы на 5 контрольных вопросов)
  └── git push + .grade-trigger → автооценка
```

### Пример работы с ИИ-Ментором

```python
# SMART запрос (поощрение)
%%ask_mentor
Вот мой код сортировки:
def bubble_sort(arr):
    n = len(arr)
    for i in range(n):
        for j in range(0, n-i-1):
            if arr[j] > arr[j+1]:
                arr[j], arr[j+1] = arr[j+1], arr[j]
    return arr
# Правильно ли я реализовал сложность O(n²)?

# Результат:
# 🤖 Ментор: Отлично, что вы приложили рабочий код!
# Да, это корректная реализация пузырьковой сортировки со сложностью O(n²).
# ✅ Запрос классифицирован как SMART — правильное использование ИИ!

# LAZY запрос (штраф)
%%ask_mentor
Напиши мне функцию сортировки QuickSort

# Результат:
# 🤖 Ментор: Я не буду писать за вас. Попробуйте реализовать
# сами. Подсказка: QuickSort использует принцип "разделяй и властвуй".
# ⚠️ Системой зафиксирован LAZY-запрос. Баллы могут быть снижены.
```

## Преподавателем

### Мониторинг в реальном времени

1. Открыть Dashboard: `http://<server-ip>:9000`
2. Смотреть LAZY/SMART ratio по студентам
3. Фильтровать по студенту, практике, дате, времени
4. Экспортировать CSV для отчётов

### Проверка CI/CD

1. Открыть проект студента в GitLab
2. Перейти в **CI/CD → Pipelines**
3. Посмотреть результат job'а `grade` (status + лог)
4. Скачать артефакт `ai_report.json`

### Просмотр логов

```bash
# Все запросы конкретного студента (персональный файл)
tail -f /home/student_pia_01/.logs/grading_log.json

# LAZY запросы конкретного студента
grep '"LAZY"' /home/student_pia_01/.logs/grading_log.json

# Основная таблица (через dashboard API)
curl http://<IP>:9000/api/results

# Счёт (через dashboard API)
curl http://<IP>:9000/api/stats
```

### Операции с оценками

- **Переоценка всех отчётов / смена LLM-модели** — см. [CI-CD-Regrade](CI-CD-Regrade).
- **Неполадки** — см. [Troubleshooting](Troubleshooting).
