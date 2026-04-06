# Лабораторная работа №5: Kubernetes

## Цель работы

Изучить основы Kubernetes: контейнеризацию приложений, создание YAML-манифестов и развертывание сервисов в кластере.

## Описание проекта

В работе реализованы два приложения:

- **frontend** — веб-интерфейс на Node.js
- **backend** — REST API на Go

Frontend обращается к backend по внутреннему сервису Kubernetes.  
Оба приложения упакованы в Docker-образы и развернуты в Kubernetes в отдельном namespace `lab5`.

## Структура проекта

lab5-kubernetes/
- examples/
  - frontend/
    - app.js
    - package.json
    - Dockerfile
    - public/
      - index.html
  - backend/
    - main.go
    - go.mod
    - Dockerfile
- k8s-manifests/
  - namespace.yaml
  - frontend-deployment.yaml
  - frontend-service.yaml
  - backend-deployment.yaml
  - backend-service.yaml
- README.md

## Используемые технологии

- Docker
- Kubernetes
- Node.js
- Go
- kubectl

## Сборка Docker-образов

### Frontend

```
cd examples/frontend
docker build -t k8s-frontend:1.0 .
```

### Backend

```
cd examples/backend
docker build -t k8s-backend:1.0 .
```
-----
# Развёртывание Kubernetes
```
kubectl apply -f k8s-manifests/namespace.yaml
kubectl apply -f k8s-manifests/backend-deployment.yaml
kubectl apply -f k8s-manifests/backend-service.yaml
kubectl apply -f k8s-manifests/frontend-deployment.yaml
kubectl apply -f k8s-manifests/frontend-service.yaml
```

## Проверка ресурсов
```
kubectl get namespaces
kubectl get deployments -n lab5
kubectl get pods -n lab5
kubectl get services -n lab5
```

# Реализовано
* отдельный namespace lab5
* deployment для frontend
* deployment для backend
* service типа NodePort для frontend
* service типа ClusterIP для backend
* взаимодействие frontend с backend внутри кластера
* проверки liveness и readiness

# Итог

В ходе лабораторной работы были изучены основные сущности Kubernetes: Pod, Deployment, Service и Namespace.
Было выполнено развертывание двух контейнеризированных приложений и настроено их взаимодействие внутри кластера.