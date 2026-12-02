# mlops-airbnb-pipeline
ЧЕРНОВИК

TODO
дополнить по ходу проекта 

# Airbnb MLOps
Курсовой проект ML/DLOps.
Данные: Inside Airbnb.
Задача семинара: чтение CSV из S3.

## Что внутри

- `notebooks/` ноутбуки обучения и построения пайплайна
- `src/` скрипты обучения и API
- `Dockerfile.train` образ для обучения
- `Dockerfile.api` образ для API
- `compose.yaml` оркестрация обоих контейнеров

## Переменные окружения

Для доступа к S3 нужны:
- `S3_BUCKET` имя бакета
- `S3_KEY` ключ объекта (например `prepared/train.csv`)
- `S3_ENDPOINT` endpoint S3 (по умолчанию `https://storage.yandexcloud.net`)
- `AWS_ACCESS_KEY_ID` ключ доступа
- `AWS_SECRET_ACCESS_KEY` секретный ключ

Ключи не хранятся в репозитории. Для локального запуска создай `.env` файл (он в `.gitignore`).

## Запуск

Инструкция дполню после сборки

## Пример запроса

Появится после сборки API 