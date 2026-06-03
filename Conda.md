# Conda

```
# 下载
https://mirrors.tuna.tsinghua.edu.cn/anaconda/miniconda/

# 安装
conda init
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser -Force

# 指定源
conda config --remove-key channels
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/r/
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/main/
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/msys2/
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud/conda-forge/
conda config --set show_channel_urls yes
conda config --show channels

# 配置环境
conda env list
conda create -n 环境名 python=3.12
conda activate 环境名
conda deactivate
conda remove -n 环境名 --all
conda clean -a = conda clean -i -p -t
```
