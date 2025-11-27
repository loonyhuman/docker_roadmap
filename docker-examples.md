# Docker для LLM: Готовые примеры и шаблоны

## РАЗДЕЛ 1: DOCKERFILE ШАБЛОНЫ

### Шаблон 1: Минимальное FastAPI приложение

```dockerfile
FROM python:3.11-slim

WORKDIR /app

# Установка системных зависимостей
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Копируем requirements первым (кэшируется)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Копируем приложение
COPY . .

# Создаём непривилегированного пользователя
RUN useradd -m -u 1000 appuser && chown -R appuser:appuser /app
USER appuser

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=40s --retries=3 \
    CMD curl -f http://localhost:8000/health || exit 1

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

**requirements.txt:**
```
fastapi==0.104.1
uvicorn[standard]==0.24.0
pydantic==2.5.0
python-dotenv==1.0.0
```

**main.py:**
```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI(title="LLM API")

@app.get("/health")
async def health():
    return {"status": "ok"}

@app.post("/predict")
async def predict(prompt: str):
    # Ваш LLM код здесь
    return {"response": "generated text"}

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

---

### Шаблон 2: LLM с GPU поддержкой (vLLM)

```dockerfile
FROM nvidia/cuda:12.1.0-devel-ubuntu22.04

ENV DEBIAN_FRONTEND=noninteractive \
    PYTHONUNBUFFERED=1

WORKDIR /app

# Базовые инструменты
RUN apt-get update && apt-get install -y --no-install-recommends \
    python3.11 \
    python3-pip \
    curl \
    git \
    wget \
    && rm -rf /var/lib/apt/lists/*

# Python зависимости для LLM
COPY requirements-llm.txt .
RUN pip install --no-cache-dir -r requirements-llm.txt

# Кэш для моделей
ENV HF_HOME=/app/models
VOLUME /app/models

# Приложение
COPY app/ .

# Пользователь
RUN useradd -m -u 1000 appuser && chown -R appuser:appuser /app
USER appuser

# Health check для LLM API
HEALTHCHECK --interval=30s --timeout=15s --start-period=60s --retries=3 \
    CMD curl -s -f http://localhost:8000/v1/models || exit 1

EXPOSE 8000

CMD ["python", "-m", "vllm.entrypoints.openai.api_server", \
     "--model", "${MODEL_NAME:-mistralai/Mistral-7B-Instruct-v0.1}", \
     "--tensor-parallel-size", "1", \
     "--host", "0.0.0.0", \
     "--port", "8000"]
```

**requirements-llm.txt:**
```
vllm==0.2.7
torch==2.1.0
transformers==4.36.0
safetensors==0.4.0
pydantic==2.5.0
fastapi==0.104.1
uvicorn==0.24.0
```

---

### Шаблон 3: Multi-stage build для RAG приложения

```dockerfile
# ============================================================
# Stage 1: Скачивание моделей (редко меняется, медленно)
# ============================================================
FROM python:3.11-slim as model-downloader

RUN pip install --no-cache-dir huggingface-hub

COPY download_models.py .

# Скачиваем embedding модель и LLM
RUN python download_models.py

# ============================================================
# Stage 2: Зависимости Python (меняется чаще чем модели)
# ============================================================
FROM python:3.11-slim as builder

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --user --no-cache-dir -r requirements.txt

# ============================================================
# Stage 3: Runtime (финальный образ)
# ============================================================
FROM python:3.11-slim

WORKDIR /app

ENV PYTHONUNBUFFERED=1 \
    PATH=/root/.local/bin:$PATH

# Копируем модели из stage 1
COPY --from=model-downloader /root/.cache /root/.cache

# Копируем зависимости из stage 2
COPY --from=builder /root/.local /root/.local

# Копируем код приложения
COPY app/ .
COPY .env.example .env

# Non-root пользователь
RUN useradd -m -u 1000 appuser && chown -R appuser:appuser /app
USER appuser

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=10s --start-period=40s --retries=3 \
    CMD curl -f http://localhost:8000/health || exit 1

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

**download_models.py:**
```python
from huggingface_hub import snapshot_download

# Embedding модель
snapshot_download("sentence-transformers/all-MiniLM-L6-v2")

# LLM модель
snapshot_download("mistralai/Mistral-7B-Instruct-v0.1",
                 allow_patterns=["*.safetensors", "*.json", "*.txt"])

print("✓ Models downloaded successfully")
```

---

### Шаблон 4: Training контейнер для fine-tuning

```dockerfile
FROM nvidia/cuda:12.1.0-devel-ubuntu22.04

ENV DEBIAN_FRONTEND=noninteractive \
    PYTHONUNBUFFERED=1 \
    HF_HOME=/models

WORKDIR /app

# Установка Python 3.11
RUN apt-get update && apt-get install -y --no-install-recommends \
    python3.11 python3-pip \
    git wget curl \
    && rm -rf /var/lib/apt/lists/*

# Training зависимости
RUN pip install --no-cache-dir \
    torch==2.1.0 \
    transformers==4.36.0 \
    datasets==2.14.0 \
    peft==0.7.0 \
    bitsandbytes==0.41.0 \
    wandb==0.16.0 \
    tensorboard==2.14.1

COPY training_script.py .
COPY data/ /data/

VOLUME /models

# Non-root user (опционально для training)
RUN useradd -m -u 1000 trainer
USER trainer

# Training обычно требует много времени, поэтому no healthcheck

ENTRYPOINT ["python", "training_script.py"]
```

**training_script.py (пример):**
```python
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer, TrainingArguments, Trainer
from datasets import load_dataset

model_name = "mistralai/Mistral-7B"
output_dir = "/models/output"

# Load model and tokenizer
model = AutoModelForCausalLM.from_pretrained(model_name)
tokenizer = AutoTokenizer.from_pretrained(model_name)

# Load dataset
dataset = load_dataset("wikitext", "wikitext-2")

# Training arguments
training_args = TrainingArguments(
    output_dir=output_dir,
    num_train_epochs=3,
    per_device_train_batch_size=4,
    save_steps=100,
    save_total_limit=2,
    logging_steps=10,
)

# Trainer
trainer = Trainer(
    model=model,
    args=training_args,
    train_dataset=dataset["train"],
)

trainer.train()
model.save_pretrained(output_dir)
```

---

## РАЗДЕЛ 2: DOCKER-COMPOSE ПРИМЕРЫ

### Пример 1: Локальная разработка FastAPI + PostgreSQL

```yaml
version: '3.9'

services:
  postgres:
    image: postgres:15-alpine
    container_name: llm-db
    environment:
      POSTGRES_USER: ${DB_USER:-dev}
      POSTGRES_PASSWORD: ${DB_PASSWORD:-devpass}
      POSTGRES_DB: ${DB_NAME:-llm_db}
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/01-init.sql
    ports:
      - "5432:5432"
    networks:
      - dev-net
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER:-dev}"]
      interval: 10s
      timeout: 5s
      retries: 5

  api:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: llm-api
    environment:
      DATABASE_URL: postgresql://${DB_USER:-dev}:${DB_PASSWORD:-devpass}@postgres:5432/${DB_NAME:-llm_db}
      PYTHONUNBUFFERED: 1
      DEBUG: "true"
    volumes:
      - ./app:/app:cached
      - ./models:/app/models:cached
    ports:
      - "8000:8000"
    depends_on:
      postgres:
        condition: service_healthy
    networks:
      - dev-net
    command: uvicorn main:app --reload --host 0.0.0.0

volumes:
  postgres_data:

networks:
  dev-net:
    driver: bridge
```

**.env файл:**
```
DB_USER=llm_user
DB_PASSWORD=secure_password_123
DB_NAME=llm_db
LOG_LEVEL=INFO
```

---

### Пример 2: Production RAG стек

```yaml
version: '3.9'

services:
  # Reverse proxy
  traefik:
    image: traefik:v2.10
    command:
      - "--api.insecure=true"
      - "--providers.docker=true"
      - "--entrypoints.web.address=:80"
      - "--entrypoints.websecure.address=:443"
    ports:
      - "80:80"
      - "443:443"
      - "8080:8080"  # Dashboard
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    networks:
      - frontend

  # LLM Inference Service
  llm:
    image: vllm/vllm-openai:v0.2.7
    container_name: llm-service
    restart: always
    environment:
      - CUDA_VISIBLE_DEVICES=${GPU_ID:-0}
      - MODEL_NAME=${LLM_MODEL:-mistralai/Mistral-7B-Instruct-v0.1}
      - TENSOR_PARALLEL_SIZE=1
      - GPU_MEMORY_UTILIZATION=0.9
    volumes:
      - hf-cache:/root/.cache
      - ./models:/models:ro
    ports:
      - "8000:8000"
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              device_ids: ["${GPU_ID:-0}"]
              capabilities: [gpu]
        limits:
          cpus: "4"
          memory: 16G
    networks:
      - backend
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/v1/models"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 60s
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.llm.rule=Host(`api.local`) && PathPrefix(`/v1`)"
      - "traefik.http.services.llm.loadbalancer.server.port=8000"

  # Embedding Service
  embeddings:
    image: ghcr.io/huggingface/text-embeddings-inference:0.6.0
    container_name: embedding-service
    restart: always
    environment:
      - CUDA_VISIBLE_DEVICES=${GPU_ID:-1}
      - MODEL_NAME=${EMBEDDING_MODEL:-sentence-transformers/all-MiniLM-L6-v2}
    volumes:
      - hf-cache:/root/.cache
    ports:
      - "8001:80"
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              device_ids: ["${GPU_ID:-1}"]
              capabilities: [gpu]
        limits:
          cpus: "2"
          memory: 8G
    networks:
      - backend
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost/info"]
      interval: 30s
      timeout: 5s
      retries: 3

  # Vector Database
  qdrant:
    image: qdrant/qdrant:v1.7.0
    container_name: vector-db
    restart: always
    environment:
      - QDRANT_API_KEY=${QDRANT_API_KEY:-dev-key}
    volumes:
      - qdrant-data:/qdrant/storage
    ports:
      - "6333:6333"
    networks:
      - backend
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:6333/health"]
      interval: 10s
      timeout: 5s
      retries: 3

  # PostgreSQL для метаданных
  postgres:
    image: postgres:15-alpine
    container_name: metadata-db
    restart: always
    environment:
      POSTGRES_USER: ${POSTGRES_USER:-rag_user}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-secure123}
      POSTGRES_DB: ${POSTGRES_DB:-rag_db}
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/01-init.sql
    ports:
      - "5432:5432"
    networks:
      - backend
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER:-rag_user}"]
      interval: 10s
      timeout: 5s
      retries: 5

  # Redis для кэша и sessions
  redis:
    image: redis:7-alpine
    container_name: cache-layer
    restart: always
    command: redis-server --appendonly yes --requirepass ${REDIS_PASSWORD:-redis123}
    volumes:
      - redis-data:/data
    ports:
      - "6379:6379"
    networks:
      - backend
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 3

  # Main RAG Application
  rag-api:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: rag-api
    restart: always
    environment:
      - ENVIRONMENT=production
      - DEBUG=false
      - LOG_LEVEL=${LOG_LEVEL:-INFO}
      - DATABASE_URL=postgresql://${POSTGRES_USER:-rag_user}:${POSTGRES_PASSWORD:-secure123}@postgres:5432/${POSTGRES_DB:-rag_db}
      - QDRANT_URL=http://qdrant:6333
      - QDRANT_API_KEY=${QDRANT_API_KEY:-dev-key}
      - LLM_API_URL=http://llm:8000/v1
      - EMBEDDING_API_URL=http://embeddings
      - REDIS_URL=redis://:${REDIS_PASSWORD:-redis123}@redis:6379
      - SECRET_KEY=${SECRET_KEY:-change-me-in-production}
      - ALLOWED_ORIGINS=${ALLOWED_ORIGINS:-http://localhost:3000}
    volumes:
      - ./backend:/app
      - app-cache:/app/.cache
    ports:
      - "8010:8000"
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
      qdrant:
        condition: service_healthy
      llm:
        condition: service_healthy
      embeddings:
        condition: service_healthy
    networks:
      - frontend
      - backend
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.api.rule=PathPrefix(`/api`)"
      - "traefik.http.services.api.loadbalancer.server.port=8000"

  # Frontend (опционально)
  frontend:
    image: node:20-alpine
    container_name: rag-frontend
    restart: always
    working_dir: /app
    volumes:
      - ./frontend:/app
    ports:
      - "3000:3000"
    environment:
      - REACT_APP_API_URL=http://localhost/api
    networks:
      - frontend
    command: npm start

volumes:
  postgres-data:
  redis-data:
  qdrant-data:
  hf-cache:
  app-cache:

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
```

**.env.production:**
```
# Database
POSTGRES_USER=rag_user_prod
POSTGRES_PASSWORD=very_secure_password_change_me
POSTGRES_DB=rag_db_prod

# Redis
REDIS_PASSWORD=redis_secure_password

# Qdrant
QDRANT_API_KEY=qdrant_api_key_secure

# LLM Models
LLM_MODEL=mistralai/Mistral-7B-Instruct-v0.1
EMBEDDING_MODEL=sentence-transformers/all-MiniLM-L6-v2

# GPU
GPU_ID=0

# App
SECRET_KEY=generate_secure_key_with_secrets_module
ALLOWED_ORIGINS=https://yourdomain.com

# Logging
LOG_LEVEL=INFO
```

---

### Пример 3: Batch Processing с очередью

```yaml
version: '3.9'

services:
  redis:
    image: redis:7-alpine
    container_name: job-queue
    volumes:
      - redis-data:/data
    networks:
      - processing

  worker-1:
    build: .
    container_name: worker-1
    restart: always
    environment:
      - WORKER_ID=1
      - REDIS_URL=redis://redis:6379
      - CUDA_VISIBLE_DEVICES=0
      - BATCH_SIZE=32
    depends_on:
      - redis
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]
    networks:
      - processing
    command: python worker.py

  worker-2:
    build: .
    container_name: worker-2
    restart: always
    environment:
      - WORKER_ID=2
      - REDIS_URL=redis://redis:6379
      - CUDA_VISIBLE_DEVICES=1
      - BATCH_SIZE=32
    depends_on:
      - redis
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]
    networks:
      - processing
    command: python worker.py

  api:
    build:
      context: ./api
    container_name: batch-api
    restart: always
    ports:
      - "8000:8000"
    environment:
      - REDIS_URL=redis://redis:6379
    depends_on:
      - redis
    networks:
      - processing
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 10s
      retries: 3

volumes:
  redis-data:

networks:
  processing:
```

**worker.py (пример):**
```python
import os
import redis
import json
from llm import LLMModel

redis_client = redis.from_url(os.getenv('REDIS_URL'))
worker_id = os.getenv('WORKER_ID')
model = LLMModel()

def process_job(job_data):
    """Process a single job"""
    prompt = job_data['prompt']
    result = model.generate(prompt)
    return {'result': result, 'worker_id': worker_id}

def main():
    print(f"Worker {worker_id} started")
    while True:
        # Получить job из очереди
        job = redis_client.blpop('job_queue', timeout=1)
        if job:
            _, job_json = job
            job_data = json.loads(job_json)
            job_id = job_data['id']
            
            try:
                result = process_job(job_data)
                redis_client.set(f'result:{job_id}', json.dumps(result))
                redis_client.expire(f'result:{job_id}', 3600)  # 1 hour TTL
            except Exception as e:
                redis_client.set(f'error:{job_id}', str(e))
                print(f"Error processing job {job_id}: {e}")

if __name__ == '__main__':
    main()
```

---

## РАЗДЕЛ 3: CI/CD ПРИМЕР

### GitHub Actions workflow

```yaml
name: Build and Deploy LLM App

on:
  push:
    branches: [main, develop]
    paths:
      - 'app/**'
      - 'Dockerfile'
      - '.github/workflows/**'
  pull_request:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=ref,event=branch
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}
            type=sha,prefix={{branch}}-

      - name: Build and push Docker image
        uses: docker/build-push-action@v5
        with:
          context: .
          push: ${{ github.event_name != 'pull_request' }}
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  scan:
    runs-on: ubuntu-latest
    needs: build-and-push
    if: github.event_name == 'pull_request'

    steps:
      - name: Run Trivy vulnerability scanner
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}
          format: 'sarif'
          output: 'trivy-results.sarif'
          severity: 'HIGH,CRITICAL'

      - name: Upload Trivy results
        uses: github/codeql-action/upload-sarif@v2
        with:
          sarif_file: 'trivy-results.sarif'

  deploy-production:
    runs-on: ubuntu-latest
    needs: [build-and-push, scan]
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'

    steps:
      - name: SSH to production server
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.PROD_SERVER_IP }}
          username: ${{ secrets.PROD_USERNAME }}
          key: ${{ secrets.PROD_SSH_KEY }}
          script: |
            cd /app/llm-service
            docker-compose pull
            docker-compose up -d
            docker-compose logs -f
```

---

## РАЗДЕЛ 4: DOCKERFILE FOR OPTIMIZATION

### Сравнение: неоптимизированный vs оптимизированный

**❌ Неоптимизированный (~ 2.5 GB):**
```dockerfile
FROM ubuntu:22.04

RUN apt-get update
RUN apt-get install -y python3 python3-pip
RUN pip install torch transformers numpy pandas

COPY . /app
WORKDIR /app
RUN pip install -r requirements.txt

COPY app.py /app/
EXPOSE 8000
CMD ["python3", "app.py"]
```

**✓ Оптимизированный (~ 450 MB):**
```dockerfile
# Multi-stage build
FROM python:3.11-slim as builder

WORKDIR /app
COPY requirements.txt .
RUN pip install --user --no-cache-dir -r requirements.txt

# Final stage
FROM python:3.11-slim

WORKDIR /app
COPY --from=builder /root/.local /root/.local
COPY app.py .

ENV PATH=/root/.local/bin:$PATH \
    PYTHONUNBUFFERED=1

RUN useradd -m -u 1000 appuser && chown -R appuser /app
USER appuser

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=10s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')"

CMD ["python", "app.py"]
```

**Результат:** 5x уменьшение размера + 3x ускорение сборки!

---

Используйте эти примеры как отправную точку для вашего проекта. Адаптируйте под ваши нужды! 🚀
