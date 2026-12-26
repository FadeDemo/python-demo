---
aliases:
  - "Draft202012Validator"
  - "validate"
  - "is_valid"
  - "iter_errors"
用途: 实验
cssclasses:
  - python-guide
---

# 同一条记录有两处问题，怎样一次看到？

[[文件与数据交换|← 文件与数据交换]]　/　[[定位 JSON 校验错误|追踪嵌套错误 →]]

## 先校验规则

`json.loads` 能确定文本能否解析。
要让对象必须有 `name` 和 `age`，且年龄是非负整数，还得检查数据结构。原页选用 JSON Schema 的 2020-12 草案。
`Draft202012Validator` 指定这个版本，和早期的 Draft 4、7、2019-09 要分开看。

在能导入 `jsonschema` 的环境运行。本页示例用 4.26.0 核对。
自己构造校验器前先调 `check_schema`，规则不符合元模式时会报 `SchemaError`，例如把 `type` 写成 `int`。
拼错的关键字可能被当作未知关键字忽略。

```python
from jsonschema import Draft202012Validator

schema = {
    "$schema": "https://json-schema.org/draft/2020-12/schema",
    "type": "object",
    "properties": {
        "name": {"type": "string"},
        "age": {"type": "integer", "minimum": 0},
    },
    "required": ["name", "age"],
}
Draft202012Validator.check_schema(schema)
validator = Draft202012Validator(schema)
```

## 按需要选返回值

```python
validator.validate({"name": "Alice", "age": 25})
assert validator.is_valid({"name": "Charlie", "age": 30})
assert not validator.is_valid({"name": "Bob", "age": -5})

bad = {"age": -5}
errors = list(validator.iter_errors(bad))
for err in errors:
    print(list(err.absolute_path), err.validator, err.message)
```

- `validate` 成功返回 `None`，失败抛 `ValidationError`。把 Alice 换成上面的 Bob，年龄会违反 `minimum`。
- `is_valid` 只给布尔值，适合决定是否继续。
- `iter_errors` 逐条产生错误。`bad` 同时少了 `name`，且 `age` 为负。按规则和位置核对结果，无需假定报错顺序。

| 位置 | 规则 | 正在检查的值 |
| --- | --- | --- |
| `[]` | `required` | 整个 `{"age": -5}` |
| `["age"]` | `minimum` | `-5` |

缺掉的字段还没有值可检查，所以 `required` 指向包含它的对象。
要把错误定位到数组元素，继续看[[定位 JSON 校验错误#一条规则检查多大的数据|instance 的范围]]。

[校验器接口](https://python-jsonschema.readthedocs.io/en/stable/validate/)
· [2020-12 校验词汇](https://json-schema.org/draft/2020-12/json-schema-validation)
