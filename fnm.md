## 常用指令

### 版本管理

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

### 项目管理

```powershell
# 为当前目录设置Node.js版本
fnm use 18.17.0

# 自动使用项目.nvmrc文件中指定的版本
fnm use                 # 自动读取.nvmrc文件

# 创建.nvmrc文件
echo "18.17.0" > .nvmrc
```

### 别名管理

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

### 环境配置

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
