---
aliases:
  - import语句
  - from import
  - 导入别名
  - 为啥from import导入多个名称时推荐加括号
  - importlib.import_module
用途: 速查
cssclasses:
  - python-guide
---

# 换一种 import 写法，下一行该用哪个名字？

[[模块、包与导入|← 模块、包与导入]]　/　[[用 dir 查看名称|检查当前有哪些名字 →]]

## 先加载，再绑定

Python 先找到模块，必要时执行它的初始化代码。随后，`import` 把名字绑定到当前作用域。
模块顶层的导入产生全局名字，函数里的导入通常产生局部名字。`import fibo, sys` 按顺序分别处理两个模块，写成两行更方便定位错误。

## 同一个函数的四种写法

每行都从新会话开始，使用[[命令行参数与脚本入口#准备 fibo.py|同一个 fibo.py]]。如果沿用上次的窗口，之前导入的名字还在，容易误判这一行做了什么。

| 语句 | 当前作用域新增 | 怎么调用 |
| --- | --- | --- |
| `import fibo` | 模块 `fibo` | `fibo.fib(500)` |
| `import fibo as fib` | 模块 `fib` | `fib.fib(500)` |
| `from fibo import fib, fib2` | 函数 `fib`、`fib2` | `fib(500)` |
| `from fibo import fib as fibonacci` | 函数 `fibonacci` | `fibonacci(500)` |

第二行中，`fib` 指向整个模块，写成 `fib(500)` 会报 `TypeError`。
第三行只绑定两个函数，直接写 `fibo.fib(500)` 会报 `NameError`。
这也能解释[[模块搜索与缓存#用数字 5 做一次对照|重载后为什么旧函数还在]]。

## 点号写到哪一级

以原来的 `foo.bar.baz` 为例，假设 `foo` 和 `foo.bar` 是包，`baz` 是子模块。

| 写法 | 当前作用域得到的对象 |
| --- | --- |
| `import foo` | `foo` 包 |
| `import foo.bar.baz` | `foo` 包，通过完整路径访问 `baz` |
| `import foo.bar.baz as fbb` | `fbb` 直接指向 `baz` 子模块 |
| `from foo.bar import baz` | `baz` 指向包上的同名属性，缺少时会尝试加载子模块 |
| `from foo import attr` | 若 `foo` 已定义 `attr`，直接取得该属性 |

`import` 后的点分路径只能指向模块或包。
要取里面的函数，见[[包与子模块#从包里取函数|同一个 echofilter 的三种调用]]。如果需要在运行时按字符串加载模块，
可以写 `echo = importlib.import_module("sound.effects.echo")`，先 `import importlib`。

> [!info]- 在导入记录里看到 import 事件
> Python 的导入审计事件可携带 `module`、
> `filename`、`sys.path`、`sys.meta_path` 和 `sys.path_hooks`。
> 这些字段描述查找过程。想知道当前作用域里多了哪个名字，直接看[[用 dir 查看名称|当前名字列表]]。

## 导入多个名字为什么推荐加括号

`from fibo import fib, fib2` 足够短，一行就能读完。原截图里 `typing` 后面跟着一长串名字，拆行后可以这样写。

```python
from typing import (
    Any,
    Callable,
    Coroutine,
    Dict,
    List,
    Optional,
    Tuple,
    TypeVar,
    Union,
)
```

括号内可以跨行、加注释，最后一项还能保留逗号。用行尾反斜杠 `\` 续行时，它必须紧挨换行符，后面多一个空格就可能触发 `SyntaxError`。

一行写一个名字，把 `component_d,` 加在 `component_c,` 之后，Git 通常只显示新增的一行。
截图提到的 isort 负责整理导入，Black 负责排版，换行效果还取决于项目配置。
写成 `import (foo, bar)` 则不符合语法，括号用在 `from … import (…)` 这一种形式上。

- [ ] #待理解 分别试 `import fibo as fib` 和 `from fibo import fib`。两次都能找到 `fib`，为什么只有后者能直接调用它？

[import 语句](https://docs.python.org/3.13/reference/simple_stmts.html#the-import-statement)
· [隐式续行](https://docs.python.org/3.13/reference/lexical_analysis.html#implicit-line-joining)
· [动态导入](https://docs.python.org/3.13/library/importlib.html#importlib.import_module)
