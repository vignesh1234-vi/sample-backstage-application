# Docker Deployment

## Create Docker Network

```bash
docker network create backstage-app-network
```

## Build Docker Images

```bash
docker build -t sample-backend:1.0 ./backend
docker build -t sample-frontend:2.0 ./frontend
```

## Deploy Backend

```bash
docker run -d \
  --name sample-backend \
  --network backstage-app-network \
  --network-alias backend \
  --restart unless-stopped \
  sample-backend:1.0
```

## Deploy Frontend

```bash
docker run -d \
  --name sample-frontend \
  --network backstage-app-network \
  --restart unless-stopped \
  -p 8080:3000 \
  sample-frontend:2.0
```

## Access Application

http://98.95.98.167:8080/
