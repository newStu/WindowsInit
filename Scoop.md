## 常用指令

### 基础操作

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

### 高级操作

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

### Bucket（软件仓库）管理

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