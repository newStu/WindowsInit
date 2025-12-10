# Windows 开发环境工具安装与使用指南

## 前置知识点

### 环境变量配置
```powershell
# 1. 先设置当前会话的变量
$env:SCOOP_GLOBAL='D:\Scoop\Global'
# 2. 永久保存到系统环境变量
[Environment]::SetEnvironmentVariable('SCOOP_GLOBAL', $env:SCOOP_GLOBAL, 'Machine')
```
> 参数说明
>
> 'SCOOP_GLOBAL': 环境变量的名称
>
> $env:SCOOP_GLOBAL: 环境变量的值（从已设置的变量中获取）
>
> 'Machine': 环境变量的作用域
>  + 'User' - 仅当前用户
>  + 'Machine' - 所有用户（系统级，需要管理员权限）




## 目录

- [Scoop - Windows 包管理器](#scoop---windows包管理器)
- [fnm - Node.js 版本管理器](#fnm---nodejs版本管理器)
- [Anaconda - Python 数据科学平台](#anaconda---python数据科学平台)
- [Docker - 容器化平台](#docker---容器化平台)

---

## Scoop - Windows 包管理器

### 安装(使用 PowerShell)

#### 1. 修改 Scoop 本身的安装路径

```powershell
# 设置自定义安装路径
$env:SCOOP='D:\Scoop'
[Environment]::SetEnvironmentVariable('SCOOP', $env:SCOOP, 'User')

# 安装到新路径
irm get.scoop.sh | iex
```

#### 2. 修改软件安装路径

```powershell
# 设置全局软件安装路径
$env:SCOOP_GLOBAL='D:\Scoop\Global'
[Environment]::SetEnvironmentVariable('SCOOP_GLOBAL', $env:SCOOP_GLOBAL, 'Machine')
```

#### 3. 在配置文件中设置路径

编辑 `~\.scoop\config.json`：

```json
{
  "last_update": "2024-01-01T00:00:00.0000000+08:00",
  "root_path": "D:\\Scoop",
  "global_path": "D:\\Scoop\\Global"
}
```

### 常用指令

#### 基础操作

```powershell
# 搜索软件
scoop search <软件名>

# 安装软件
scoop install <软件名>
scoop install git       # 示例：安装Git

# 卸载软件
scoop uninstall <软件名>

# 更新软件
scoop update <软件名>    # 更新单个软件
scoop update *          # 更新所有软件
scoop update            # 更新Scoop和所有软件

# 列出已安装软件
scoop list
```

#### 高级操作

```powershell
# 查看软件信息
scoop info <软件名>

# 清理旧版本
scoop cleanup <软件名>
scoop cleanup *         # 清理所有软件的旧版本

# 查看哪些软件需要更新
scoop status

# 缓存管理
scoop cache show        # 显示缓存
scoop cache rm <软件名>  # 删除特定软件缓存
scoop cache rm *        # 清空所有缓存

# 创建软件快捷方式
scoop shim <软件名>
```

#### Bucket（软件仓库）管理

```powershell
# 查看已添加的仓库
scoop bucket known

# 添加软件仓库
scoop bucket add extras     # 额外软件仓库
scoop bucket add versions   # 多版本软件仓库
scoop bucket add java       # Java相关软件

# 从特定仓库安装软件
scoop install <仓库名>/<软件名>
```

---

## fnm - Node.js 版本管理器

### 安装

```powershell  
# 设置环境变量
$env:FNM_DIR="D:\fnm"
[Environment]::SetEnvironmentVariable('FNM_DIR', "D:\fnm", 'User')
$env:PATH="$env:FNM_DIR;$env:PATH"
[Environment]::SetEnvironmentVariable('PATH', $env:PATH, 'User')
```

#### 2. 配置 Node.js 安装路径

##### 在 PowerShell 配置文件中设置[只针对PowerShell生效]：

```powershell
# 编辑PowerShell配置文件
notepad $PROFILE
```

> 如果`notepad $PROFILE`显示没有找到文件，则需要手动创建一个文件。
>
> - 运行`$PROFILE`查看配置文件路径。
> - 在指定路径中创建一个文件
> - 将以下配置内容复制到文件中

配置内容:

```powershell
$env:FNM_DIR="D:\fnm"
$env:FNM_NODE_DIST_MIRROR="https://npmmirror.com/mirrors/node/" # 设置国内镜像源
$env:FNM_ARCH="x64"  # 或 x86, arm64
```

##### 直接添加环境变量 [全局生效]

| key                  | value                                 |
| -------------------- | ------------------------------------- |
| FNM_DIR              | D:\fnm                                |
| FNM_NODE_DIST_MIRROR | "https://npmmirror.com/mirrors/node/" |

##### 初始化 fnm

```powershell
fnm env --use-on-cd | Out-String | Invoke-Expression
```

##### 确认配置信息

```powershell
fnm env

# 输出
$env:FNM_MULTISHELL_PATH = "C:\Users\gientech\AppData\Local\fnm_multishells\5380_1765338379211"
$env:FNM_VERSION_FILE_STRATEGY = "local"
$env:FNM_DIR = "D:\fnm"
$env:FNM_LOGLEVEL = "info"
$env:FNM_NODE_DIST_MIRROR = "https://npmmirror.com/mirrors/node/"
$env:FNM_COREPACK_ENABLED = "false"
$env:FNM_RESOLVE_ENGINES = "true"
$env:FNM_ARCH = "x64"
```

### 常用指令

#### 版本管理

```powershell
# 列出所有可用的Node.js版本
fnm list-remote
fnm ls-remote          # 简写

# 列出已安装的版本
fnm list
fnm ls                 # 简写

# 安装特定版本
fnm install 18.17.0
fnm install 20.10.0
fnm install latest     # 安装最新版
fnm install lts        # 安装LTS版本

# 切换版本
fnm use 18.17.0        # 当前会话切换
fnm default 18.17.0    # 设置默认版本

# 卸载版本
fnm uninstall 18.17.0
```

#### 项目管理

```powershell
# 为当前目录设置Node.js版本
fnm use 18.17.0

# 自动使用项目.nvmrc文件中指定的版本
fnm use                 # 自动读取.nvmrc文件

# 创建.nvmrc文件
echo "18.17.0" > .nvmrc
```

#### 别名管理

```powershell
# 创建别名
fnm alias my-default 18.17.0

# 列出别名
fnm aliases

# 使用别名
fnm use my-default

# 删除别名
fnm unalias my-default
```

#### 环境配置

```powershell
# 查看当前环境信息
fnm current

# 查看fnm配置
fnm env

# 生成Shell集成代码
fnm env --use-on-cd     # 进入目录自动切换版本
fnm env                 # 基础环境配置

# 更新fnm
fnm install --latest
```

---

## Anaconda - Python 数据科学平台

### 安装

#### 方法一：官网下载安装

1. 访问 [Anaconda 官网](https://www.anaconda.com/download)
2. 选择 Windows 版本下载
3. 运行安装程序

#### 方法二：使用 Scoop 安装

```powershell
# 添加anaconda仓库
scoop bucket add anaconda https://github.com/ScoopInstaller/Versions

# 安装Anaconda
scoop install anaconda3
```

### 安装过程配置

运行安装程序时的关键选项：

- **Install for**: 选择"All Users"（系统级）或"Just Me"（用户级）
- **Destination Folder**: 自定义安装路径
- **Add Anaconda to PATH**: 建议勾选
- **Register Anaconda as default Python**: 可选

### 修改安装路径

#### 1. 修改现有 Anaconda 路径

```powershell
# 1. 卸载当前Anaconda
# 使用控制面板的"程序和功能"卸载

# 2. 重新安装到新路径
# 运行安装程序时指定新路径，如：D:\Anaconda3

# 3. 更新环境变量
# 系统环境变量PATH中更新为：D:\Anaconda3;D:\Anaconda3\Scripts;D:\Anaconda3\Library\bin
```

#### 2. 配置 Conda 环境路径

编辑 `.condarc` 文件：

```yaml
# 创建配置文件
conda config --show-sources

# 编辑配置，添加自定义路径
envs_dirs:
  - D:\Anaconda3\envs
  - E:\CondaEnvs

pkgs_dirs:
  - D:\Anaconda3\pkgs
  - E:\CondaPackages
```

#### 3. 设置包缓存路径

```bash
# 查看当前配置
conda config --show

# 设置包缓存目录
conda config --add pkgs_dirs E:\CondaCache

# 设置环境创建目录
conda config --add envs_dirs E:\CondaEnvs
```

### 常用指令

#### 环境管理

```bash
# 创建新环境
conda create --name myenv python=3.9
conda create -n myenv python=3.9 numpy pandas matplotlib  # 创建时安装包

# 激活环境
conda activate myenv
conda deactivate  # 退出环境

# 列出所有环境
conda env list
conda info --envs

# 删除环境
conda env remove --name myenv
conda remove --name myenv --all  # 完整删除

# 克隆环境
conda create --name newenv --clone oldenv

# 导出环境配置
conda env export > environment.yml

# 从文件创建环境
conda env create -f environment.yml
```

#### 包管理

```bash
# 安装包
conda install numpy
conda install numpy=1.21.0  # 指定版本
conda install -c conda-forge numpy  # 从特定通道安装

# 更新包
conda update numpy
conda update --all  # 更新所有包

# 卸载包
conda remove numpy

# 搜索包
conda search numpy
conda search --channel conda-forge numpy

# 列出已安装包
conda list
conda list numpy  # 查看特定包信息
```

#### 通道管理

```bash
# 查看配置的通道
conda config --show channels

# 添加通道
conda config --add channels conda-forge
conda config --add channels bioconda

# 设置通道优先级
conda config --set channel_priority strict

# 恢复默认通道
conda config --remove-key channels
```

#### 系统管理

```bash
# 清理缓存
conda clean --all  # 清理所有缓存
conda clean --packages  # 清理包缓存
conda clean --tarballs  # 清理压缩包

# 更新conda
conda update conda
conda update anaconda

# 查看conda信息
conda info
conda --version

# 检查环境
conda verify
```

#### Jupyter Notebook 相关

```bash
# 启动Jupyter Notebook
jupyter notebook
jupyter lab  # 启动Jupyter Lab

# 为特定环境安装Jupyter
conda install -n myenv jupyter

# 注册内核到Jupyter
conda install nb_conda_kernels  # 自动识别所有conda环境
```

---

## Docker - 容器化平台

### 安装

#### 方法一：Docker Desktop for Windows（推荐）

1. 访问 [Docker 官网](https://www.docker.com/products/docker-desktop)
2. 下载 Docker Desktop Installer.exe
3. 运行安装程序并按提示操作

#### 方法二：使用 Scoop 安装

```powershell
# 添加extras仓库（通常已默认包含）
scoop bucket add extras

# 安装Docker Desktop
scoop install docker-desktop
```

#### 方法三：使用 winget 安装

```powershell
# 使用winget安装
winget install Docker.DockerDesktop
```

### 系统要求

- Windows 10 64 位：Pro、Enterprise 或 Education（Build 19044 或更高版本）
- Windows 11 64 位：Home、Pro、Enterprise 或 Education
- 启用 Hyper-V 和容器功能
- 至少 4GB 内存
- BIOS 启用虚拟化

### 安装后配置

运行 Docker Desktop 后的配置：

1. **WSL 2 后端**（推荐）
2. **资源限制设置**：内存、CPU、磁盘空间
3. **文件共享配置**
4. **网络设置**
5. **Docker Hub 登录**

### 修改安装路径

#### 1. 修改 Docker Desktop 安装路径

```powershell
# 卸载当前Docker Desktop
# 使用控制面板或运行以下命令
& "C:\Program Files\Docker\Docker\Docker Desktop.exe" --uninstall

# 手动下载安装包并指定安装路径
# 或者使用符号链接
# 1. 安装到默认位置
# 2. 创建目录到自定义位置
# 3. 移动文件并创建符号链接
```

#### 2. 配置 Docker 数据存储路径

通过 Docker Desktop GUI：

1. 打开 Docker Desktop
2. 进入 Settings → Resources → Advanced
3. 修改"Disk image location"到自定义路径

#### 3. 配置镜像存储路径

编辑 `%APPDATA%\Docker\settings.json`：

```json
{
  "diskLocation": "D:\\DockerData",
  "dataRoot": "D:\\DockerData\\data",
  "linuxEngine": {
    "dataRoot": "D:\\DockerData\\wsl"
  }
}
```

#### 4. 配置 WSL 2 发行版路径

```powershell
# 查看当前WSL发行版
wsl -l -v

# 导出现有发行版
wsl --export docker-desktop "D:\WSLBackup\docker-desktop.tar"
wsl --export docker-desktop-data "D:\WSLBackup\docker-desktop-data.tar"

# 注销原有发行版
wsl --unregister docker-desktop
wsl --unregister docker-desktop-data

# 导入到新位置
wsl --import docker-desktop "D:\DockerWSL\docker-desktop" "D:\WSLBackup\docker-desktop.tar"
wsl --import docker-desktop-data "D:\DockerWSL\docker-desktop-data" "D:\WSLBackup\docker-desktop-data.tar"
```

### 常用指令

#### 容器管理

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

#### 镜像管理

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

#### 数据卷管理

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

#### 网络管理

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

#### 系统信息和管理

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

#### Docker Compose 相关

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

### 镜像加速配置

#### 1. Docker Desktop GUI 配置

1. 打开 Docker Desktop
2. Settings → Docker Engine
3. 添加镜像配置：

```json
{
  "registry-mirrors": [
    "https://docker.mirrors.ustc.edu.cn",
    "https://hub-mirror.c.163.com",
    "https://mirror.baidubce.com"
  ]
}
```

#### 2. 配置文件配置

编辑 `%APPDATA%\Docker\daemon.json`：

```json
{
  "registry-mirrors": [
    "https://docker.mirrors.ustc.edu.cn",
    "https://hub-mirror.c.163.com",
    "https://mirror.baidubce.com"
  ],
  "insecure-registries": [],
  "debug": false,
  "experimental": false
}
```

### 最佳实践

#### 1. 镜像优化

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

#### 2. 资源限制

```bash
# 限制容器资源使用
docker run -d \
  --memory="256m" \
  --cpus="0.5" \
  nginx

# 在Docker Desktop中设置全局资源限制
Settings → Resources → Advanced
```

#### 3. 安全配置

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

### 开发工作流

#### 1. 开发环境容器化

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

#### 2. 生产环境部署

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

#### 3. CI/CD 集成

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

## 环境变量配置（Windows 通用）

### 通过 PowerShell 设置

```powershell
# 临时设置（当前会话）
$env:VARIABLE_NAME="value"

# 永久设置（用户级别）
[Environment]::SetEnvironmentVariable('VARIABLE_NAME', 'value', 'User')

# 永久设置（系统级别，需要管理员权限）
[Environment]::SetEnvironmentVariable('VARIABLE_NAME', 'value', 'Machine')
```

### 通过 GUI 设置

1. 右键"此电脑" → "属性"
2. "高级系统设置" → "环境变量"
3. 在用户变量或系统变量中添加/修改

### 常用环境变量

```powershell
# Scoop相关
SCOOP="D:\Scoop"
SCOOP_GLOBAL="D:\Scoop\Global"

# fnm相关
FNM_DIR="D:\fnm"
FNM_NODE_DIST_MIRROR="https://npmmirror.com/mirrors/node/"

# Anaconda相关（通常会自动添加）
ANACONDA3="D:\Anaconda3"

# Docker相关
DOCKER_DATA="D:\DockerData"
DOCKER_WSL="D:\DockerWSL"
```

---

## 最佳实践建议

### 1. 路径规划

- 将工具安装在非系统盘（如 D 盘）
- 为不同类型的工具创建专门的目录结构
- 避免使用包含空格或中文的路径

### 2. 权限管理

- 开发工具建议安装在用户级别
- 需要系统级服务的工具可以选择系统级别安装
- 定期检查和更新工具

### 3. 备份策略

- 定期备份 conda 环境配置文件
- 保存重要的 Scoop bucket 配置
- 记录自定义的环境变量设置

### 4. 网络优化

- 配置国内镜像源提高下载速度
- 使用代理解决网络访问问题
- 合理设置缓存避免重复下载

---

## 故障排除

### 常见问题解决

#### Scoop 无法使用

```powershell
# 重置执行策略
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser

# 重新加载配置
. "$env:USERPROFILE\.scoop\apps\scoop\current\bin\scoop.ps1"
```

#### fnm 切换版本失败

```powershell
# 检查环境变量
echo $env:FNM_DIR
echo $env:PATH

# 重新初始化
fnm env --use-on-cd | Out-String | Invoke-Expression
```

#### Conda 环境无法激活

```bash
# 初始化conda
conda init powershell
conda init cmd

# 重新启动终端
```

#### Docker 启动失败

```powershell
# 检查WSL 2状态
wsl --status

# 启用Windows功能
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All
Enable-WindowsOptionalFeature -Online -FeatureName Containers -All
Enable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform -All

# 重启Docker Desktop
Get-Process "Docker Desktop" | Stop-Process -Force
Start-Process "C:\Program Files\Docker\Docker\Docker Desktop.exe"
```

#### Docker 镜像下载慢

```powershell
# 配置镜像加速器
# 编辑 %APPDATA%\Docker\daemon.json
# 或通过Docker Desktop GUI配置
```

---

_最后更新：2024 年 12 月_
