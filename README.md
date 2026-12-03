# DevOps Final Project

## Описание

Node.js-приложение с Docker Compose, CI/CD
и мониторингом через Prometheus и Grafana.

## Стек технологий

- Node.js 20
- Express
- prom-client
- Docker
- Docker Compose
- GitHub Actions
- GitHub Container Registry
- Prometheus
- Grafana

## Маршруты

- GET / — имя проекта
- GET /health — статус приложения
- GET /metrics — метрики Prometheus

## Локальный запуск

1. docker compose config --quiet
2. docker compose up -d --build
3. Открыть адреса приложения, Prometheus и Grafana.

## CI/CD

Jobs: lint, test, build-and-push.
build-and-push запускается только при push в main после успешных lint и test.

## Мониторинг

- Target app в Prometheus: http://localhost:9090/targets (статус UP)
- Data source Grafana: http://prometheus:9090
- Дашборд: две панели — HTTP requests per second и Node.js memory (MiB)

## Проверки
Invoke-WebRequest -UseBasicParsing http://localhost:3000/
Invoke-RestMethod http://localhost:3000/health
(Invoke-WebRequest -UseBasicParsing http://localhost:3000/metrics).Content
docker compose ps
docker compose logs --tail=50 app


## Автор

Имя Фамилия, группа, дата