---
aliases:
  - fractions
  - Fraction.from_float
  - 有理数
用途: 计算
cssclasses:
  - python-guide
---

# 为什么 Fraction 得到的分母这么长？

[[数值与运算|← 数值与运算]]　/　[[Decimal 十进制运算|改用十进制 →]]

## 同样写着 0.1

```pycon
>>> from fractions import Fraction
>>> Fraction("0.1")
Fraction(1, 10)
>>> Fraction.from_float(0.1)
Fraction(3602879701896397, 36028797018963968)
```

`Fraction` 在标准库的 `fractions` 模块里。第一行按十进制文本构造分数，第二行精确保留传入的浮点值。

## 算出多出来的那一点

原截图的长分母正好等于 `2**55`，它和[[浮点数精度问题#为什么先选 56，约分后却是 55|从 53 位精度推出来的分数]]一致。
补一个减法，就能判断浮点近似值偏向哪边。

```pycon
>>> from fractions import Fraction
>>> x = Fraction.from_float(0.1)
>>> x - Fraction(1, 10)
Fraction(1, 180143985094819840)
>>> x.limit_denominator(10)
Fraction(1, 10)
```

差是正的。`limit_denominator(10)` 会在分母不超过 10 的分数中找最接近 `x` 的一个。
这次找到了 1/10。只凭一个浮点数，无法确定输入时写下的是哪串十进制数字。

## 让三分之一参与运算

```pycon
>>> from fractions import Fraction
>>> third = Fraction(1, 3)
>>> third + third + third
Fraction(1, 1)
>>> third / Fraction(2, 3)
Fraction(1, 2)
>>> Fraction(1 / 3) == third
False
```

最后一行先做[[算术运算#商和余数一起取|整数的真除法]]，传进去的已经是浮点数。
想保留精确的 1/3，可以传两个整数，也可以直接写 `Fraction("1/3")`。
需要按十进制规则控制末位时，再看[[Decimal 十进制运算#精度设为 36 管什么|有效数字和小数位数的区别]]。

[Python 文档 · fractions 有理数](https://docs.python.org/zh-cn/3.13/library/fractions.html)
