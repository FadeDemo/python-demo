---
aliases:
  - decimal
  - Decimal.from_float
  - 十进制定点和浮点算术
用途: 计算
cssclasses:
  - python-guide
---

# 同样保留两位小数，怎么差了一分？

[[数值与运算|← 数值与运算]]　/　[[Fraction 分数运算|需要保留分数 →]]

## 七角加百分之五

```pycon
>>> from decimal import Decimal
>>> Decimal("0.70") * Decimal("1.05")
Decimal('0.7350')
>>> round(Decimal("0.70") * Decimal("1.05"), 2)
Decimal('0.74')
>>> round(0.70 * 1.05, 2)
0.73
```

## 差别出在舍入之前

原例给 0.70 加上 5% 的税。用十进制文本构造的两个数相乘，得到 `0.7350`，末尾的零也保留了。
它恰好在 0.73 和 0.74 的中间。默认十进制上下文遇到正中间的值会向偶数舍入，所以选末位为 4 的 0.74。

换成浮点数，`0.70 * 1.05` 显示为 `0.735`。用 `Decimal.from_float(0.70 * 1.05)` 展开，
开头是 `0.734999999999999986…`，略低于中点，保留两位就得到 0.73。

## 先看输入有没有引号

```pycon
>>> from decimal import Decimal
>>> Decimal("0.1")
Decimal('0.1')
>>> Decimal.from_float(0.1)
Decimal('0.1000000000000000055511151231257827021181583404541015625')
>>> format(Decimal.from_float(0.1), ".17")
'0.10000000000000001'
```

第一行直接读取十进制文本。`from_float` 精确转换的是[[浮点数精度问题#为什么先选 56，约分后却是 55|已经保存的二进制近似值]]。
最后一行只改变显示。要按十进制手算的方式复核金额，尽量从原始文本开始，并明确在哪一步、按哪种规则舍入。

## 一元能分成几个一角

```pycon
>>> from decimal import Decimal
>>> Decimal("1.00") % Decimal(".10")
Decimal('0.00')
>>> 1.00 % 0.10
0.09999999999999995
>>> sum([Decimal("0.1")] * 10) == Decimal("1.0")
True
```

十个以浮点数保存的 `0.10` 的精确和略大于 1，所以浮点取余留下了接近一角的数。
要看为什么直接用 `sum` 却可能得到 1，接着看[[求和与精度#哪一步丢掉了精度|十次相加的对照]]。

## 精度设为 36 管什么

原例用 `getcontext().prec = 36` 改变当前上下文。这里只让设置在 `with` 块里生效，便于继续做别的实验。

```python
from decimal import Decimal, localcontext

with localcontext() as ctx:
    ctx.prec = 36
    print(Decimal(1) / Decimal(7))
```

实测输出 `0.142857142857142857142857142857142857`。
`prec` 控制运算结果的有效数字位数。1/7 在十进制下也会循环，想保留这个比值就用 [[Fraction 分数运算|Fraction]]。
如果要求固定保留两位小数，可以用 `value.quantize(Decimal("0.01"))`，其中 `value` 是待舍入的 Decimal 值。

[标准库教程 · 十进制浮点运算](https://docs.python.org/zh-cn/3.13/tutorial/stdlib2.html#decimal-floating-point-arithmetic)
· [decimal 精度和舍入](https://docs.python.org/zh-cn/3.13/library/decimal.html)
