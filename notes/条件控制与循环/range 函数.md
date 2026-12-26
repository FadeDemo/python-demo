---
aliases:
  - range函数
  - range
  - range 步长
  - 倒序计数
用途: 速查
cssclasses:
  - python-guide
---

# range 从 6 倒数到 1，终点要填几？

[[条件控制与循环|← 条件控制与循环]]　/　[[遍历技巧#逆序和排序有什么不同|对照 reversed →]]

## 终点不包含在内

```pycon
>>> list(range(6, 1, -1))
[6, 5, 4, 3, 2]
>>> list(range(6, 0, -1))
[6, 5, 4, 3, 2, 1]
```

步长为负时，只保留比终点大的数。要把 1 也数进去，终点填 0。

## 起点、终点和步长怎么读

`range(stop)` 从 0 开始。`range(start, stop)` 指定起点，省略步长都按 1 前进。
第三个参数是步长。正步长要求当前值小于终点，负步长要求当前值大于终点。

```pycon
>>> range(5) == range(0, 5) == range(0, 5, 1)
True
>>> list(range(6)), list(range(1, 6))
([0, 1, 2, 3, 4, 5], [1, 2, 3, 4, 5])
>>> list(range(1, 6, 2))
[1, 3, 5]
>>> list(range(1, 6, -1)), list(range(6, 1))
([], [])
>>> range(1, 6, 0)
Traceback (most recent call last):
...
ValueError: range() arg 3 must not be zero
```

方向选反了会得到空范围。步长为零会触发 `ValueError`。空范围也会影响[[循环中的 else#一个候选都没有会怎样|循环的 else]]。

## 打印 range 为什么看不到所有数字

原页里两份说明对应不同版本。Python 2 的 `range` 返回列表。Python 3 的 `range` 是不可变的整数序列，
只保存描述范围所需的信息，使用时再算出相应的值。

```pycon
>>> range(10)
range(0, 10)
>>> r = range(1, 6)
>>> r[0], r[-1], len(r)
(1, 5, 5)
>>> list(r), tuple(r)
([1, 2, 3, 4, 5], (1, 2, 3, 4, 5))
>>> sum(range(4))
6
```

`sum` 可以直接遍历范围，算出 `0 + 1 + 2 + 3`。同一份 `range` 还能再遍历，
对照[[遍历技巧#为什么第二次取不到配对结果|只能消耗一次的 zip 迭代器]]就很清楚。

[Python 3 的 range 类型](https://docs.python.org/zh-cn/3.13/library/stdtypes.html#ranges)
· [Python 2 的 range](https://docs.python.org/2.7/library/functions.html#range)
