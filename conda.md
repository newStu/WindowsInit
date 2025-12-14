## 常用指令

### 环境管理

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

### 包管理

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

### 通道管理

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

### 系统管理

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

### Jupyter Notebook 相关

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
