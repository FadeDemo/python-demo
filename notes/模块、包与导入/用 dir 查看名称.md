---
aliases:
  - dir函数
  - dir()
  - 标准模块
  - builtins
用途: 速查
cssclasses:
  - python-guide
---

# 明明能用 len，为什么在 dir() 里找不到它？

[[模块、包与导入|← 模块、包与导入]]　/　[[模块与命名空间|名字存放在哪里 →]]

## 看当前作用域还是看模块

`dir()` 列出当前局部作用域的名字，`dir(fibo)` 列出模块可见的属性名。
两者都返回排序后的字符串列表。`len` 来自内置命名空间，在新会话里可以直接用，也可以到 `builtins` 里查。

## 把三份列表放在一起

在[[命令行参数与脚本入口#准备 fibo.py|存放 fibo.py 的目录]]进入新的交互窗口。为方便比较，下面只显示原例中关心的名字。

```pycon
>>> import builtins, fibo, sys
>>> a = [1, 2, 3, 4, 5]
>>> fib = fibo.fib
>>> names = dir()
>>> [n for n in names if n in {'a', 'fib', 'fibo', 'sys', 'len'}]
['a', 'fib', 'fibo', 'sys']
>>> [n for n in dir(fibo) if not n.startswith('_')]
['fib', 'fib2']
>>> 'len' in dir(builtins), len(a)
(True, 5)
>>> 'path' in dir(sys), 'FutureWarning' in dir(builtins)
(True, True)
```

`dir()` 把变量、函数、模块名都列在一起。要连同对象一起看，用 `vars(fibo)`。
对象可以自定义 `__dir__`，因此列表可能不完整。判断 `import *` 会带进哪些名字，要看[[星号导入与公开接口|公开名称的规则]]。

## 标准库和内置模块

Python 随附的标准库里，有些模块直接编进了解释器，有些来自文件。
`sys` 是内置模块，仍然要先 `import sys` 才能用这个名字。`winreg` 则只在 Windows 上提供。

```pycon
>>> 'sys' in sys.builtin_module_names
True
>>> hasattr(sys, 'ps1')
True
```

最后一行对应标准交互窗口。
改成 `python -c "import sys; print(hasattr(sys, 'ps1'))"`，通常会看到 `False`。
试着[[交互模式#换一个提示符|修改主提示符]]，或用[[模块搜索与缓存#第一次导入时去哪里找|sys.path 查看模块搜索路径]]。

[dir 的行为与限制](https://docs.python.org/3.13/builtins/functions.html#dir) · [标准模块](https://docs.python.org/3.13/tutorial/modules.html#standard-modules)
