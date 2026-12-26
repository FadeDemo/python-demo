---
aliases:
  - "Jupyter"
  - "IPython"
  - "%matplotlib widget"
  - "ipympl"
  - "NumPy.ipynb"
用途: 速查
cssclasses:
  - python-guide
---

# 最后一行没写 print，谁把数组显示出来的？

[[表格分析与建模|← 表格分析与建模]]　/　[[绘制散点与预测线|把同一组数据画成点和线 →]]

## 在三个单元里各跑一次

打开项目根目录的 `NumPy.ipynb`，先确认内核可以导入 NumPy。也可以另开一个临时 Notebook，依次运行这三个单元。

```python
import numpy as np

arr = np.arange(5)
arr
```

默认 IPython 内核会展示末尾表达式的值，例如 `array([0, 1, 2, 3, 4])`。末行也可以是 `arr.shape` 或一次运算，并不限于变量名。

```python
doubled = arr * 2
```

普通赋值没有要展示的表达式结果。下面显式打印第一项，再让内核展示最后的数组。

```python
print(doubled[0])
doubled
```

脚本文件直接运行没有相同的自动展示。想看脚本执行后的变量，可以用[[类、实例与绑定方法#在仓库里观察绑定|交互模式]]。
Notebook 会保留之前单元的变量和设置，重启内核后按依赖顺序重跑能发现隐藏依赖。
原 Notebook 的保存示例会写文件，想只查结果可以改做[[数组保存与载入|内存实验]]。

## 图片需要缩放和拖动

`%matplotlib widget` 是 IPython 的魔法命令，需要支持小部件的前端和当前内核中的 `ipympl`。
在绘图前单独运行它，再执行[[绘制散点与预测线]]。若只看静态图，可以使用普通内联后端。这个命令不要直接放进普通 `.py` 文件。

当前仓库声明了 `ipykernel`，没有直接声明 Matplotlib 或 `ipympl`。如果后端不可用，先核对内核解释器和依赖，见[[排查模块导入错误]]。

[Jupyter Notebook](https://jupyter-notebook.readthedocs.io/en/stable/notebook.html)
· [IPython 交互设置](https://ipython.readthedocs.io/en/stable/api/generated/IPython.core.interactiveshell.html#IPython.core.interactiveshell.InteractiveShell.run_ast_nodes)
· [ipympl](https://matplotlib.org/ipympl/)
