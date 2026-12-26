---
aliases:
  - fstring
  - f-string 的显式字符串转换语法
  - 格式化字符串字面量
  - "!s 和 !r"
  - f-string 对齐
用途: 实验
cssclasses:
  - python-guide
---

# 同样写了 10，为什么电话号码靠右，姓名靠左？

[[字符串与文本|← 字符串与文本]]　/　[[字符串格式化|查 format 和模板 →]]

## 给两列加上边界

```pycon
>>> name, phone = "Jack", 4098
>>> print(f"|{name:10}|{phone:10d}|")
|Jack      |      4098|
>>> print(f"|{name:>10}|{phone:<10d}|")
|      Jack|4098      |
```

## 电话号码怎么突然右对齐了

原页在号码那一列画了个圈。把两端的竖线加上，就能数出六个空格补在哪一边。
`10` 是最小宽度，`d` 表示十进制整数。字符串默认靠左，数字默认靠右。用 `<` 指定靠左，`>` 指定靠右，`^` 居中。

补充对照只改一处，在格式化之前先把号码转成字符串。

```pycon
>>> phone = 4098
>>> print(f"|{phone:10}|{phone!s:10}|")
|      4098|4098      |
>>> print(f"|{phone:2d}|")
|4098|
```

`!s` 先做 `str(phone)`，接着按字符串的规则排版。宽度写成 2 也不会截掉数字。
号码开头的零如果有意义，可以从一开始就用字符串保存，或按约定[[字符串格式化#对齐和补零|补足位数]]。

## 异常消息为什么少了异常类型

```pycon
>>> error = ValueError("invalid value")
>>> print(f"{error!s}")
invalid value
>>> print(f"{error!r}")
ValueError('invalid value')
>>> print(f"{'你'!a}")
'\u4f60'
```

`!s` 调用 `str`，`!r` 调用 `repr`，`!a` 调用 `ascii`，会把表示中非 ASCII 的字符转义。
想看清空格和换行时，可以用 `!r` 检查[[str 与 repr 的区别#引号和反斜杠去哪了|字符串的实际内容]]。
要拿到抛出异常时传入的值，可以[[异常对象与异常参数#该用哪一种写法|对照异常参数和格式化后的文字]]。

## 等号把什么打印出来了

在引号前写 `f` 或 `F`，花括号里的表达式会在执行到这行时求值。把等号放在表达式后面，可以一起显示表达式和结果。
要输出花括号本身，把它写两遍。

```pycon
>>> bugs, count, area = "roaches", 13, "living room"
>>> print(f"{bugs=} {count=} {area=}")
bugs='roaches' count=13 area='living room'
>>> print(f"{{{count + 1}}}")
{14}
```

## 点积后面的四位小数

原页的 `f"np.dot(a, b) =  {c:.4f}"` 显示 `2501072.5817`。
等号左边的 `np.dot(a, b)` 只是写在引号里的说明，花括号里实际读取的是 `c`。原图没有给出向量，无法从这一行还原点积。

用仓库里的余弦相似度脚本做个对照。
[numpy_cosine_example.py](https://github.com/FadeDemo/python-demo/blob/bb697037afbd7943b645392aa3ed059d5fd9eb48/numpy_cosine_example.py)
直接把函数调用放进了花括号。
在项目根目录用装有 NumPy 的解释器运行下面的命令。

```bash
.venv/bin/python -B -i numpy_cosine_example.py
```

```pycon
>>> print(f"{cosine_similarity(fruit1, fruit2):.4f}")
0.9829
>>> print(f"{cosine_similarity(fruit1, car):.4f}")
0.3288
```

每次执行都会重新计算相似度。`.4f` 把结果显示成小数点后四位。
接着让第一个向量和自己比较，看看[[舍入与近似比较#为什么显示 1.0000 却不等于 1|显示为 1.0000 的值离 1 还有多远]]。

[格式化字符串字面量](https://docs.python.org/zh-cn/3.13/reference/lexical_analysis.html#f-strings)
· [字段宽度与对齐](https://docs.python.org/zh-cn/3.13/library/string.html#format-specification-mini-language)
