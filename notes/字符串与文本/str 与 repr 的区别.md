---
aliases:
  - repr与str的区别
  - str函数
  - repr函数
  - __repr__
  - __str__
  - sys.displayhook
用途: 原理
cssclasses:
  - python-guide
---

# 同一个字符串，为什么有时带引号，有时不带？

[[字符串与文本|← 字符串与文本]]　/　[[交互模式#为什么最后仍然是 18.0|交互窗口记住了什么 →]]

## 引号和反斜杠去哪了

```pycon
>>> s = '"Isn\'t," she said.'
>>> s
'"Isn\'t," she said.'
>>> print(s)
"Isn't," she said.
>>> print(repr(s))
'"Isn\'t," she said.'
```

## 交互窗口做了哪一步

原页的手写推测是先调用 `repr`，再调用 `print`，箭头旁还写了「大致等于」。
试过最后一行就知道，输出确实一样。

交互窗口怎样显示表达式的值，由
[sys.displayhook](https://docs.python.org/zh-cn/3.13/library/sys.html#sys.displayhook)
决定。默认情况下，遇到 `None` 就跳过，其他值则取 `repr` 表示并写到标准输出。

直接 `print(s)` 时，`print` 按 `str` 的方式转换参数。句子外面的单引号和用来转义的反斜杠都不属于内容，
句子里的双引号和 `Isn't` 里的撇号则会留下。

## 为什么直接输入 repr 又多了一层引号

```pycon
>>> x = "foo"
>>> str(x)
'foo'
>>> repr(x)
"'foo'"
>>> print(repr(x))
'foo'
>>> len(x), len(repr(x))
(3, 5)
```

`repr(x)` 返回一个五个字符的字符串，两端各有一个单引号。把这个结果交给交互窗口，它又显示了一次这个新字符串的表示。
最外层的双引号由这次显示加上。

如果 `print(str(e))` 仍然显示引号，可以检查异常类型。[[KeyError#引号在哪一步出现|单参数 KeyError 会对参数调用 repr]]。

原页还比较了 `eval("'foo'")` 和 `eval("foo")`。前者把内容读成字符串字面量，后者查找名为 `foo` 的变量，
没定义时会触发 `NameError`。`repr` 只在部分类型上能给出可还原的表达式。不要用 `eval` 处理来源不明的文本。

## 两种写法什么时候看起来一样

对象可以用 `__str__` 定义给人读的文本，用 `__repr__` 定义便于检查的表示。
只定义了 `__repr__` 时，默认的 `object.__str__` 会用它。整数、内置列表和字典常常看不出两种结果的差别。

```pycon
>>> str(5), repr(5)
('5', '5')
>>> print(["foo", "bar\n"])
['foo', 'bar\n']
>>> print("bar\n", end="")
bar
```

打印列表时，元素用各自的表示形式，换行符仍能看见。要在日志里找出行尾的空格或换行，可以直接用
[[f-string 详解#异常消息为什么少了异常类型|f-string 的感叹号转换]]。

[内置函数 repr](https://docs.python.org/zh-cn/3.13/library/functions.html#repr)
· [对象的字符串表示](https://docs.python.org/zh-cn/3.13/reference/datamodel.html#object.__str__)
· [print 的参数转换](https://docs.python.org/zh-cn/3.13/library/functions.html#print)
