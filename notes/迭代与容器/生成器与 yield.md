---
aliases:
  - "生成器与迭代器的区别"
  - "Generator"
  - "send"
  - "yield"
  - "isgenerator"
用途: 实验
cssclasses:
  - python-guide
---

# 暂停在 yield 的函数，下次从哪儿继续？

[[迭代与容器|← 迭代与容器]]　/　[[生成器表达式|用一行写筛选和转换 →]]

## 用函数重写倒序迭代器

```pycon
>>> from collections.abc import Generator, Iterator
>>> import inspect
>>> def reverse(data: str) -> Iterator[str]:
...     for i in range(len(data) - 1, -1, -1):
...         yield data[i]
...
>>> g = reverse("golf")
>>> inspect.isgeneratorfunction(reverse), inspect.isgenerator(g)
(True, True)
>>> isinstance(g, Generator), isinstance(iter([1]), Generator)
(True, False)
>>> next(g), list(g)
('f', ['l', 'o', 'g'])
```

调用 `reverse` 先得到生成器，第一次取值才执行循环。
下次继续时 `i` 和局部变量都还在。对比[[迭代器与耗尽#自己实现倒序读取|手写的 Reverse]]，每个生成器都是迭代器，迭代器还可以由其他方式实现。
函数正常结束即表示耗尽，在生成器体内用 `return` 结束。

## 产出、接收和最终返回

`Generator[float, int | None, str]` 的三个位置依次是每次产出的平均数、允许发回的输入、最后的总结。原例拿 `None` 通知结束，接收类型也要容纳它。

```pycon
>>> def calc_average() -> Generator[float, int | None, str]:
...     total = count = 0
...     while True:
...         value = yield (total / count if count else 0.0)
...         if value is None:
...             return f"共处理 {count} 个数字"
...         total += value
...         count += 1
...
>>> avg = calc_average()
>>> next(avg)
0.0
>>> avg.send(4), avg.send(9)
(4.0, 6.5)
>>> try:
...     avg.send(None)
... except StopIteration as stop:
...     print(stop.value)
...
共处理 2 个数字
```

第一次用 `next` 或 `send(None)` 让生成器运行到第一个 `yield`。
随后 `send(4)` 把 4 交给暂停处的 `value`，并取回下一次产出的 4.0。
`return` 的值放在 `StopIteration.value` 里，普通 `for` 循环不会把它再当一项产出。
还有 `throw` 和 `close`，分别用于在暂停处抛入异常和请求关闭。

## 调用方到底需要哪些能力

```python
from collections.abc import Iterable, Iterator


def read_lines() -> Iterator[str]:
    yield "第一行"
    yield "第二行"


def process_stream(data_stream: Iterable[int]) -> int:
    return sum(data_stream)


assert list(read_lines()) == ["第一行", "第二行"]
assert process_stream(x for x in range(10)) == 45
```

只承诺可以逐个取值就返回 `Iterator[str]`。若明确要求生成器的额外方法，可以写 `Generator[str, None, None]`。
`process_stream` 只遍历，放宽为 `Iterable[int]` 后列表也能用。

[生成器方法](https://docs.python.org/3.13/reference/expressions.html#generator-iterator-methods)
· [标注生成器](https://docs.python.org/3.13/library/typing.html#annotating-generators-and-coroutines)
· [inspect](https://docs.python.org/3.13/library/inspect.html#inspect.isgenerator)
