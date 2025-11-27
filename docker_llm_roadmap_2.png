# Docker для LLM приложений: Полная роудмап-методичка

## Оглавление
1. [Введение и предпосылки](#введение-и-предпосылки)
2. [Модуль 1: Основы Docker (недели 1-2)](#модуль-1-основы-docker-недели-1-2)
3. [Модуль 2: Dockerfile и Images (недели 3-4)](#модуль-2-dockerfile-и-images-недели-3-4)
4. [Модуль 3: Volumes и Networking (недели 5-6)](#модуль-3-volumes-и-networking-недели-5-6)
5. [Модуль 4: Docker Compose (недели 7-8)](#модуль-4-docker-compose-недели-7-8)
6. [Модуль 5: Production и GPU (недели 9-10)](#модуль-5-production-и-gpu-недели-9-10)
7. [Продвинутые темы](#продвинутые-темы)
8. [Практические кейсы](#практические-кейсы)

---

## Введение и предпосылки

### Почему Docker для LLM?

1. **Окружение воспроизводимости**: Модель работает одинаково везде
2. **Управление зависимостями**: Не конфликтует с системной Python
3. **Масштабируемость**: Легко запустить 10 инстансов модели
4. **Изоляция ресурсов**: GPU/CPU лимиты для каждого контейнера
5. **CI/CD интеграция**: Автоматизированный деплой на продакшене

### Предварительные требования

- Базовое знание Linux команд
- Понимание Python окружений (venv, pip)
- Знакомство с основными концепциями микросервисов
- Установленный Docker Desktop или Docker Engine

### Ключевые метрики обучения

За 10 недель вы должны:
- ✓ Создавать оптимизированные образы для LLM (< 500 MB)
- ✓ Собирать образ за < 60 секунд с кэшированием
- ✓ Разворачивать 5+ контейнеров с Docker Compose
- ✓ Настраивать GPU доступ в контейнерах
- ✓ Реализовывать health checks и мониторинг
- ✓ Управлять secrets и переменными окружения
- ✓ Работать с приватными регистрами

---

## Модуль 1: Основы Docker (недели 1-2)

### 1.1 Ключевые концепции

#### Docker vs Virtual Machine
```
Виртуальная машина:         Docker контейнер:
├─ ОС (Linux)              ├─ Приложение
├─ Гостевое ядро ОС        ├─ Runtime (Python/Node)
├─ Гиперпрограмма           └─ Разделённое ядро хоста
└─ Большой размер (5-20GB)  └─ Лёгкий (100-500MB)
```

#### Основная архитектура Docker

```
┌─────────────────────────────────────────┐
│     Docker Desktop/Engine               │
├─────────────────────────────────────────┤
│ Docker Daemon (dockerd)                 │
│  - Управление контейнерами              │
│  - Управление образами                  │
│  - Управление сетями                    │
├─────────────────────────────────────────┤
│ Containerd Runtime                      │
│  - Низкоуровневое управление контейнерами
├─────────────────────────────────────────┤
│ Linux Kernel                            │
│  - Namespaces (изоляция)               │
│  - Cgroups (лимиты ресурсов)           │
└─────────────────────────────────────────┘
```

### 1.2 Основные команды

#### Работа с образами

```bash
# Скачать образ
docker pull python:3.11-slim

# Посмотреть локальные образы
docker images

# Удалить образ
docker rmi image_name

# Посмотреть размер образа
docker images --format "{{.Repository}}\t{{.Size}}"

# Инспектировать образ (layers, env vars)
docker inspect image_name
```

#### Запуск контейнеров

```bash
# Базовое выполнение
docker run python:3.11-slim python -c "print('Hello')"

# Интерактивный режим
docker run -it python:3.11-slim bash

# Фоновое выполнение
docker run -d --name my-app python:3.11-slim sleep 1000

# С портом
docker run -d -p 8000:8000 fastapi-app

# С переменными окружения
docker run -e MODEL_PATH=/models/model.gguf -e GPU_ID=0 llm-app

# С лимитами ресурсов
docker run --cpus="2" --memory="4g" --gpus all llm-app
```

#### Управление контейнерами

```bash
# Список запущённых контейнеров
docker ps

# Все контейнеры (включая остановленные)
docker ps -a

# Логи контейнера
docker logs container_name
docker logs -f container_name  # Follow mode

# Вход в контейнер
docker exec -it container_name bash

# Остановка контейнера
docker stop container_name

# Удаление контейнера
docker rm container_name

# Статистика ресурсов
docker stats container_name
```

### 1.3 Практическая работа

**Задание 1.1**: Запустите Python контейнер и проверьте версию
```bash
docker run python:3.11-slim python --version
```

**Задание 1.2**: Запустите nginx и протестируйте на localhost:8080
```bash
docker run -d -p 8080:80 nginx
curl http://localhost:8080
docker stop <container_id>
```

**Задание 1.3**: Посмотрите логи и статистику контейнера
```bash
docker run -d --name test-app python:3.11-slim sleep 100
docker logs test-app
docker stats test-app
docker rm test-app
```

---

## Модуль 2: Dockerfile и Images (недели 3-4)

### 2.1 Структура Dockerfile

#### Базовый Dockerfile для LLM приложения

```dockerfile
# Stage 1: Builder
FROM python:3.11-slim as builder

WORKDIR /app

# Установим зависимости для сборки
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

# Копируем requirements
COPY requirements.txt .

# Устанавливаем Python зависимости
RUN pip install --no-cache-dir --user -r requirements.txt

# Stage 2: Runtime
FROM python:3.11-slim

WORKDIR /app

# Копируем установленные пакеты из builder'а
COPY --from=builder /root/.local /root/.local

# Копируем приложение
COPY app/ .

# Устанавливаем переменные окружения
ENV PATH=/root/.local/bin:$PATH \
    PYTHONUNBUFFERED=1 \
    MODEL_PATH=/models/model.gguf

# Создаём непривилегированного пользователя
RUN useradd -m -u 1000 appuser && chown -R appuser:appuser /app
USER appuser

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=40s --retries=3 \
    CMD curl -f http://localhost:8000/health || exit 1

# Port
EXPOSE 8000

# Run
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### 2.2 Best Practices для Dockerfile

#### Принцип 1: Порядок инструкций (от стабильного к нестабильному)

```dockerfile
# ❌ НЕПРАВИЛЬНО - требования меняются часто
COPY . /app
RUN pip install -r requirements.txt

# ✓ ПРАВИЛЬНО - сначала требования (кэшируются)
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . /app
```

#### Принцип 2: Минимизация слоёв

```dockerfile
# ❌ НЕПРАВИЛЬНО - 3 слоя для установки
RUN apt-get update
RUN apt-get install -y python3
RUN apt-get clean

# ✓ ПРАВИЛЬНО - 1 слой
RUN apt-get update && apt-get install -y python3 && apt-get clean
```

#### Принцип 3: Slim образы

```dockerfile
# ❌ НЕПРАВИЛЬНО - полный образ (~1GB)
FROM ubuntu:22.04

# ✓ ПРАВИЛЬНО - минималистичный (~150MB)
FROM python:3.11-slim

# ✓ ЕЩЁ ЛУЧШЕ - для production
FROM python:3.11-alpine  # ~50MB (но может быть incompatible)
```

#### Принцип 4: .dockerignore файл

```
# .dockerignore
__pycache__/
*.pyc
*.pyo
.git/
.gitignore
.venv/
venv/
.env
.env.local
.pytest_cache/
.vscode/
*.log
node_modules/
dist/
build/
*.egg-info/
```

#### Принцип 5: Non-root пользователь

```dockerfile
# ✓ Создаём пользователя для безопасности
RUN useradd -m -u 1000 appuser
USER appuser

# ✓ Или используем встроенного
USER nobody
```

### 2.3 Multi-stage builds для LLM

Типичная задача: большие модели (7-70GB) + маленькое приложение

```dockerfile
# Stage 1: Download models (медленно, редко изменяется)
FROM python:3.11-slim as model-downloader

RUN pip install huggingface-hub

COPY download_models.py .
RUN python download_models.py
# Результат: /models/llama-7b.gguf (4GB)

# Stage 2: Build deps (меняется чаще)
FROM python:3.11-slim as builder

WORKDIR /app
COPY requirements.txt .
RUN pip install --user -r requirements.txt

# Stage 3: Runtime (финальный образ)
FROM python:3.11-slim

WORKDIR /app

# Копируем модель из stage 1 (~4GB)
COPY --from=model-downloader /models /models

# Копируем deps из stage 2
COPY --from=builder /root/.local /root/.local

# Копируем код (~1MB)
COPY app/ .

ENV PATH=/root/.local/bin:$PATH
EXPOSE 8000
CMD ["python", "main.py"]

# Итоговый размер: ~4.5GB вместо ~6GB без оптимизации
```

### 2.4 Оптимизация образов

#### Анализ размера слоёв

```bash
# Подробный анализ
docker history --human llm-app:latest

# Утилита Dive для интерактивного анализа
dive llm-app:latest
```

#### Типичные размеры для LLM сценариев

| Компонент | Размер |
|-----------|--------|
| Base Image (python:3.11-slim) | 150 MB |
| PyTorch | 800 MB |
| Transformers | 200 MB |
| Onnx Runtime | 150 MB |
| Llama-7B модель (Q4) | 4-5 GB |
| Mistral-7B модель (Q4) | 4-5 GB |
| Embedding модель | 200-500 MB |
| Итого для RAG приложения | 6-8 GB |

### 2.5 Практическая работа

**Задание 2.1**: Создайте Dockerfile для FastAPI приложения

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app/ .

EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0"]
```

Затем:
```bash
# Создайте requirements.txt
echo "fastapi\nuvicorn\nrequests" > requirements.txt

# Создайте простое приложение
mkdir app
cat > app/main.py << 'EOF'
from fastapi import FastAPI
app = FastAPI()

@app.get("/")
def read_root():
    return {"message": "Hello World"}

@app.get("/health")
def health():
    return {"status": "ok"}
EOF

# Соберите образ
docker build -t my-fastapi-app .

# Запустите
docker run -d -p 8000:8000 my-fastapi-app

# Проверьте
curl http://localhost:8000/
```

**Задание 2.2**: Оптимизируйте образ используя multi-stage build

**Задание 2.3**: Проанализируйте размер слоёв вашего образа

---

## Модуль 3: Volumes и Networking (недели 5-6)

### 3.1 Docker Volumes

#### Почему volumes нужны?

Проблема:
```bash
docker run -d --name ml-app ml-image
# Модель обучена 6 часов
docker stop ml-app
docker rm ml-app
# ВСЕ ДАННЫЕ ПОТЕРЯНЫ!
```

Решение: Docker Volumes

#### Типы хранилища

```
┌────────────────────────────────────────┐
│      Способы хранения в Docker        │
├────────────────────────────────────────┤
│                                        │
│ 1. Docker Volumes                      │
│    - Управляются Docker                │
│    - Лучшая производительность         │
│    - Переносимы между хостами          │
│                                        │
│ 2. Bind Mounts                         │
│    - Маппят конкретную папку хоста     │
│    - Удобно для разработки             │
│    - Зависят от пути хоста             │
│                                        │
│ 3. tmpfs Mounts                        │
│    - В памяти (RAM)                    │
│    - Очень быстро                      │
│    - Теряются при перезагрузке         │
│                                        │
└────────────────────────────────────────┘
```

#### Создание и управление volumes

```bash
# Создать volume
docker volume create llm-models

# Список volumes
docker volumes ls

# Инспектировать volume
docker volume inspect llm-models

# Удалить volume
docker volume rm llm-models

# Удалить неиспользуемые
docker volume prune
```

#### Использование volumes в контейнерах

```bash
# Синтаксис: -v имя_volume:путь_в_контейнере

# Запуск с volume
docker run -d \
  --name llm-app \
  -v llm-models:/app/models \
  -v llm-cache:/app/cache \
  llm-image:latest

# Чтение-только
docker run -d \
  -v llm-models:/app/models:ro \
  llm-image:latest

# Bind mount (локальная папка)
docker run -d \
  -v /home/user/my-data:/app/data \
  my-app:latest
```

#### Сценарий: Обучение + Инференс

```bash
# 1. Создаём volume для моделей
docker volume create trained-models

# 2. Запускаем контейнер обучения
docker run -it --name trainer \
  -v trained-models:/app/models \
  training-image:latest \
  python train.py

# 3. Выхода из контейнера
# Модель сохранена в volume

# 4. Запускаем инференс контейнер с той же моделью
docker run -d \
  -p 8000:8000 \
  -v trained-models:/app/models:ro \
  inference-image:latest

# Модель доступна в /app/models без копирования!
```

### 3.2 Docker Networks

#### Почему нужны кастомные сети?

```bash
# ❌ НЕПРАВИЛЬНО - контейнеры не видят друг друга по имени
docker run -d --name api python-app
docker run -d --name db postgres:latest

# api не может подключиться к localhost:5432
# IP адреса динамические!

# ✓ ПРАВИЛЬНО - кастомная сеть
docker network create my-app-net
docker run -d --name api --network my-app-net python-app
docker run -d --name db --network my-app-net postgres:latest

# api может подключиться к postgresql://db:5432
```

#### Типы Docker сетей

```
Bridge Network (по умолчанию для контейнеров):
- Изолирована от хоста
- Контейнеры видят друг друга по DNS имени
- Хорошо для одного хоста
- Используется разработкой и тестированием

Host Network:
- Контейнер использует сетевой стек хоста
- Максимальная производительность
- Нельзя маппить порты
- ⚠️ Опасно для безопасности

Overlay Network (для Docker Swarm):
- Работает между несколькими Docker хостами
- Зашифрована
- Нужен Docker Swarm init
```

#### Практика: Создание кастомной сети

```bash
# Создать bridge сеть
docker network create --driver bridge llm-app-net

# С кастомными параметрами
docker network create \
  --driver bridge \
  --subnet=172.20.0.0/16 \
  --gateway=172.20.0.1 \
  production-net

# Запустить контейнеры в сети
docker run -d --name llm-api --network llm-app-net \
  -p 8000:8000 \
  llm-service:latest

docker run -d --name vector-db --network llm-app-net \
  -p 6333:6333 \
  qdrant/qdrant:latest

# Проверить связь
docker exec -it llm-api bash
curl http://vector-db:6333/health
```

#### Сценарий: RAG стек

```bash
# 1. Создаём сеть
docker network create rag-network

# 2. Vector Database
docker run -d --name qdrant \
  --network rag-network \
  -v qdrant-storage:/qdrant/storage \
  qdrant/qdrant:latest

# 3. LLM сервис
docker run -d --name llm \
  --network rag-network \
  -p 8000:8000 \
  --gpus all \
  llm-app:latest

# 4. Embedding сервис
docker run -d --name embeddings \
  --network rag-network \
  -p 8001:8001 \
  embedding-app:latest

# 5. API Gateway
docker run -d --name api-gateway \
  --network rag-network \
  -p 80:8080 \
  api-gateway:latest

# Все видят друг друга:
# api-gateway → http://llm:8000
# api-gateway → http://qdrant:6333
# api-gateway → http://embeddings:8001
```

### 3.3 Практическая работа

**Задание 3.1**: Создайте volume и сохраните в него данные

**Задание 3.2**: Создайте две сети и запустите контейнеры в разных сетях

**Задание 3.3**: Реализуйте RAG сценарий с PostgreSQL + Qdrant

---

## Модуль 4: Docker Compose (недели 7-8)

### 4.1 Введение в Docker Compose

Проблема: руками запускать много контейнеров сложно

```bash
# ❌ 30 команд для разворота стека
docker network create my-net
docker volume create db-data
docker volume create models-cache
docker run -d --name postgres --network my-net \
  -v db-data:/var/lib/postgresql/data \
  -e POSTGRES_PASSWORD=secret \
  postgres:15

docker run -d --name redis --network my-net \
  redis:7-alpine

docker run -d --name llm --network my-net \
  -v models-cache:/app/models \
  --gpus all \
  llm-service:latest

# ... и ещё 20 строк
```

Решение: Docker Compose файл

```yaml
# ✓ Одна команда: docker-compose up
version: '3.9'

services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_PASSWORD: secret
    volumes:
      - db-data:/var/lib/postgresql/data
    networks:
      - app-net

  redis:
    image: redis:7-alpine
    networks:
      - app-net

  llm:
    image: llm-service:latest
    volumes:
      - models-cache:/app/models
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]
    networks:
      - app-net

volumes:
  db-data:
  models-cache:

networks:
  app-net:
    driver: bridge
```

### 4.2 Структура docker-compose.yml

#### Базовая структура для LLM приложения

```yaml
version: '3.9'

services:
  # Сервис 1: API Gateway
  traefik:
    image: traefik:v2.10
    command:
      - "--api.insecure=true"
      - "--providers.docker=true"
      - "--entrypoints.web.address=:80"
    ports:
      - "80:80"
      - "8080:8080"  # Dashboard
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    networks:
      - frontend
    healthcheck:
      test: ["CMD", "traefik", "healthcheck", "--ping"]
      interval: 10s
      timeout: 5s
      retries: 3

  # Сервис 2: LLM Inference (vLLM)
  llm-server:
    image: vllm/vllm-openai:latest
    ports:
      - "8000:8000"
    volumes:
      - ./models:/models
      - model-cache:/root/.cache
    environment:
      - MODEL_PATH=/models/mistral-7b-instruct.gguf
      - CUDA_VISIBLE_DEVICES=0
      - TENSOR_PARALLEL_SIZE=1
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              device_ids: ["0"]
              capabilities: [gpu]
        limits:
          cpus: "4"
          memory: 16G
    depends_on:
      postgres:
        condition: service_healthy
    networks:
      - backend
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.llm.rule=Host(`api.local`) && PathPrefix(`/v1`)"

  # Сервис 3: Vector Database (Qdrant)
  qdrant:
    image: qdrant/qdrant:latest
    ports:
      - "6333:6333"
    volumes:
      - qdrant-storage:/qdrant/storage
    environment:
      - QDRANT_API_KEY=${QDRANT_API_KEY:-dev-key}
    networks:
      - backend
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:6333/health"]
      interval: 10s
      timeout: 5s
      retries: 3

  # Сервис 4: PostgreSQL (для RAG метаданных)
  postgres:
    image: postgres:15-alpine
    ports:
      - "5432:5432"
    environment:
      POSTGRES_USER: rag_user
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-changeMe}
      POSTGRES_DB: rag_db
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql
    networks:
      - backend
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U rag_user"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Сервис 5: Redis (для кэша)
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data
    command: redis-server --appendonly yes
    networks:
      - backend
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 3

  # Сервис 6: FastAPI приложение (RAG)
  rag-app:
    build:
      context: ./app
      dockerfile: Dockerfile
    ports:
      - "8001:8000"
    environment:
      - DATABASE_URL=postgresql://rag_user:${POSTGRES_PASSWORD:-changeMe}@postgres:5432/rag_db
      - QDRANT_URL=http://qdrant:6333
      - LLM_URL=http://llm-server:8000
      - REDIS_URL=redis://redis:6379
      - LOG_LEVEL=INFO
    volumes:
      - ./app:/app
      - app-cache:/app/cache
    depends_on:
      postgres:
        condition: service_healthy
      qdrant:
        condition: service_healthy
      llm-server:
        condition: service_healthy
      redis:
        condition: service_healthy
    networks:
      - backend
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.rag.rule=PathPrefix(`/api`)"

volumes:
  postgres-data:
    driver: local
  qdrant-storage:
    driver: local
  redis-data:
    driver: local
  model-cache:
    driver: local
  app-cache:
    driver: local

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
```

### 4.3 Команды Docker Compose

```bash
# Запустить стек
docker-compose up

# Фоновое выполнение
docker-compose up -d

# Пересобрать образы
docker-compose up -d --build

# Посмотреть логи
docker-compose logs -f

# Логи одного сервиса
docker-compose logs -f llm-server

# Статус сервисов
docker-compose ps

# Остановить стек
docker-compose stop

# Удалить контейнеры
docker-compose down

# Удалить контейнеры и volumes
docker-compose down -v

# Масштабирование (если не указано ports)
docker-compose up -d --scale worker=3

# Выполнить команду в контейнере
docker-compose exec llm-server bash

# Перезагрузить один сервис
docker-compose restart postgres

# Пересобрать один образ
docker-compose build rag-app
```

### 4.4 Переменные окружения и .env файл

```bash
# .env файл
POSTGRES_PASSWORD=super_secret_password_123
QDRANT_API_KEY=my-qdrant-api-key
MODEL_PATH=/models/mistral-7b.gguf
LOG_LEVEL=DEBUG
ENVIRONMENT=production
```

```yaml
# Использование в docker-compose.yml
services:
  postgres:
    environment:
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_USER: ${POSTGRES_USER:-default_user}  # С default
```

### 4.5 Override Compose для разных окружений

```yaml
# docker-compose.yml (базовый)
version: '3.9'
services:
  llm:
    image: llm-app:latest
    environment:
      LOG_LEVEL: INFO

# docker-compose.override.yml (локально)
# Автоматически объединяется при `docker-compose up`
version: '3.9'
services:
  llm:
    build:
      context: .
      dockerfile: Dockerfile
    environment:
      LOG_LEVEL: DEBUG
    volumes:
      - ./app:/app

# docker-compose.prod.yml (продакшен)
docker-compose -f docker-compose.yml -f docker-compose.prod.yml up
```

### 4.6 Практическая работа

**Задание 4.1**: Создайте docker-compose.yml для FastAPI + PostgreSQL + Redis

**Задание 4.2**: Добавьте health checks для всех сервисов

**Задание 4.3**: Реализуйте .env файл с переменными

---

## Модуль 5: Production и GPU (недели 9-10)

### 5.1 GPU Support в Docker

#### Установка NVIDIA Container Toolkit

```bash
# На хосте с Linux
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add -
curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | \
  sudo tee /etc/apt/sources.list.d/nvidia-docker.list

sudo apt-get update
sudo apt-get install -y nvidia-container-toolkit
sudo systemctl restart docker

# На Windows (WSL2)
# Включить в .wslconfig:
# [wsl2]
# gpu=true
```

#### Проверка GPU

```bash
# На хосте
nvidia-smi

# В контейнере
docker run --rm --gpus all nvidia/cuda:12.1.0-base-ubuntu22.04 nvidia-smi
```

#### Использование GPU в Dockerfile

```dockerfile
FROM nvidia/cuda:12.1.0-devel-ubuntu22.04

WORKDIR /app

# Установка Python и зависимостей
RUN apt-get update && apt-get install -y \
    python3.11 \
    python3-pip \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app/ .

ENV CUDA_VISIBLE_DEVICES=0

EXPOSE 8000

CMD ["python3", "main.py"]
```

#### Использование GPU в docker-compose

```yaml
services:
  llm-server:
    image: llm-app:gpu
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1  # Количество GPU
              capabilities: [gpu]
    environment:
      - CUDA_VISIBLE_DEVICES=0

  # Или специфичное GPU
  worker-1:
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              device_ids: ["0"]  # GPU 0
              capabilities: [gpu]

  worker-2:
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              device_ids: ["1"]  # GPU 1
              capabilities: [gpu]
```

#### GPU Memory Management

```python
# Python код в контейнере
import torch
import os

# Выбрать GPU
device = torch.device(f"cuda:{os.environ.get('CUDA_VISIBLE_DEVICES', '0')}")

# Загрузить модель
model = torch.load("model.pth").to(device)

# Проверить память
print(f"GPU Memory Allocated: {torch.cuda.memory_allocated(device) / 1e9:.2f} GB")
print(f"GPU Memory Reserved: {torch.cuda.memory_reserved(device) / 1e9:.2f} GB")

# Очистить память
torch.cuda.empty_cache()
```

### 5.2 Resource Limits и Constraints

#### CPU и Memory Лимиты

```bash
# CLI
docker run \
  --cpus="2" \
  --cpuset-cpus="0,1" \
  --memory="8g" \
  --memory-swap="10g" \
  llm-app:latest

# docker-compose.yml
services:
  llm:
    deploy:
      resources:
        limits:
          cpus: "4"
          memory: 16G
        reservations:
          cpus: "2"
          memory: 8G
```

#### Monitoring ресурсов

```bash
# Реальное время
docker stats

# Исторические данные
docker stats --no-stream

# Специфичный контейнер
docker stats container_name

# Вывод в JSON
docker stats --format json
```

### 5.3 Security Best Practices

#### Сканирование образов

```bash
# Установить Trivy
wget https://github.com/aquasecurity/trivy/releases/download/v0.46.0/trivy_0.46.0_Linux-64bit.tar.gz
tar zxvf trivy_0.46.0_Linux-64bit.tar.gz

# Сканировать образ
./trivy image llm-app:latest

# Со строгими правилами
./trivy image --severity HIGH,CRITICAL llm-app:latest

# JSON отчёт
./trivy image -f json -o report.json llm-app:latest
```

#### Run as non-root

```dockerfile
# Создать пользователя
RUN groupadd -r appgroup && useradd -r -g appgroup appuser
USER appuser

# Или использовать встроенного
USER nobody
```

#### Read-only filesystem

```bash
docker run --read-only \
  --tmpfs /tmp \
  --tmpfs /app/logs \
  llm-app:latest
```

#### Secrets Management

```bash
# Создать secret в Docker Swarm
docker secret create db_password /path/to/password.txt

# docker-compose.yml
version: '3.4'
services:
  postgres:
    image: postgres:15
    secrets:
      - db_password
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

### 5.4 Health Checks

```dockerfile
# В Dockerfile
HEALTHCHECK --interval=30s --timeout=10s --start-period=40s --retries=3 \
  CMD curl -f http://localhost:8000/health || exit 1

# Параметры:
# --interval: Интервал проверки (default 30s)
# --timeout: Сколько ждать ответ (default 30s)
# --start-period: Задержка перед первой проверкой (default 0s)
# --retries: Сколько неудач до unhealthy (default 3)
```

```yaml
# docker-compose.yml
services:
  api:
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
```

```bash
# Проверить статус
docker ps
# В STATUS видно: "healthy" / "unhealthy" / "starting"

# Подробнее
docker inspect --format='{{json .State.Health}}' container_name
```

### 5.5 Logging и Monitoring

#### Centralized Logging (ELK Stack)

```yaml
version: '3.9'

services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.0.0
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
    ports:
      - "9200:9200"
    volumes:
      - es-data:/usr/share/elasticsearch/data
    networks:
      - logging

  kibana:
    image: docker.elastic.co/kibana/kibana:8.0.0
    ports:
      - "5601:5601"
    environment:
      - ELASTICSEARCH_HOSTS=http://elasticsearch:9200
    depends_on:
      - elasticsearch
    networks:
      - logging

  logstash:
    image: docker.elastic.co/logstash/logstash:8.0.0
    volumes:
      - ./logstash.conf:/usr/share/logstash/pipeline/logstash.conf
    ports:
      - "5000:5000"
    depends_on:
      - elasticsearch
    networks:
      - logging

  app:
    build: .
    logging:
      driver: "splunk"
      options:
        splunk-token: "my-token"
        splunk-url: "http://logstash:5000"
        tag: "docker-app"
    networks:
      - logging

volumes:
  es-data:

networks:
  logging:
```

#### Docker Built-in Metrics

```bash
# Включить metrics в daemon
# В /etc/docker/daemon.json:
{
  "metrics-addr": "127.0.0.1:9323",
  "experimental": true
}

# Потом можно собирать Prometheus'ом
```

### 5.6 CI/CD Pipeline

#### GitHub Actions пример

```yaml
name: Build and Push Docker Image

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up Docker Buildx
      uses: docker/setup-buildx-action@v2
    
    - name: Scan with Trivy
      uses: aquasecurity/trivy-action@master
      with:
        image-ref: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}
        format: 'sarif'
        output: 'trivy-results.sarif'
    
    - name: Build Docker image
      uses: docker/build-push-action@v4
      with:
        context: .
        push: false
        tags: llm-app:${{ github.sha }}
        cache-from: type=gha
        cache-to: type=gha,mode=max
    
    - name: Push to Registry
      if: github.event_name == 'push'
      uses: docker/build-push-action@v4
      with:
        context: .
        push: true
        tags: |
          myregistry.azurecr.io/llm-app:latest
          myregistry.azurecr.io/llm-app:${{ github.sha }}
        registry: ${{ secrets.REGISTRY_USERNAME }}
        password: ${{ secrets.REGISTRY_PASSWORD }}
    
    - name: Deploy to Production
      if: github.event_name == 'push'
      run: |
        ssh deploy@prod-server "cd /app && docker-compose pull && docker-compose up -d"
```

### 5.7 Практическая работа

**Задание 5.1**: Добавьте GPU поддержку к вашему LLM контейнеру

**Задание 5.2**: Реализуйте health check для FastAPI приложения

**Задание 5.3**: Настройте ELK стек для логирования

**Задание 5.4**: Создайте GitHub Actions CI/CD пайплайн

---

## Продвинутые темы

### Продвинутая оптимизация образов

#### BuildKit для параллельной сборки

```bash
# Включить BuildKit
export DOCKER_BUILDKIT=1

# Сборка
docker build -t app:latest .

# Посмотреть прогресс
docker build --progress=plain -t app:latest .
```

```dockerfile
# Dockerfile с параллельными стейджами
FROM python:3.11-slim as base
WORKDIR /app

# Эти два выполнятся параллельно
FROM base as dependencies
RUN pip install numpy scipy torch

FROM base as source
COPY app/ .

# Объединение
FROM python:3.11-slim as final
COPY --from=dependencies /usr/local/lib/python3.11/site-packages /usr/local/lib/python3.11/site-packages
COPY --from=source /app /app
CMD ["python", "main.py"]
```

#### Image Pruning

```bash
# Удалить неиспользуемые образы
docker image prune

# Агрессивно (все unused, даже dangling)
docker image prune -a

# Только dangling (без tag)
docker image prune -a --filter "until=24h"
```

### Docker Registry (приватное хранилище)

#### Запуск локального Registry

```bash
docker run -d \
  -p 5000:5000 \
  --name registry \
  -v registry-data:/var/lib/registry \
  registry:2.8
```

#### Push/Pull

```bash
# Tag образ
docker tag llm-app:latest localhost:5000/llm-app:latest

# Push
docker push localhost:5000/llm-app:latest

# Pull
docker pull localhost:5000/llm-app:latest
```

### Docker Swarm для оркестрации

```bash
# Инициализировать Swarm
docker swarm init

# Создать overlay сеть
docker network create --driver overlay llm-network

# Deploy сервис
docker service create \
  --name llm-api \
  --replicas 3 \
  --publish 8000:8000 \
  --network llm-network \
  llm-app:latest

# Масштабировать
docker service scale llm-api=5

# Логи
docker service logs llm-api
```

---

## Практические кейсы

### Кейс 1: Развёртывание Open Source LLM (Mistral/Llama)

```yaml
version: '3.9'

services:
  vllm:
    image: vllm/vllm-openai:latest
    ports:
      - "8000:8000"
    environment:
      - MODEL_NAME=mistralai/Mistral-7B-Instruct-v0.1
      - CUDA_VISIBLE_DEVICES=0
    volumes:
      - huggingface-cache:/root/.cache
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 10s
      retries: 3

  api:
    build:
      context: ./api
    ports:
      - "8001:8000"
    environment:
      - LLM_API_URL=http://vllm:8000/v1
    depends_on:
      - vllm
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 10s
      retries: 3

volumes:
  huggingface-cache:
```

### Кейс 2: RAG система с Retrieval

```dockerfile
FROM python:3.11-slim

WORKDIR /app

# Установка зависимостей
RUN apt-get update && apt-get install -y \
    build-essential postgresql-client \
    && rm -rf /var/lib/apt/lists/*

# Python зависимости
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Скачивание embedding модели
RUN python -c "from sentence_transformers import SentenceTransformer; \
    SentenceTransformer('all-MiniLM-L6-v2')"

# Приложение
COPY app/ .

ENV PYTHONUNBUFFERED=1

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Кейс 3: Fine-tuning LLM в контейнере

```dockerfile
FROM nvidia/cuda:12.1.0-devel-ubuntu22.04

WORKDIR /app

RUN apt-get update && apt-get install -y python3.11 python3-pip

COPY requirements-training.txt .
RUN pip install --no-cache-dir -r requirements-training.txt

COPY training_script.py .
COPY data/ /data/

VOLUME /models  # Сохранённые модели

CMD ["python3", "training_script.py", \
     "--model_name_or_path", "mistralai/Mistral-7B", \
     "--output_dir", "/models/output", \
     "--num_train_epochs", "3"]
```

### Кейс 4: Batch Processing с очередью

```yaml
version: '3.9'

services:
  redis:
    image: redis:7-alpine
    volumes:
      - redis-data:/data

  worker-1:
    build: .
    environment:
      - WORKER_ID=1
      - REDIS_URL=redis://redis:6379
      - CUDA_VISIBLE_DEVICES=0
    depends_on:
      - redis
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]

  worker-2:
    build: .
    environment:
      - WORKER_ID=2
      - REDIS_URL=redis://redis:6379
      - CUDA_VISIBLE_DEVICES=1
    depends_on:
      - redis
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]

  api:
    build: ./api
    ports:
      - "8000:8000"
    environment:
      - REDIS_URL=redis://redis:6379
    depends_on:
      - redis
      - worker-1
      - worker-2

volumes:
  redis-data:
```

---

## Чеклист для Production

Перед развёртыванием на production проверьте:

- [ ] **Security**
  - [ ] Образ отсканирован с Trivy
  - [ ] Контейнер запускается non-root пользователем
  - [ ] Secrets хранятся в .env, не в коде
  - [ ] HTTPS настроен через reverse proxy

- [ ] **Performance**
  - [ ] Размер образа оптимизирован (< 1GB для типичных LLM)
  - [ ] Build время < 5 минут
  - [ ] Кэширование слоёв настроено
  - [ ] GPU память не переполняется

- [ ] **Reliability**
  - [ ] Health checks настроены для всех сервисов
  - [ ] Restart policy определена
  - [ ] Graceful shutdown реализован
  - [ ] Логирование централизовано

- [ ] **Scalability**
  - [ ] Приложение stateless (для горизонтального масштабирования)
  - [ ] Load balancer настроен (Traefik, nginx)
  - [ ] Databases реплицированы
  - [ ] Cache層 используется

- [ ] **Monitoring**
  - [ ] Метрики собираются (CPU, RAM, GPU)
  - [ ] Алерты настроены
  - [ ] Логи ротируются
  - [ ] Dashboard есть для визуализации

- [ ] **Documentation**
  - [ ] README с инструкциями
  - [ ] docker-compose.yml задокументирован
  - [ ] Environment variables задокументированы
  - [ ] Процесс деплоя описан

---

## Дополнительные ресурсы

### Полезные команды (шпаргалка)

```bash
# Инспекция
docker inspect <container>
docker logs -f <container>
docker exec -it <container> bash
docker top <container>
docker diff <container>

# Очистка
docker system prune -a
docker volume prune
docker image prune

# Производительность
docker stats
docker events --filter type=container

# Сеть
docker network ls
docker network inspect <network>
docker container connect <network> <container>

# Registry
docker tag <image> <registry>/<image>
docker push <registry>/<image>
docker pull <registry>/<image>
```

### Проблемы и решения

| Проблема | Команда для диагностики | Решение |
|----------|------------------------|---------|
| Container не запускается | `docker logs container` | Проверить ENTRYPOINT, CMD, переменные |
| Out of Memory | `docker stats` | Увеличить `--memory` или оптимизировать код |
| Port в использовании | `lsof -i :8000` | Изменить порт или остановить процесс |
| GPU не видна | `docker run --gpus all nvidia/cuda nvidia-smi` | Установить NVIDIA Container Toolkit |
| Медленная сборка | `docker build --progress=plain` | Оптимизировать Dockerfile, использовать BuildKit |
| Контейнер зависает | `docker logs`, `docker top` | Проверить логи, добавить timeout |

### Дополнительное обучение

1. **Docker Documentation**: https://docs.docker.com
2. **Docker Best Practices**: https://docs.docker.com/develop/dev-best-practices/
3. **Kubernetes (следующий шаг)**: https://kubernetes.io/docs/
4. **Docker Hub**: https://hub.docker.com
5. **Awesome Docker**: https://github.com/veggiemonk/awesome-docker

---

## Заключение

Эта методичка охватывает полный путь от новичка к специалисту по Docker в контексте LLM приложений. Ключевые навыки на выходе:

1. **Понимание архитектуры**: Как работают контейнеры на уровне ОС
2. **Практические навыки**: Умение создавать и оптимизировать образы
3. **Продвинутые техники**: Multi-stage builds, networking, secrets
4. **Production skills**: GPU поддержка, мониторинг, безопасность
5. **Troubleshooting**: Быстрая диагностика и решение проблем

Практикуйте регулярно, экспериментируйте, и вы станете экспертом в Docker 🐳
