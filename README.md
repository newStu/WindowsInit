# Windows 开发环境工具安装与使用指南


## Scoop - Windows 包管理器

### 安装(使用 PowerShell)

#### 1. 修改 Scoop 本身的安装路径

```powershell
# 设置自定义安装路径（示例）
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


## git 安装
```powershell
scoop install git
```


## fnm - Node.js 版本管理器

### 安装

```powershell
# 安装 fnm
scoop install fnm

# 设置 FNM 目录（示例）
$env:FNM_DIR="D:\fnm"
[Environment]::SetEnvironmentVariable('FNM_DIR', "D:\fnm", 'User')

# 安全地把 fnm 可执行目录加入用户 PATH（避免覆盖并防止重复添加）
$fnmBin = "D:\fnm\bin"
$old = [Environment]::GetEnvironmentVariable('Path','User')
if ($old -notlike "*$fnmBin*") { [Environment]::SetEnvironmentVariable('Path', "$fnmBin;$old", 'User') }

# 立即在当前会话生效（可选）
$env:Path = [Environment]::GetEnvironmentVariable('Path','User')
```

#### 2. 配置 Node.js 安装路径

##### 在 PowerShell 配置文件中设置[只针对PowerShell生效]

```powershell
# 编辑PowerShell配置文件
notepad $PROFILE
```

> 如果`notepad $PROFILE`显示没有找到文件，则需要手动创建一个文件。
>
> + 运行`$PROFILE`查看配置文件路径。
> + 在指定路径中创建一个文件
> + 将以下配置内容复制到文件中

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
| FNM_NODE_DIST_MIRROR | https://npmmirror.com/mirrors/node/ |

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

---

## Anaconda - Python 数据科学平台

### 安装

通过 Scoop 安装

如果你已使用 Scoop 管理工具，Miniconda / Miniforge / Mambaforge 在常见的 `extras` 仓库中通常可用：

```powershell
# 添加extras仓库（如果还没有）
scoop bucket add extras

# 安装推荐版本
scoop install miniconda3
# 或者
scoop install mambaforge  # 更快的包管理器

# 安装特定Python版本
scoop install miniconda3-py311
```

说明：Scoop 安装会把程序放在 `~\scoop\apps` 目录，并通过 shim 管理可执行文件，安装后使用 `conda --version` / `conda info` 验证即可。如果在 Scoop 中没有找到想要的变体，建议直接使用官方安装程序。

#### 2. 配置 Conda 环境路径

编辑 `.condarc` 文件：

```yaml
# 创建配置文件
conda config --show-sources

# 编辑配置，添加自定义路径
envs_dirs:
  - D:\Anaconda3\envs
  - D:\CondaEnvs

pkgs_dirs:
  - D:\Anaconda3\pkgs
  - D:\CondaPackages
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

## Docker - 容器化平台

### 安装

#### 方法一：Docker Desktop for Windows（推荐）

1. 访问 [Docker 官网](https://www.docker.com/products/docker-desktop)
2. 下载 Docker Desktop Installer.exe
3. 运行安装程序并按提示操作

### 系统要求

+ Windows 10 64 位：Pro、Enterprise 或 Education（Build 19044 或更高版本）
+ Windows 11 64 位：Home、Pro、Enterprise 或 Education
+ 启用 Hyper-V 和容器功能
+ 至少 4GB 内存
+ BIOS 启用虚拟化

### 安装后配置

运行 Docker Desktop 后的配置：

1. **WSL 2 后端**（推荐）
2. **资源限制设置**：内存、CPU、磁盘空间
3. **文件共享配置**
4. **网络设置**
5. **Docker Hub 登录**

#### 2. 配置 Docker 数据存储路径

通过 Docker Desktop GUI：

1. 打开 Docker Desktop
2. 进入 Settings → Resources → Advanced
3. 修改"Disk image location"到自定义路径

#### 3. 配置镜像存储路径

编辑 `%APPDATA%\Docker\settings.json`（注意：Desktop 首选通过 GUI 修改；手动修改可能被覆盖）：

```json
{
  "diskLocation": "D:\\DockerData",
  "dataRoot": "D:\\DockerData\\data",
  "linuxEngine": {
    "dataRoot": "D:\\DockerData\\wsl"
  }
}
```

注意：使用 Docker Desktop 时优先通过 GUI（Settings → Resources → Advanced）修改“Disk image location”，修改后需要重启 Docker Desktop 生效。若使用的是非-Desktop 的 Docker Engine，系统级 `daemon.json` 通常位于 `C:\\ProgramData\\Docker\\config\\daemon.json`。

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



# 总体对比

Scoop 安装： 用户级、无管理员权限、便捷更新/卸载、把程序放在 ~\scoop\apps 并通过 shim 管理 PATH，适合命令行工具与轻量安装。
直接官方安装： 完整的系统集成（服务、注册表、GUI 配置等）、官方支持与文档，适合需要系统级配置或企业部署。
Conda（Miniconda/Mambaforge）

Scoop 优点： scoop install miniconda3 快速、可自动更新、易卸载、不需要 admin。
Scoop 缺点： 包可能滞后或不含某些变体，安装选项（如注册系统 Python、.condarc 初始配置）较少。
官方安装优点： 完整安装向导，能选择是否加入 PATH、注册默认 Python 等，企业/定制场景更可靠。
建议： 个人/轻量使用可用 Scoop；需要精细控制或企业部署优先用官方安装（或官方 Mambaforge）。
Docker（Docker Desktop）

Scoop 优点： 可以用 scoop install docker-desktop 帮你下载/安装，便于脚本化。
Scoop 缺点： Docker Desktop 需要启用 Hyper‑V/WSL2、注册服务、设置 WSL 集成等，Scoop 可能无法完成全部系统级集成或配置步骤。
官方安装优点： 官方安装器会正确配置 Windows 功能、服务与 WSL 集成，体验更顺畅。
建议： 对于 Docker Desktop 强烈建议使用官方安装程序；如果只需要 CLI（docker CLI）且不需要 Desktop GUI，可考虑 Scoop 安装 CLI 包。