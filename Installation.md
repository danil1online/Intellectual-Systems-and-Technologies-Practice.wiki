# Установка и развёртывание

## Системные требования

| Компонент | Минимум | Рекомендуется |
|---|---|---|
| **ОС** | Ubuntu 22.04 LTS | Ubuntu 22.04 / 24.04 |
| **RAM** | 24 GB | 32+ GB |
| **CPU** | 4 cores | 8+ cores |
| **GPU** | Не обязательно | NVIDIA GTX 1060+ (для локальной LLM) |
| **Диск** | 50 GB | 100+ GB |
| **Docker** | 24.0+ | 27+ |
| **Docker Compose** | v2.20+ | v2.29+ |

## Зависимости Docker-образов

### GitLab CE
```
Build: ./gitlab-custom (gitlab/gitlab-ce:18.10.4-ce.0 + patch)
RAM: ~4 GB
Ports: 80, 2222
```

### GitLab Runner
```
Image: gitlab/gitlab-runner:alpine-v18.10.1
RAM: ~100 MB
Mount: /var/run/docker.sock
```

### JupyterHub
```
Image: ghcr.io/danil1online/istp-jupyterhub:latest (base: python:3.10-slim)
Build: jupyterhub/Dockerfile (HF_TOKEN BuildKit secret, data.zip, Canada.xlsx)
Packages: jupyterhub, jupyterlab, nativeauthenticator, jupyter-ai
RAM: ~500 MB на спавн
```

### LLM (опционально, 3 взаимозаменяемых профиля)
```
Профиль 1 — legacy (local-llm):
  Base: ghcr.io/ggml-org/llama.cpp:server-cuda12
  Build: Dockerfile → start-server.sh, initialize.sh
  Volume: /models (GGUF модель)
  RAM: ~2 GB + VRAM

Профиль 2 — GigaChat (local-llm-gigachat):
  Image: istp-llm-gigachat:latest (~7.5 ГБ)
  Model: GigaChat3.1-10B-A1.8B (встроена в образ)
  RAM: ~2 GB + VRAM

Профиль 3 — Qwen (local-llm-qwen):
  Image: istp-llm-qwen:latest (~3.5 ГБ)
  Model: Qwen2.5-3B-Instruct (встроена в образ)
  RAM: ~2 GB + VRAM
```

### Admin Dashboard
```
Base: python:3.10-slim
Packages: flask, plotly, requests, python-dotenv, oauthenticator
RAM: ~50 MB
```

## Интерактивный setup.sh

Скрипт `scripts/setup.sh` выполняет последовательно:

```
ШАГ 0/11: Проверка портов и автоопределение сетевых параметров
  → Определение локального IP, VPN IP, подсети, шлюза

ШАГ 1/11: Внешний адрес сервера
  → http://<IP_или_домен>
  → Рекомендуется VPN IP при наличии VPN (amnezia WireGuard)

ШАГ 2/11: Порты сервисов
  → JupyterHub (по умолчанию 8000)
  → Dashboard (по умолчанию 9000)

ШАГ 3/11: Настройка LLM для ИИ-Ментора
  → Выбор: OpenAI API / Локальный контейнер
  → Если OpenAI: endpoint IP:port + API ключ + имя модели
  → Если локальный: выбор встроенного образа
    · [1] GigaChat3.1-10B-A1.8B (~6.1 ГБ, ~7.5 ГБ образ)
    · [2] Qwen2.5-3B-Instruct (~2.0 ГБ, ~3.5 ГБ образ)
  → Модель встроена в образ (не нужен путь к .gguf)

ШАГ 4/11: Настройка LLM для CI/CD
  → Выбор: OpenAI API / Локальный контейнер
  → Если ментор тоже локальный: предупреждение, один LLM-контейнер для обоих
  → Если ментор OpenAI, CI/CD локальный: выбор встроенного образа
    · [1] GigaChat3.1-10B-A1.8B (~6.1 ГБ, ~7.5 ГБ образ)
    · [2] Qwen2.5-3B-Instruct (~2.0 ГБ, ~3.5 ГБ образ)
  → Если OpenAI: endpoint IP:port + API ключ + имя модели

ШАГ 5/11: SSH-ключ для GitLab Runner
  → Генерация ED25519 ключа
  → Сохранение в shared/data/runner-keys/

ШАГ 6/11: Генерация паролей
  → GitLab root, Dashboard, JupyterHub API

ШАГ 7/11: Проверка сети
  → Настройка iptables DNAT: перенаправление запросов с внешнего IP
    на localhost (для доступа к сервисам с самого сервера)

ШАГ 8/11: Генерация конфигурации
  → Запись всех конфигураций в .env файл

ШАГ 9/11: Очистка и запуск
  → При обнаружении данных предыдущей установки — вопрос о сохранении
    (режимы описаны ниже); по умолчанию данные сохраняются
  → Удаление временных кэшей (кроме сохраняемых томов)

ШАГ 10/11: Предзагрузка Docker-образов
  → Загрузка базовых образов (GitLab, Runner, Python)
  → JupyterHub prebuilt-образ из GHCR или локальный istp-jupyterhub:latest
  → Проверка встроенных LLM-образов (GigaChat3.1 / Qwen2.5-3B)
  → Если образ не найден — предлагается команда ручной сборки

ШАГ 11/11: Запуск сервисов
  → docker compose up -d
  → Healthcheck GitLab
  → Инициализация GitLab (группа students, лекторы, шаблонный проект)
  → Регистрация GitLab Runner через API (config.toml в shared/data/runner-config)
```

Учебные данные не запрашиваются: `setup.sh` использует образ JupyterHub с предзагруженными данными и при необходимости обновляет Docker volumes `<repo>_shared-data`, `<repo>_hf-cache` и `<repo>_torch-cache`.

## Ручная установка

```bash
# 1. Скопируйте шаблон
cp .env.example .env

# 2. Отредактируйте .env
nano .env

# 3. Поднимите сервисы
docker compose up -d gitlab admin-dashboard
# Для локальной LLM (выберите ОДИН профиль):
docker compose --profile local-llm-gigachat up -d llm-gigachat
# или
docker compose --profile local-llm-qwen up -d llm-qwen
# legacy-профиль (требует GGUF модель в volume):
# docker compose --profile local-llm up -d llm

# 4. Дождитесь готовности
sleep 300
docker compose up -d jupyterhub

# 5. Инициализация
bash scripts/init_gitlab.sh

# 6. Регистрация Runner (setup.sh делает это через API автоматически;
#    вручную — создание instance runner в Admin → Runners и регистрация):
docker exec -it gitlab-runner gitlab-runner register \
  --url http://gitlab:80 \
  --token <registration-token> \
  --executor docker \
  --docker-image istp-ci:latest \
  --tag-list istp-runner
```

## Повторная установка и данные

Повторный запуск `docker compose down && bash scripts/setup.sh` безопасен, но по умолчанию сбрасывает учебный контур в чистое состояние. Если обнаружены данные предыдущей установки (`.env` или непустой `shared/data/gitlab-data`), setup.sh **задаёт вопрос** о сохранении (ответ по умолчанию — **да**).

### Режим «сохранить данные» (по умолчанию при повторной установке)
- **GitLab**: аккаунты (root, лекторы, студенты) и все репозитории сохраняются;
- **Langflow**: аккаунты и flow сохраняются;
- **пароли не меняются** — значения берутся из старого `.env` (критично: GitLab применяет `GITLAB_ROOT_PASSWORD` только при первом старте, новый пароль из `.env` к сохранённой БД не подхватится);
- LLM можно перенастроить (ШАГИ 3–4), данные при этом не затрагиваются;
- студенты **не регистрируются заново** — работают со старыми аккаунтами.

### Режим «полный сброс» (ответить `n`)
Вычищаются:
- `shared/data/gitlab-data`, `gitlab-config`, `runner-config` (аккаунты и репозитории GitLab, конфиг Runner);
- Docker-том `<project>_langflow-data` (аккаунты и flow Langflow);
- `shared/data/student-work` — старые клоны репозиториев студентов (удобно перед новым потоком);
- все пароли генерируются заново (`.env`, `credentials.env`).

### Что сохраняется всегда (в обоих режимах)

| Данные | Где хранится |
|---|---|
| Файлы JupyterHub `/home/<логин>` (ноутбуки, отчёты) | том `<project>_user-homes` |
| Оценки Dashboard `/home/<user>/.grades/` | тот же том |
| Материалы преподавателя | том `<project>_shared-data` |
| Кэши HF/pip/torch, модели LLM | томы `<project>_hf-cache`, `_pip-cache`, `_torch-cache`, `llm-models` |
| Данные практик Langflow (knowledge_base.txt, students.db) | `./langflow/data` (из репозитория) |

Аккаунты JupyterHub всегда пересоздаются (БД хаба живёт в слое контейнера): студент регистрируется под тем же логином — и старые файлы из `/home/<логин>` снова доступны. Список студентов в Dashboard строится по GitLab: после полного сброса он заполняется по мере повторной регистрации студентов.

## Сборка JupyterHub-образа (GHCR)

JupyterHub-образ собирается отдельно. `scripts/setup.sh` **не собирает** его из исходников — скрипт использует prebuilt-образ из GHCR или локальный `istp-jupyterhub:latest`, если он уже есть.

Перед сборкой в `jupyterhub/` должны быть:

- `jupyterhub/data.zip`
- `jupyterhub/data/Canada.xlsx`
- `jupyterhub/data/PD_2016.csv` для `Pr_7`
- `jupyterhub/data/PennFudanPed/` для `Pr_23`

Если файлов нет, можно подготовить так:

```bash
cd jupyterhub
cp ../data.zip ./data.zip
mkdir -p data
curl -fsSL -o data/Canada.xlsx \
  "https://s3-api.us-geo.objectstorage.softlayer.net/cf-courses-data/CognitiveClass/DV0101EN/labs/Data_Files/Canada.xlsx"
cp /home/user1/ISTP/PD_2016.csv data/PD_2016.csv
mkdir -p data/PennFudanPed
python3 -m zipfile -e ../PennFudanPed.zip data/PennFudanPed/
```

Сборка:

```bash
cd jupyterhub

# HF_TOKEN используется Dockerfile для предзагрузки HF-моделей/датасетов
export HF_TOKEN=hf_...

docker build \
  -f Dockerfile \
  --secret id=HF_TOKEN,env=HF_TOKEN \
  -t ghcr.io/danil1online/istp-jupyterhub:latest \
  .

# Локальный tag нужен setup.sh, чтобы использовать данные и кэши из образа
docker tag ghcr.io/danil1online/istp-jupyterhub:latest istp-jupyterhub:latest
```

Публикация:

```bash
docker login ghcr.io
docker push ghcr.io/danil1online/istp-jupyterhub:latest
```

После push образ доступен `scripts/setup.sh` при установке на сервере.

Важно:
- новый образ стал заметно больше, чем раньше: в него добавлены MNIST/FashionMNIST, LibriSpeech subset, 20-Newsgroups, TensorFlow MNIST, InceptionV3 top/notop, HF-модели/датасеты и PennFudanPed;
- сборка занимает больше времени из-за автоматической предзагрузки ресурсов;
- `setup.sh` обновляет volumes `<repo>_shared-data`, `<repo>_hf-cache` и `<repo>_torch-cache` по version markers и при старте JupyterHub заполняет их из нового образа.
