
## 常用指令

### 容器管理

```bash
# 运行容器
docker run nginx
docker run -d -p 80:80 nginx  # 后台运行，端口映射
docker run -it ubuntu bash    # 交互式运行

# 列出容器
docker ps              # 运行中的容器
docker ps -a           # 所有容器（包括停止的）

# 停止容器
docker stop <容器ID>
docker stop $(docker ps -q)  # 停止所有运行中的容器

# 启动容器
docker start <容器ID>

# 重启容器
docker restart <容器ID>

# 删除容器
docker rm <容器ID>
docker rm $(docker ps -a -q)  # 删除所有停止的容器

# 查看容器日志
docker logs <容器ID>
docker logs -f <容器ID>  # 实时查看
```

### 镜像管理

```bash
# 搜索镜像
docker search nginx

# 拉取镜像
docker pull nginx
docker pull nginx:1.21-alpine  # 指定版本和标签

# 列出镜像
docker images
docker image ls

# 删除镜像
docker rmi <镜像ID>
docker rmi $(docker images -q)  # 删除所有镜像（谨慎使用）

# 构建镜像
docker build -t myapp:v1.0 .
docker build -f Dockerfile.prod -t myapp:prod .

# 查看镜像历史
docker history <镜像ID>

# 查看镜像详细信息
docker inspect <镜像ID>
```

### 数据卷管理

```bash
# 创建数据卷
docker volume create myvolume

# 列出数据卷
docker volume ls

# 查看数据卷详情
docker volume inspect myvolume

# 删除数据卷
docker volume rm myvolume
docker volume prune  # 删除未使用的卷

# 使用数据卷运行容器
docker run -d -v myvolume:/app nginx

# 挂载主机目录
docker run -d -v D:/data:/app nginx
docker run -d -v "${PWD}/data":/app nginx  # 当前目录下的data文件夹
```

### 网络管理

```bash
# 查看网络
docker network ls

# 创建网络
docker network create mynetwork

# 连接容器到网络
docker network connect mynetwork mycontainer

# 断开容器网络
docker network disconnect mynetwork mycontainer

# 查看网络详情
docker network inspect mynetwork

# 删除网络
docker network rm mynetwork
docker network prune  # 删除未使用的网络
```

### 系统信息和管理

```bash
# 查看Docker系统信息
docker info
docker version

# 查看磁盘使用情况
docker system df

# 清理系统（删除未使用的容器、网络、镜像、卷）
docker system prune
docker system prune -a  # 删除所有未使用的镜像
docker system prune -a --volumes  # 包含未使用的卷

# 查看资源使用情况
docker stats
docker stats <容器ID>  # 查看特定容器

# 复制文件
docker cp <容器ID>:/path/to/file ./
docker cp ./localfile <容器ID>:/path/to/
```

### Docker Compose 相关

```bash
# 启动服务
docker-compose up
docker-compose up -d  # 后台运行

# 停止服务
docker-compose down
docker-compose down -v  # 同时删除数据卷

# 构建服务
docker-compose build
docker-compose build --no-cache  # 无缓存构建

# 查看服务状态
docker-compose ps

# 查看服务日志
docker-compose logs
docker-compose logs -f  # 实时查看
docker-compose logs <服务名>  # 查看特定服务

# 重新启动服务
docker-compose restart
docker-compose restart <服务名>

# 扩展服务
docker-compose up -d --scale web=3  # 启动3个web服务实例
```


## 最佳实践

### 1. 镜像优化

```dockerfile
# 使用多阶段构建
FROM node:16-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

FROM node:16-alpine AS runtime
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY . .
CMD ["node", "app.js"]
```

### 2. 资源限制

```bash
# 限制容器资源使用
docker run -d \
  --memory="256m" \
  --cpus="0.5" \
  nginx

# 在Docker Desktop中设置全局资源限制
Settings → Resources → Advanced
```

### 3. 安全配置

```bash
# 使用非root用户
docker run -u 1000:1000 nginx

# 只读文件系统
docker run --read-only nginx

# 限制权限
docker run --cap-drop ALL nginx
```

#### 4. 数据持久化

```bash
# 命名卷（推荐）
docker run -d -v postgres_data:/var/lib/postgresql/data postgres

# 绑定挂载
docker run -d -v D:/docker-data:/app/data nginx
```

## 开发工作流

### 1. 开发环境容器化

```yaml
# docker-compose.dev.yml
version: "3.8"
services:
  app:
    build: .
    ports:
      - "3000:3000"
    volumes:
      - .:/app
      - /app/node_modules
    environment:
      - NODE_ENV=development
      - CHOKIDAR_USEPOLLING=true

  db:
    image: postgres:13
    environment:
      POSTGRES_DB: devdb
      POSTGRES_USER: devuser
      POSTGRES_PASSWORD: devpass
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

### 2. 生产环境部署

```yaml
# docker-compose.prod.yml
version: "3.8"
services:
  app:
    image: myapp:latest
    ports:
      - "80:3000"
    environment:
      - NODE_ENV=production
    restart: unless-stopped
```

### 3. CI/CD 集成

```bash
# GitHub Actions示例
name: Build and Push Docker Image
on:
  push:
    branches: [ main ]
jobs:
  docker:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v2
    - name: Build Docker image
      run: docker build -t myapp:${{ github.sha }} .
    - name: Push to registry
      run: |
        echo ${{ secrets.DOCKER_PASSWORD }} | docker login -u ${{ secrets.DOCKER_USERNAME }} --password-stdin
        docker push myapp:${{ github.sha }}
```

---
