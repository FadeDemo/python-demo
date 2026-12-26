---
aliases:
  - lambda表达式
  - 匿名函数
  - 与Java lambda的核心差异
  - lambda expression
用途: 原理
cssclasses:
  - python-guide
---

# 把 lambda 传给 sort，谁来调用它？

[[函数与参数|← 函数与参数]]　/　[[闭包|返回的函数怎样用到外层变量 →]]

## 按第二列排序

```pycon
>>> pairs = [(1, "one"), (2, "two"), (3, "three"), (4, "four")]
>>> pairs.sort(key=lambda pair: pair[1])
>>> [number for number, word in pairs]
[4, 1, 3, 2]
```

`sort` 依次把每个二元组交给 `key` 指定的函数。它返回第二列的单词。按字母顺序排，`"four"` 最靠前，和它配对的 4 也就排到了第一位。

## 换成 def 再看一次

```pycon
>>> def second(pair):
...     return pair[1]
...
>>> second((4, "four"))
'four'
>>> sorted([(1, "one"), (4, "four")], key=second)
[(4, 'four'), (1, 'one')]
```

`key=second` 把函数交给排序过程。写成 `key=second()` 会立刻调用它，这时还没有传入 `pair`。需要同时比较两个字段，可以让函数[[列表排序#把原来的排序键拆开看|返回一个二元组]]。

## 返回函数后，n 还在吗

原页在“嵌套函数”下面画了问号。`make_incrementor(42)` 的结果可以继续调用。

```pycon
>>> def make_incrementor(n):
...     return lambda x: x + n
...
>>> f = make_incrementor(42)
>>> f(0), f(1)
(42, 43)
```

第一次调用外层函数时就有了 `n`。之后调用 `f` 才传入 `x`。这里的内部函数引用了外层的 `n`，形成[[闭包]]。

- [ ] #待理解 把 `return lambda x: x + n` 改成内层的 `def`。为什么末行要返回函数名，不能直接返回 `x + n`？

## 和 Java Lambda 对照

| 想做什么 | Python | Java |
| --- | --- | --- |
| 不接收参数 | `lambda: 42` | `() -> 42` |
| 给一个数加上 n | `lambda x: x + n` | `x -> x + n` |
| 接收两个参数 | `lambda x, y: x + y` | `(x, y) -> x + y` |
| 负数改成零 | `lambda x: 0 if x < 0 else x` | `x -> x < 0 ? 0 : x` |

Python 的 `lambda` 函数体只能是一个表达式，结果自动返回。可以写[[条件表达式]]，要分几步执行语句就用 `def`。

Java 还允许用花括号写语句块。原表把这种写法一概记成了“必须写 return”。要看目标函数式接口的返回类型。

- 返回 `void` 时，可以直接打印，例如 `x -> { System.out.println(x); }`。
- 接口要求返回值时，语句块不能自然执行到末尾，每条 `return` 都要带值，例如 `x -> { return x + 1; }`。

[Python 的 lambda](https://docs.python.org/zh-cn/3.13/tutorial/controlflow.html#lambda-expressions)
· [Java 语言规范 15.27.2](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html#jls-15.27.2)
