---
aliases:
  - "typing.Any"
  - "object"
  - "cast"
  - "类型断言"
用途: 排错
cssclasses:
  - python-guide
---

# cast 成字典以后，怎么还是整数？

[[类型标注|← 类型标注]]　/　[[注解元数据与校验|真正检查输入 →]]

## 用 is 检查有没有变

```pycon
>>> from typing import Any, cast
>>> value: Any = 123
>>> data = cast(dict[str, object], value)
>>> data is value, type(data)
(True, <class 'int'>)
>>> try:
...     data["name"]
... except TypeError as error:
...     print(error)
...
'int' object is not subscriptable
```

`cast` 把指定的类型告诉静态检查器，运行时直接交回原值。若已经通过外部约定或独立检查知道返回结构，才有理由作出这项承诺。需要转换值时用实际构造或解析函数。

## Any 与 object 都能接收字符串

`get_data() -> Any` 返回 `"hello"`，
调用 `val.upper()` 可以成功，调用拼错的 `val.foo_bar_not_exist()` 就会抛 `AttributeError`。
检查器通常会放过两者，甚至允许 `num: int = val`。
这种不确定性还会传到后续表达式。`object` 也能接收任意对象，但要调用专有方法得先说明它是什么。

```python
def read_name(payload: object) -> str:
    if not isinstance(payload, dict):
        raise TypeError("需要字典")
    if not all(isinstance(k, str) for k in payload):
        raise TypeError("键必须是字符串")
    name = payload.get("name")
    if not isinstance(name, str):
        raise ValueError("需要字符串字段 name")
    return name.upper()


assert read_name({"name": "Tom", "age": 18}) == "TOM"
```

字典循环默认检查键。空字典同样能通过 `all`，因此还需要单独检查字段。对照[[全部与任一条件]]和[[字典字段与可选键]]。

[Any](https://docs.python.org/3.13/library/typing.html#the-any-type) · [cast](https://docs.python.org/3.13/library/typing.html#typing.cast)
