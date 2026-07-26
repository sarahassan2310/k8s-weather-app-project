# Weather Application (Microservices)

## Overview

This project is a microservices-based Weather Application deployed on Kubernetes.

The application allows users to:

- Register
- Login
- Search weather by city
- View live weather information

## Architecture

- UI Service (Python)
- Authentication Service (Go)
- Weather Service (Go)
- PostgreSQL
- OpenWeather API

## Features

- User Authentication
- JWT-based Authorization
- Live Weather Data
- RESTful APIs
- Kubernetes Deployment
- Dockerized Services

## Technologies

- Go
- Python
- PostgreSQL
- Docker
- Kubernetes
- Ingress
- ConfigMaps
- Secrets
- JWT
- REST API

## Project Structure

```
weather-app/
│
├── auth-service/
├── weather-service/
├── ui-service/
├── database/
├── kubernetes/
│   ├── deployments/
│   ├── services/
│   ├── ingress/
│   ├── configmaps/
│   └── secrets/
└── README.md
```

## Deployment

```bash
docker build
docker push

kubectl apply -f .
```

## Kubernetes Resources

- Deployment
- Service
- Ingress
- ConfigMap
- Secret

## Application Flow

1. User registers.
2. Auth Service stores credentials in PostgreSQL.
3. User logs in.
4. Auth Service returns a JWT token.
5. User searches for a city.
6. Weather Service requests data from OpenWeather API.
7. UI displays the weather information.

## Future Improvements

- Redis Caching
- Prometheus & Grafana Monitoring
- HTTPS with Cert-Manager
- Horizontal Pod Autoscaler (HPA)
- CI/CD using Jenkins or GitHub Actions
- Helm Charts
- Argo CD
