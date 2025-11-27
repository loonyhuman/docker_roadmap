# Docker для LLM: Шпаргалка команд и чеклист

## ЧАСТЬ 1: ШПАРГАЛКА ОСНОВНЫХ КОМАНД

### Управление образами (Images)

```bash
# Просмотр
docker images                              # Все образы
docker images --filter "dangling=true"     # Неиспользуемые слои
docker history image_name                  # История слоёв
docker inspect image_name                  # Детальная информация

# Создание
docker build -t my-app:1.0 .              # Сборка из Dockerfile
docker build --no-cache -t app .          # Сборка без кэша
docker build -f custom.Dockerfile -t app . # Свой Dockerfile

# Работа с тегами
docker tag source:tag target:tag           # Переименование
docker tag app:latest registry/app:v1      # Для registry
docker rmi image_id                        # Удаление
docker rmi -f image_id                     # Принудительное удаление

# Оптимизация
docker prune -a                            # Удалить все неиспользуемое
docker image prune -a --filter "until=72h" # Старше 72 часов
```

### Управление контейнерами (Containers)

```bash
# Запуск
docker run image_name                      # Базовый запуск
docker run -d image_name                   # Фоновый режим (-d = detached)
docker run -it image_name bash             # Интерактивный режим
docker run --rm image_name                 # Auto remove при выходе
docker run -p 8000:8000 image_name         # Маппинг порта
docker run -e VAR=value image_name         # Переменные окружения
docker run -v /host:/container image_name  # Монтирование папки
docker run --cpus=2 --memory=4g image_name # Resource limits
docker run --gpus all image_name           # GPU поддержка

# Просмотр
docker ps                                  # Активные контейнеры
docker ps -a                               # Все контейнеры
docker ps -q                               # Только ID
docker logs container_name                 # Логи
docker logs -f container_name              # Follow mode (live)
docker logs --tail 50 container_name       # Последние 50 строк
docker stats container_name                # Real-time статистика
docker top container_name                  # Процессы внутри
docker inspect container_name              # Вся информация

# Управление
docker exec container_name command         # Выполнить команду
docker exec -it container_name bash        # Интерактивный shell
docker attach container_name               # Подключиться к stdout
docker pause container_name                # Пауза
docker unpause container_name              # Продолжить
docker stop container_name                 # Мягкая остановка
docker kill container_name                 # Жёсткая остановка
docker restart container_name              # Перезагрузка
docker rm container_name                   # Удаление
docker rename old_name new_name            # Переименование

# Копирование
docker cp container_name:/path/file .      # Из контейнера на хост
docker cp file container_name:/path/       # С хоста в контейнер
```

### Сетевые команды (Networks)

```bash
# Управление сетями
docker network create my-net               # Создать bridge сеть
docker network create --driver overlay net # Overlay сеть
docker network ls                          # Список сетей
docker network inspect network_name        # Информация о сети
docker network rm network_name             # Удалить сеть
docker network prune                       # Удалить неиспользуемые

# Подключение контейнеров
docker network connect network_name container # Подключить
docker network disconnect network_name container # Отключить

# DNS resolution (в пределах сети)
docker exec container_name nslookup other_container  # Проверить
docker exec container_name ping other_container      # Пинг по имени
```

### Управление volumes (Хранилищем)

```bash
# Создание и управление
docker volume create my-volume             # Создать volume
docker volume ls                           # Список volumes
docker volume inspect my-volume            # Информация
docker volume rm my-volume                 # Удалить
docker volume prune                        # Удалить неиспользуемые

# Использование
docker run -v my-volume:/data image        # Монтировать volume
docker run -v my-volume:/data:ro image     # Read-only
docker run -v /host/path:/data image       # Bind mount
docker run -v /data image                  # Anonymous volume

# Резервное копирование
docker run --rm -v my-volume:/data -v $(pwd):/backup \
  image tar czf /backup/volume.tar.gz -C /data .
```

### Docker Compose команды

```bash
# Базовые
docker-compose up                          # Запустить стек
docker-compose up -d                       # Фоновый режим
docker-compose down                        # Остановить и удалить
docker-compose ps                          # Статус сервисов
docker-compose logs -f                     # Логи всех сервисов
docker-compose logs -f service_name        # Логи одного сервиса

# Управление сервисами
docker-compose start service_name          # Запустить
docker-compose stop service_name           # Остановить
docker-compose restart service_name        # Перезагрузить
docker-compose pause service_name          # Пауза
docker-compose unpause service_name        # Продолжить

# Выполнение команд
docker-compose exec service_name bash      # Shell в контейнер
docker-compose exec service_name command   # Выполнить команду
docker-compose run service_name command    # Запустить один раз

# Сборка и масштабирование
docker-compose build                       # Собрать образы
docker-compose build --no-cache service    # Без кэша
docker-compose up -d --scale web=3         # 3 копии web сервиса

# Очистка
docker-compose down -v                     # Удалить volumes
docker-compose down -rmi all               # Удалить образы
```

### Регистр (Registry) команды

```bash
# Локальный registry
docker run -d -p 5000:5000 registry:2      # Запустить registry

# Tag и Push
docker tag my-app localhost:5000/my-app    # Таг для локального registry
docker push localhost:5000/my-app          # Push в локальный
docker pull localhost:5000/my-app          # Pull из локального

# Docker Hub
docker login                                # Авторизация
docker tag my-app:latest username/my-app   # Таг для hub
docker push username/my-app                # Push в hub
docker pull username/my-app                # Pull с hub
docker logout                              # Выход

# Private Registry
docker login registry.example.com           # Авторизация
docker tag app registry.example.com/app    # Таг
docker push registry.example.com/app       # Push
docker pull registry.example.com/app       # Pull
```

---

## ЧАСТЬ 2: ПОЛЕЗНЫЕ ОПЦИИ И ФЛАГИ

### docker run опции для LLM приложений

```bash
# Порты
-p 8000:8000              # Маппинг портов
-p 127.0.0.1:8000:8000   # Только localhost
--expose 8000             # Только между контейнерами

# Переменные окружения
-e VAR=value              # Одна переменная
-e VAR=value -e VAR2=val2 # Несколько
--env-file .env           # Из файла

# Volumes
-v volume:/path           # Docker volume
-v /host:/container       # Bind mount
-v /path:ro               # Read-only

# Ресурсные лимиты
--cpus="2"                # 2 CPU cores
--cpuset-cpus="0,1"       # Конкретные ядра
--memory="4g"             # Максимум RAM
--memory-reservation="2g" # Мягкий лимит
--memory-swap="8g"        # Swap лимит

# GPU
--gpus all                # Все GPU
--gpus '"device=0,1"'     # GPU 0 и 1
--device /dev/nvidia*     # Прямой доступ

# Другое
-d                        # Detached mode
-it                       # Interactive TTY
--rm                      # Auto remove
--restart always          # Auto restart
--name my-app             # Имя контейнера
--hostname my-host        # Hostname
--network my-net          # Docker network
--link db:database        # Service discovery (deprecated)
--health-cmd="..."        # Health check
-w /app                   # Working directory
-u appuser                # Run as user
```

### Dockerfile инструкции

```dockerfile
# Базовые
FROM image                 # Base image
WORKDIR /path              # Set working directory
RUN command                # Выполнить в образе
COPY file /path            # Копировать с хоста
ADD file /path             # Копировать с распаковкой

# Окружение
ENV KEY value              # Переменная (permanent)
ARG KEY=default            # Build argument (temporary)

# Запуск
ENTRYPOINT ["cmd"]         # Основная команда
CMD ["arg1", "arg2"]       # Default аргументы
EXPOSE 8000                # Документирование porta

# Метаданные
LABEL key=value            # Метаданные
USER appuser               # Run as user
VOLUME /data               # Mount point

# Оптимизация
.dockerignore              # Исключить файлы

# Health
HEALTHCHECK CMD curl...    # Проверка здоровья
```

### docker-compose.yml опции

```yaml
services:
  app:
    image: image:tag                      # Образ
    build: .                              # Папка с Dockerfile
    ports: ["8000:8000"]                  # Порты
    environment:                          # Переменные
      VAR: value
    env_file: .env                        # Из файла
    volumes:                              # Volumes
      - my-volume:/data
      - ./code:/app
    depends_on:                           # Зависимости
      - db
      - redis
    networks: [my-net]                    # Сети
    restart: always                       # Перезагрузка
    deploy:                               # Resource limits
      resources:
        limits:
          cpus: '4'
          memory: 16G
        reservations:
          cpus: '2'
          memory: 8G
    healthcheck:                          # Health check
      test: ["CMD", "curl", "-f", "..."]
      interval: 30s
      timeout: 10s
      retries: 3
    labels:                               # Метаданные
      version: "1.0"
```

---

## ЧАСТЬ 3: PRODUCTION ЧЕКЛИСТ

### Pre-Deployment

- [ ] **Image Optimization**
  - [ ] Размер < 1GB для большинства LLM
  - [ ] Multi-stage build используется
  - [ ] .dockerignore правильно настроен
  - [ ] Base image специфичен (не latest)
  - [ ] Слои кэшируются корректно

- [ ] **Security**
  - [ ] Образ отсканирован (trivy, snyk)
  - [ ] Non-root пользователь
  - [ ] Никаких secrets в коде/образе
  - [ ] Только необходимые permissions
  - [ ] Read-only filesystem где возможно

- [ ] **Performance**
  - [ ] GPU memory профилирован
  - [ ] Build < 5 минут
  - [ ] Нет утечек памяти
  - [ ] Graceful shutdown реализован

- [ ] **Reliability**
  - [ ] Health checks определены
  - [ ] Restart policy установлена
  - [ ] Логирование централизовано
  - [ ] Monitoring метрики собираются
  - [ ] Алерты настроены

- [ ] **Documentation**
  - [ ] README инструкции
  - [ ] docker-compose.yml задокументирован
  - [ ] Environment variables описаны
  - [ ] Deployment процесс описан

---

## ЧАСТЬ 4: ТИПИЧНЫЕ ОШИБКИ И РЕШЕНИЯ

### Ошибки сборки

```bash
# ❌ Проблема: Very large image (> 2GB)
# ✓ Решение:
docker history image_name  # Найти толстые слои
# - Использовать multi-stage build
# - Удалять кэши apt после установки
# - Использовать slim base image

# ❌ Проблема: Slow builds (10+ минут)
# ✓ Решение:
export DOCKER_BUILDKIT=1   # Включить параллельную сборку
docker build -t app .       # Сборка с BuildKit
# - Оптимизировать порядок инструкций
# - Кэшировать requirements отдельно

# ❌ Проблема: Layer not found error
# ✓ Решение:
docker login registry.io    # Авторизоваться
# - Проверить теги образов
# - Убедиться что образ существует
```

### Ошибки запуска

```bash
# ❌ Проблема: Container exits immediately
# ✓ Решение:
docker logs container_name                    # Посмотреть ошибку
docker run -it image_name bash               # Debug интерактивно
# - Проверить ENTRYPOINT/CMD
# - Проверить рабочую директорию
# - Проверить переменные окружения

# ❌ Проблема: Port already in use
# ✓ Решение:
lsof -i :8000                 # Найти процесс на порту
docker ps -a | grep 8000      # Найти контейнер
docker stop container_id      # Остановить
# или использовать другой порт: -p 8001:8000

# ❌ Проблема: Out of Memory (OOM)
# ✓ Решение:
docker stats container_name   # Посмотреть использование
# Увеличить: --memory="16g"
# Или оптимизировать: модель меньше, batch size меньше
```

### Ошибки сети

```bash
# ❌ Проблема: Cannot connect to database
# ✓ Решение:
docker network inspect network_name         # Проверить сеть
docker exec app ping db                     # Пингануть по имени
# - Убедиться что в одной сети
# - Использовать имя контейнера, не localhost
# - Проверить depends_on в compose

# ❌ Проблема: DNS resolution fails
# ✓ Решение:
docker exec container nslookup service_name # Проверить DNS
docker network disconnect net container     # Переподключить
docker network connect net container
```

### GPU ошибки

```bash
# ❌ Проблема: GPU not found
# ✓ Решение:
docker run --rm --gpus all nvidia/cuda nvidia-smi  # Проверить
# - Установить NVIDIA Container Toolkit
# - sudo systemctl restart docker
# - Использовать: --gpus all

# ❌ Проблема: CUDA out of memory
# ✓ Решение:
nvidia-smi                                   # Посмотреть использование
# - Уменьшить batch size
# - Использовать quantization (int8, int4)
# - Использовать меньшую модель
# - torch.cuda.empty_cache() в коде

# ❌ Проблема: GPU visible но slow
# ✓ Решение:
# - Проверить PCIe bandwidth saturation
# - Проверить thermal throttling
# - Использовать tensor parallelism если несколько GPU
```

---

## ЧАСТЬ 5: PERFORMANCE TUNING TIPS

### Оптимизация Dockerfile

```dockerfile
# ✓ ПРАВИЛЬНО - от стабильного к нестабильному
FROM python:3.11-slim as builder

# Кэшируется первым
COPY requirements.txt .
RUN pip install --user -r requirements.txt

# Кэшируется реже
COPY . /app

# ❌ НЕПРАВИЛЬНО
FROM python:3.11-slim
COPY . /app                    # Меняется часто
RUN pip install -r requirements.txt  # Пересобирается часто
```

### Ускорение сборки

```bash
# Включить BuildKit
export DOCKER_BUILDKIT=1

# Использовать встроенный кэш
docker build -t app . \
  --build-arg BUILDKIT_INLINE_CACHE=1

# Параллельные стейджи в multi-stage
FROM python:3.11-slim as base

FROM base as deps            # Параллельно с source
RUN pip install -r requirements.txt

FROM base as source          # Параллельно с deps
COPY app/ .

FROM python:3.11-slim as final
COPY --from=deps /usr/local /usr/local
COPY --from=source /app /app
```

### Memory optimization

```python
# Python код для оптимизации памяти
import torch

# 1. Использовать smaller dtypes
model.half()  # float16
model.to(torch.float8)  # int8

# 2. Gradient checkpointing (если training)
torch.utils.checkpoint.checkpoint(model, input)

# 3. Flush memory
torch.cuda.empty_cache()

# 4. Monitor
print(f"Allocated: {torch.cuda.memory_allocated()/1e9:.2f}GB")
print(f"Reserved: {torch.cuda.memory_reserved()/1e9:.2f}GB")
```

### Network optimization

```yaml
# docker-compose.yml
version: '3.9'

services:
  api:
    # ✓ Правильно - одна сеть для всех
    networks:
      - internal
    # Минимизировать inter-container traffic
    
  db:
    networks:
      - internal
    # Использовать volumes для больших данных

networks:
  internal:
    driver: bridge
    # Специфичная подсеть для минимизации overhead
    ipam:
      config:
        - subnet: 172.20.0.0/16
```

---

## ЧАСТЬ 6: МОНИТОРИНГ И ЛОГИРОВАНИЕ

### Docker Built-in Monitoring

```bash
# Real-time stats
docker stats

# Historical data
docker inspect container_name | grep -i memory

# Events (все происходящие события)
docker events --filter type=container

# System info
docker system df  # Disk usage
docker system info
```

### Основные метрики для LLM

```bash
# GPU memory (через nvidia-smi)
nvidia-smi --query-gpu=index,memory.used,memory.total \
  --format=csv,noheader,nounits

# CPU/Memory in container
docker stats --no-stream --format \
  "table {{.Container}}\t{{.CPUPerc}}\t{{.MemUsage}}"

# Network I/O
docker stats --format "{{.NetIO}}"

# Latency measurement
time curl http://localhost:8000/api/predict
```

### Logging configuration

```yaml
# docker-compose.yml
services:
  app:
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
        labels: "service=llm-app"
```

---

## ЧАСТЬ 7: ОДНА МИНУТА ВОССТАНОВЛЕНИЯ

Если контейнер упал и нужно быстро понять почему:

```bash
# Шаг 1: Посмотреть логи
docker logs container_name | tail -50

# Шаг 2: Проверить exit code
docker inspect container_name | grep ExitCode

# Шаг 3: Запустить интерактивно
docker run -it image_name bash

# Шаг 4: Проверить ресурсы (если был OOM)
docker stats

# Шаг 5: Проверить сеть (если проблема с подключением)
docker network inspect network_name

# Шаг 6: Проверить образ (если проблема со сборкой)
docker history image_name

# Шаг 7: Пересобрать с debug
docker build --progress=plain -t app . 2>&1 | tail -100
```

---

## Заключение

Используйте эту шпаргалку как быстрый справочник. Основные моменты:

1. **docker ps/logs** - первое что запускать при проблемах
2. **docker exec** - для debug и troubleshooting
3. **docker-compose** - для локальной разработки и production
4. **Health checks** - ВСЕГДА добавлять в production
5. **Resource limits** - ВСЕГДА устанавливать

Keep calm and `docker logs -f` 🐳
