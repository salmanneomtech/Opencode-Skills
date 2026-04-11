---
name: docker-3d
description: |
  Containerize WebGL, Three.js, and 3D applications with Docker for deployment.
  Use when user mentions Docker container, WebGL in Docker, Three.js deployment,
  3D app containerization, headless browser for 3D, puppeteer 3D screenshots,
  WebGL Docker image, nginx 3D serving, GPU in Docker, nvidia-docker,
  containerize Three.js app, or wants to deploy 3D web apps with Docker.
  Also triggers for Docker compose with 3D services, GPU acceleration in containers,
  or rendering 3D scenes server-side.
---

# Docker for 3D Web Applications

Containerize WebGL, Three.js, and other 3D applications for deployment and CI/CD.

## Why Containerize 3D Apps?

```
Benefits:
✓ Consistent environment (no driver issues)
✓ Easy scaling
✓ CI/CD integration
✓ GPU passthrough support
✓ Cross-platform deployment
```

## Basic Three.js Docker Setup

### Dockerfile

```dockerfile
FROM node:20-alpine AS builder

WORKDIR /app
COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

# Production image
FROM node:20-alpine AS runner
WORKDIR /app

ENV NODE_ENV=production

COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./package.json

EXPOSE 3000

CMD ["node", "server.js"]
```

### Multi-Stage for Vite/React-Three-Fiber

```dockerfile
# Build stage
FROM node:20-alpine AS builder

WORKDIR /app
COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

# Production stage
FROM node:20-alpine AS runner
WORKDIR /app

ENV NODE_ENV=production

# Copy built assets
COPY --from=builder /app/dist ./dist

# Install serve for static file serving
RUN npm install -g serve

EXPOSE 3000
CMD ["serve", "-s", "dist", "-l", "3000"]
```

## Nginx Deployment

### nginx.conf

```nginx
server {
    listen 80;
    server_name localhost;
    root /usr/share/nginx/html;
    index index.html;

    # Gzip compression
    gzip on;
    gzip_types text/plain text/css application/json application/javascript 
               text/xml application/xml application/xml+rss text/javascript;

    # Cache control for 3D assets
    location ~* \.(glb|gltf|obj|fbx)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # Cache textures
    location ~* \.(png|jpg|jpeg|webp|ktx2)$ {
        expires 6M;
        add_header Cache-Control "public";
    }

    # SPA routing
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

### Docker Compose

```yaml
version: '3.8'

services:
  web:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000"]
      interval: 30s
      timeout: 10s
      retries: 3
```

## WebGL in Docker (Headless)

### Puppeteer with WebGL

```dockerfile
FROM node:20-bullseye

# Install Chromium dependencies
RUN apt-get update && apt-get install -y \
    chromium \
    chromium-sandbox \
    fonts-liberation \
    libasound2 \
    libatk-bridge2.0-0 \
    libatk1.0-0 \
    libcups2 \
    libdbus-1-3 \
    libdrm2 \
    libgbm1 \
    libgtk-3-0 \
    libnspr4 \
    libnss3 \
    libx11-xcb1 \
    libxcomposite1 \
    libxdamage1 \
    libxrandr2 \
    xdg-utils \
    --no-install-recommends

# Install Puppeteer
RUN npm install -g puppeteer

# Use Chrome instead of Chromium
ENV PUPPETEER_EXECUTABLE_PATH=/usr/bin/chromium
ENV PUPPETEER_CHROMIUM_ARGS=--no-sandbox,--disable-setuid-sandbox,--disable-dev-shm-usage
```

### 3D Screenshot Service

```javascript
// screenshot-service.js
const puppeteer = require('puppeteer');

async function capture3DScene(url, options = {}) {
  const browser = await puppeteer.launch({
    headless: 'new',
    args: [
      '--no-sandbox',
      '--disable-setuid-sandbox',
      '--disable-dev-shm-usage',
      '--enable-webgl',
      '--use-gl=swiftshader',
      '--ignore-gpu-blocklist'
    ]
  });

  const page = await browser.newPage();
  
  // Set viewport
  await page.setViewport({
    width: options.width || 1920,
    height: options.height || 1080
  });

  await page.goto(url, { waitUntil: 'networkidle0' });
  
  // Wait for scene to render
  await page.evaluate(() => {
    return new Promise((resolve) => {
      if (window.sceneReady) {
        resolve();
      } else {
        window.addEventListener('scene-ready', resolve);
      }
    });
  });

  await new Promise(r => setTimeout(r, 1000)); // Buffer

  const screenshot = await page.screenshot({
    type: options.format || 'png',
    encoding: 'binary',
    fullPage: options.fullPage || false
  });

  await browser.close();
  return screenshot;
}
```

## GPU Support (NVIDIA)

### nvidia-docker Setup

```dockerfile
FROM nvidia/cuda:12.0.0-base-ubuntu22.04

# Install Node.js
RUN apt-get update && apt-get install -y \
    nodejs \
    npm \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY package*.json ./
RUN npm ci

COPY . .

# WebGL with GPU acceleration
CMD ["node", "server.js"]
```

### docker-compose.yml with GPU

```yaml
version: '3.8'

services:
  webgl-renderer:
    build: .
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]
    environment:
      - NODE_ENV=production
      - DISPLAY=:0

  web:
    build: ./web
    ports:
      - "3000:3000"
    depends_on:
      - webgl-renderer
```

## Three.js Server-Side Rendering

### Dockerfile for SSR

```dockerfile
FROM node:20-alpine AS builder

WORKDIR /app
COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

# Three.js SSR with headless Chrome
FROM node:20-alpine

WORKDIR /app

# Install Chromium for SSR
RUN apk add --no-cache \
    chromium \
    harfbuzz \
    ffmpeg \
    libexif \
    freetype

ENV PUPPETEER_SKIP_CHROMIUM_DOWNLOAD=true
ENV PUPPETEER_EXECUTABLE_PATH=/usr/bin/chromium-browser

COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules

EXPOSE 3000
CMD ["node", "ssr-server.js"]
```

### SSR 3D Rendering

```javascript
// ssr-server.js
const puppeteer = require('puppeteer');
const express = require('express');

const app = express();

app.get('/render/:sceneId', async (req, res) => {
  const browser = await puppeteer.launch({
    headless: 'new',
    args: ['--no-sandbox', '--disable-setuid-sandbox']
  });

  const page = await browser.newPage();
  
  // Set 3D scene URL
  const sceneUrl = `https://your-app.com/scene/${req.params.sceneId}`;
  await page.goto(sceneUrl);

  // Wait for Three.js to render
  await page.evaluate(() => {
    return new Promise((resolve) => {
      if (window.renderer && window.renderer.info.render.frame === 1) {
        resolve();
      } else {
        window.addEventListener('render-complete', resolve);
        setTimeout(resolve, 5000); // Fallback
      }
    });
  });

  const buffer = await page.screenshot({
    type: 'png',
    encoding: 'binary'
  });

  res.set('Content-Type', 'image/png');
  res.send(buffer);

  await browser.close();
});

app.listen(3000);
```

## Docker Compose Full Stack

```yaml
version: '3.8'

services:
  # Frontend
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    environment:
      - REACT_APP_API_URL=http://api:4000
      - REACT_APP_WS_URL=ws://api:4000
    depends_on:
      - api

  # API with WebSocket
  api:
    build:
      context: ./api
      dockerfile: Dockerfile
    ports:
      - "4000:4000"
    environment:
      - DATABASE_URL=postgres://postgres:password@db:5432/app
      - REDIS_URL=redis://redis:6379
    depends_on:
      - db
      - redis

  # PostgreSQL
  db:
    image: postgres:15-alpine
    environment:
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=app
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  # Redis
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data

  # 3D Renderer (Puppeteer)
  renderer:
    build:
      context: ./renderer
      dockerfile: Dockerfile
    environment:
      - NODE_ENV=production
    deploy:
      replicas: 2

volumes:
  postgres_data:
  redis_data:
```

## CI/CD with GitHub Actions

```yaml
# .github/workflows/docker.yml
name: Docker Build & Push

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
        
      - name: Cache Docker layers
        uses: actions/cache@v3
        with:
          path: /tmp/.buildx-cache
          key: ${{ runner.os }}-buildx-${{ hashFiles('**/Dockerfile') }}
          
      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: ${{ github.ref == 'refs/heads/main' }}
          tags: ${{ secrets.DOCKER_HUB_USER }}/my-3d-app:latest
          cache-from: type=local,src=/tmp/.buildx-cache
          cache-to: type=local,dest=/tmp/.buildx-cache-new,mode=max
          
      - name: Move cache
        run: |
          rm -rf /tmp/.buildx-cache
          mv /tmp/.buildx-cache-new /tmp/.buildx-cache

  test:
    runs-on: ubuntu-latest
    needs: build
    
    services:
      - image: ${{ secrets.DOCKER_HUB_USER }}/my-3d-app:latest
        ports:
          - 3000:3000
    
    steps:
      - name: Run E2E tests
        run: |
          npx playwright test --project=chromium
```

## Optimization

### Multi-Stage Build (Smallest Image)

```dockerfile
# Builder
FROM node:20-alpine AS builder
WORKDIR /app
COPY . .
RUN npm ci && npm run build

# Production
FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production

# Only copy what's needed
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./package.json

EXPOSE 3000
CMD ["node", "server.js"]
```

### Static Site Optimization

```dockerfile
FROM alpine:latest AS uploader
RUN apk add --no-cache nginx

COPY nginx.conf /etc/nginx/http.d/default.conf
COPY --from=builder /app/dist /usr/share/nginx/html

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]

# Final size: ~25MB vs ~150MB for Node
```

## Troubleshooting

### WebGL Not Working in Docker

```dockerfile
# Enable WebGL in container
RUN apt-get update && apt-get install -y \
    mesa-utils \
    libgl1-mesa-dri \
    libglapi-mesa \
    libosmesa6

# Chromium with WebGL
CMD ["chromium", "--enable-webgl", "--use-gl=angle", "--use-angle=swiftshader"]
```

### GPU Passthrough Issues

```bash
# Check NVIDIA runtime
docker run --rm --gpus all nvidia/cuda:12.0.0-base-ubuntu22.04 nvidia-smi

# Install nvidia-container-toolkit
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add -
curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | \
    sudo tee /etc/apt/sources.list.d/nvidia-docker.list
sudo apt-get update && sudo apt-get install -y nvidia-container-toolkit
sudo systemctl restart docker
```

### Memory Issues

```yaml
# docker-compose.yml
services:
  renderer:
    build: .
    shm_size: '2gb'  # Fix /dev/shm size
    environment:
      - NODE_OPTIONS=--max-old-space-size=4096
```

## Resources

- [Docker WebGL](https://github.com/joedrago/docker-webgl)
- [Puppeteer Docker](https://github.com/buildkite/docker-puppeteer)
- [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/)
- [Three.js SSR](https://threejs.org/examples/webxr_vr_paint.html)
