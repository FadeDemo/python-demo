---
aliases:
  - pip
  - 使用pip管理包
  - pip install
用途: 包管理
cssclasses:
  - python-guide
---

# 用 pip 管理 Python 包

## 包会装到哪里

**`python -m pip`** 用当前解释器[[启动解释器#运行模块用 -m|运行 pip 模块]]。
默认从 PyPI 查找包，安装位置取决于所用的 Python 环境。

## 安装与指定版本

先[[激活虚拟环境#确认正在运行的解释器|确认解释器]]，再安装。原笔记以 `novas` 为例，首次安装时不指定版本，pip 会选择符合条件的版本。

```bash
python -m pip install novas
```

要固定包版本，在包名后加 `==` 和版本号。如果版本要求已经满足，再次执行同一命令时，pip 通常会保留现有安装。

> [!example]- 原笔记里的版本变化
> `python -m pip install requests==2.6.0` 安装了 2.6.0。
> `python -m pip install --upgrade requests` 卸载了 2.6.0，装上了当时的 2.7.0。
> 这两个历史版本只用来说明命令效果。

## 临时换源

`-i` 是 `--index-url` 的简写，用来指定本次安装使用的包索引。下面显式指定 PyPI，换源时把 URL 替换为目标镜像的索引地址。

```bash
python -m pip install -i https://pypi.org/simple requests
```

^pip-index

## 升级与卸载

`-U` 和 `--upgrade` 等价。升级已安装的包时，pip 会选择符合当前版本约束的最新可用版本。

```bash
python -m pip install -U requests
```

^pip-upgrade

`uninstall` 后可跟一个或多个包名。从练习环境中卸载两个包的示例为

```bash
python -m pip uninstall novas requests
```

## 查看已安装的包

```bash
python -m pip show requests
python -m pip list
```

^pip-show

`show` 查单个包。看 `Version` 确认版本，看 `Location` 确认安装位置，看 `Requires` 了解它依赖哪些包。
`list` 列出环境中已安装的包及其版本。

要把列表交给另一个环境安装，见[[依赖快照与项目声明#导出与还原|pip freeze 与 install -r]]。
如果能查到包，运行时却提示找不到模块，见[[排查模块导入错误]]。

## 参考

- [在 PyPI 查找包](https://pypi.org/)
- [安装 Python 模块](https://docs.python.org/zh-cn/3.13/installing/index.html)
- [pip install 参数](https://pip.pypa.io/en/stable/cli/pip_install/)
- [Python 打包指南](https://packaging.python.org/zh-cn/latest/)

[[开发环境|返回主题]]
