---
aliases:
  - "collections.Counter"
  - "词频"
  - "most_common"
  - "多重集"
用途: 速查
cssclasses:
  - python-guide
---

# 字典里没有这个词，为什么可以直接加一？

[[迭代与容器|← 迭代与容器]]　/　[[有序插入与最小堆|按顺序取结果 →]]

## 缺失的计数从零开始

```pycon
>>> from collections import Counter
>>> empty = Counter()
>>> empty, len(empty), bool(empty)
(Counter(), 0, False)
>>> c = Counter(["a", "b", "a"])
>>> c["z"], "z" in c, c.get("z")
(0, False, None)
>>> c["z"] += 1
>>> c.update({"a": 2})
>>> c.most_common(2), c.total()
([('a', 4), ('b', 1)], 6)
>>> list(Counter(a=2, b=1, c=0).elements())
['a', 'a', 'b']
```

`Counter` 是 `dict` 的子类，键需要[[可哈希性|可哈希]]。不传参数会创建一个空 `Counter`，之后再通过下标赋值或 `update` 累加。
`c["z"]` 读出零但不会自动插入。`update` 累加计数，`subtract` 可以留下零和负值。
`elements` 按正整数次数重复元素，`total` 自 3.10 起可用。`most_common` 在次数相同时保留首次出现的顺序。

## 比较两批数据

```pycon
>>> a, b = Counter(x=3, y=1), Counter(x=1, y=2, z=4)
>>> a + b, a - b
(Counter({'x': 4, 'z': 4, 'y': 3}), Counter({'x': 2}))
>>> a & b, a | b
(Counter({'x': 1, 'y': 1}), Counter({'z': 4, 'x': 3, 'y': 2}))
>>> a.subtract(b)
>>> +a, -a
(Counter({'x': 2}), Counter({'z': 4, 'y': 1}))
```

二元算术和多重集运算只保留正结果，交集逐键取小，并集逐键取大。一元 `+` 挑出正数，`-` 则把负数取反后留下。

## 看字符、词语还是订单

```pycon
>>> Counter("listen") == Counter("silent")
True
>>> Counter("abracadabra").most_common(2)
[('a', 5), ('b', 2)]
>>> text = "Python code Python"
>>> Counter(text.lower().split()).most_common(10)
[('python', 2), ('code', 1)]
```

直接传字符串统计的是字符。订单按状态分组用 `Counter(order.status for order in orders)`，不必先建一份状态列表。对照[[键存在性判断#在项目里重算词频|普通字典如何计数]]。

[Counter](https://docs.python.org/3.13/library/collections.html#collections.Counter)
