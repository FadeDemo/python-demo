---
aliases:
  - "uuid4"
  - "uuid7"
  - "UUID"
  - "id_factory"
用途: 速查
cssclasses:
  - python-guide
---

# 参数要一个 ID，还是每次都能给出新 ID 的函数？

[[脚本与应用配置|← 脚本与应用配置]]　/　[[日志记录与异常现场|用请求标识串起记录 →]]

## 只差一对括号

```python
import uuid
from collections.abc import Callable


def save_record(record_id: uuid.UUID) -> str:
    return record_id.hex


def new_id(id_factory: Callable[[], uuid.UUID] = uuid.uuid4) -> uuid.UUID:
    return id_factory()


uid = new_id()
assert uid.version == 4
assert len(str(uid)) == 36 and len(save_record(uid)) == 32
assert len(uid.bytes) == 16 and uuid.UUID(int=uid.int) == uid
```

`uuid.uuid4` 是工厂，`uuid.uuid4()` 是一次生成的 UUID 对象。
`str(uid)` 有连字符，`uid.hex` 没有，两者传给日志函数时都按 `str` 标注。
把 `uuid.uuid4()` 直接写成参数默认值会在定义函数时就生成一次，后续调用会沿用它。

## 什么时候需要相同的结果

- `uuid4()` 随机生成，没有按时间排序的保证。
- `uuid1()` 包含时间和节点信息，可能带出机器地址。
- `uuid3` 和 `uuid5` 根据命名空间与名字确定结果。
  两次 `uuid.uuid5(uuid.NAMESPACE_DNS, "example.org")` 得到相同标识。
- Python 3.14 起有 `uuid7()`，包含毫秒时间戳。有序性可能有助于[数据库索引的局部性](https://www.rfc-editor.org/rfc/rfc9562.html#section-6.11)，实际写入表现仍要测。
  本仓库的 Python 3.13 示例用 `uuid4`。

[UUID 对象](https://docs.python.org/3.13/library/uuid.html) · [3.14 新增的 uuid7](https://docs.python.org/3.14/library/uuid.html#uuid.uuid7)
