---
aliases:
  - KeyError 多了一层引号
  - KeyError 单引号
  - "str(KeyError)"
  - "KeyError.args"
  - 字典缺键
用途: 排错
cssclasses:
  - python-guide
---

# 为什么 JSON 的 detail 里多了一对单引号？

[[错误与异常处理|← 错误与异常处理]]　/　[[异常对象与异常参数|查看异常保存的参数 →]]

## 复现接口返回的两种结果

```pycon
>>> import json
>>> message = "未找到编号为 cache.md 的文档"
>>> e = KeyError(message)
>>> print(json.dumps({"detail": str(e)}, ensure_ascii=False))
{"detail": "'未找到编号为 cache.md 的文档'"}
>>> print(json.dumps({"detail": e.args[0]}, ensure_ascii=False))
{"detail": "未找到编号为 cache.md 的文档"}
```

两次输出中，最外面的双引号都用来标记 JSON 字符串。第一行里紧挨着双引号的两个单引号，已经是 `detail` 的内容了。

这里明确知道代码用 `raise KeyError(message)` 抛出了一段准备展示给用户的文字。
因此可以把 `detail=str(e)` 改成 `detail=e.args[0]`，直接取回原文。
如果异常来自字典查找，第一项的含义就不同了。

## 从字典里取不到文档时

```pycon
>>> documents = {}
>>> try:
...     documents["cache.md"]
... except KeyError as e:
...     print(e.args[0])
...     print(f"未找到编号为 {e.args[0]} 的文档")
...
cache.md
未找到编号为 cache.md 的文档
```

这里的第一项只有键名 `cache.md`。如果接口要返回完整提示，就用键名组织一句话。
键允许缺失时，也可以先看[[键存在性判断#缺键时要不要写回|用 get 取默认值是否更合适]]。

## 引号在哪一步出现

```pycon
>>> e = KeyError("cache.md")
>>> print(e.args[0])
cache.md
>>> print(str(e))
'cache.md'
>>> print(repr(e))
KeyError('cache.md')
>>> str(e) == repr(e.args[0])
True
>>> print(str(ValueError("cache.md")))
cache.md
```

在 CPython 3.13.9 中，`KeyError` 恰好有一个参数时，`str(e)` 会取这个参数的
[[str 与 repr 的区别#为什么直接输入 repr 又多了一层引号|repr 表示]]。还没调用 `json.dumps`，引号就出现了。
直接取原值还能保留原文里的引号和换行，省去了从显示文本里猜测哪些字符要删的步骤。

## 为什么要这样显示键

```pycon
>>> print(KeyError("123"))
'123'
>>> print(KeyError(123))
123
>>> print(KeyError(""))
''
```

前两个结果能区分字符串键和整数键。最后一行也让人看得出，缺失的键是空字符串。
如果传了零个或多个参数，`KeyError` 采用基类的格式。换成其他异常时，先确认[[异常对象与异常参数#第一项也可能是错误编号|第一项具体存了什么]]。

[Python 3.13 的 KeyError](https://docs.python.org/zh-cn/3.13/library/exceptions.html#KeyError)
· [CPython 3.13.9 的 KeyError_str 实现](https://github.com/python/cpython/blob/v3.13.9/Objects/exceptions.c#L2437-L2452)
