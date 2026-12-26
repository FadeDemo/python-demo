---
aliases:
  - NumPy 找不到模块
  - numpy_matrix_multiply_example.py
用途: 实验
cssclasses:
  - python-guide
---

# 同一个 Python，为什么一次失败、一次成功？

[[开发环境|← 开发环境]]　/　[[排查模块导入错误|我的报错和示例不一样 →]]

## 实验条件

用项目现有的 `numpy_matrix_multiply_example.py` 做对照。两次运行只差一个大写的 `-S`。
在 `python-demo` 根目录打开终端，依次执行。不需要安装包，也不用切换当前环境。

[[NumPy 导入实验#先复现报错|开始实验 →]]　·　[查看 GitHub 源码 ↗](https://github.com/FadeDemo/python-demo/blob/bb697037afbd7943b645392aa3ed059d5fd9eb48/numpy_matrix_multiply_example.py)

## 先复现报错

```bash
.venv/bin/python -B -I -S numpy_matrix_multiply_example.py
```

预计最后一行是 `ModuleNotFoundError: No module named 'numpy'`。
先别安装任何东西。试着猜一下，去掉 `-S` 会发生什么？

## 正常启动

```bash
.venv/bin/python -B -I numpy_matrix_multiply_example.py
```

> [!success]- 展开对照本仓库的实际输出
>
> ```text
> (3, 2)
> (2,)
> [ 50 110 170]
> [[ 50]
>  [110]
>  [170]]
> ```
>
> NumPy 已经可以导入。前两行是矩阵和向量的形状，后面分别是一维向量和列向量的运算结果。

想直接检查这两个向量的形状，可以[[启动解释器#跑完脚本用 -i 看变量|让脚本跑完后停在交互窗口]]。

## 验证模块搜索路径

```bash
.venv/bin/python -B -I -S -c 'import sys; print(*sys.path, sep="\n")'
.venv/bin/python -B -I -c 'import sys; print(*sys.path, sep="\n")'
```

第二次输出多了项目环境的 `site-packages` 路径。大写 `-S` 会跳过启动时的 `site` 初始化，
第一次运行因此没有把这个目录加进 `sys.path`。NumPy 一直装在原处。

两次都使用 `-B` 避免写字节码，使用 `-I` 隔离当前目录、用户级包和 `PYTHON*` 环境变量的影响。

- [ ] #待实践 运行两次矩阵示例，指出哪条搜索路径决定了这次导入的结果。

> [!tip]- 想看示例源码？
> 在仓库根目录执行 `cat numpy_matrix_multiply_example.py`。
> 在 VS Code 中按 `⌘ P` 输入同一文件名，也能跳到示例。

[[激活虚拟环境#确认正在运行的解释器|回顾解释器与搜索路径]]　·　[[点积与矩阵乘法#右侧向量有几条轴|解释输出的括号层数]]

[Python 文档 · 启动参数](https://docs.python.org/3.13/using/cmdline.html#cmdoption-S)
