---
aliases:
  - for else
  - while else
  - 循环的 else 子句
  - 循环正常结束
用途: 原理
cssclasses:
  - python-guide
---

# 循环里的 else 到底和谁配对？

[[条件控制与循环|← 条件控制与循环]]　/　[[循环控制#跟着分数走一遍|按分数追踪退出路径 →]]

## 先看 else 和谁对齐

```pycon
>>> for n in [3, 5]:
...     if n % 2 == 0:
...         break
... else:
...     print("没找到偶数")
...
没找到偶数
```

`else` 与 `for` 对齐。所有数都看完了，一次也没有执行 `break`。

## 一个候选都没有会怎样

原笔记给「因为 break 而结束，else 就不会执行」画了下划线。把同一个查找过程换三组输入。

```pycon
>>> def first_even(numbers):
...     for n in numbers:
...         if n % 2 == 0:
...             break
...     else:
...         return "没找到"
...     return n
...
>>> first_even([3, 4, 6]), first_even([3, 5]), first_even([])
(4, '没找到', '没找到')
```

空列表一开始就取不到下一项，仍然会进入 `else`。`continue` 本身也不会阻止它执行。
如果在循环体里提前 `return`，或者异常传出了循环，程序已经从别处离开，同样走不到 `else`。

## 两层循环只跳出哪一层

沿用原页的 2 到 9。对每个 `n`，内层从 2 开始尝试，遇到第一个整除它的数就停。

```pycon
>>> for n in range(2, 10):
...     for x in range(2, n):
...         if n % x == 0:
...             print(n, "equals", x, "*", n // x)
...             break
...     else:
...         print(n, "is a prime number")
...
2 is a prime number
3 is a prime number
4 equals 2 * 2
5 is a prime number
6 equals 2 * 3
7 is a prime number
8 equals 2 * 4
9 equals 3 * 3
```

`n` 为 2 时，[[range 函数#起点、终点和步长怎么读|range(2, 2) 为空]]，直接进入内层的 `else`。
`n` 为 4 时，`x` 取到 2 就跳出内层。下一行输出仍然能看到 5，因为外层还在继续。

## while 也可以带 else

```pycon
>>> n = 2
>>> while n > 0:
...     n -= 1
... else:
...     print("条件为假", n)
...
条件为假 0
```

`for` 正常结束的标志是取完了，`while` 则是条件变成假。换成[[捕获异常#else 放什么|try 的 else]]，要看 `try` 子句能否正常执行到末尾。

[循环的 else 子句](https://docs.python.org/zh-cn/3.13/tutorial/controlflow.html#else-clauses-on-loops)
· [while 的结束条件](https://docs.python.org/zh-cn/3.13/reference/compound_stmts.html#the-while-statement)
· [try 的 else](https://docs.python.org/zh-cn/3.13/reference/compound_stmts.html#else-clause)
