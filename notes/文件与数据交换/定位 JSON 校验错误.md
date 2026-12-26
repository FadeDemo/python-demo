---
aliases:
  - "ValidationError"
  - "absolute_path 和 path 有啥区别"
  - "relative_path"
  - "json_path"
  - "validator_value"
用途: 排错
cssclasses:
  - python-guide
---

# path 和 absolute_path 为什么有时完全相同？

[[文件与数据交换|← 文件与数据交换]]　/　[[JSON Schema 校验|选择校验方法 →]]

## 一条规则检查多大的数据

`err.instance` 是当前失败的规则正在检查的值。原页右侧批注把这个范围从“整个输入”细化到了某个字段，甚至数组中的一个元素。下面保留原来给摘要卡片写的约束。

```python
from jsonschema import Draft202012Validator

text = {"type": "string", "minLength": 1}
card = {
    "$schema": "https://json-schema.org/draft/2020-12/schema",
    "type": "object",
    "additionalProperties": False,
    "required": ["title", "summary", "questions", "source_ids"],
    "properties": {
        "title": text,
        "summary": text,
        "questions": {"type": "array", "minItems": 2, "maxItems": 5, "items": text},
        "source_ids": {
            "type": "array", "minItems": 1, "uniqueItems": True, "items": text,
        },
    },
}
Draft202012Validator.check_schema(card)
check = Draft202012Validator(card)
data = {"summary": "摘要", "questions": ["", "问题"], "source_ids": ["s1"]}
for err in check.iter_errors(data):
    print(err.json_path, err.validator, err.validator_value, err.instance)
```

| 情况 | `validator` | `validator_value` | `instance` | `list(absolute_path)` |
| --- | --- | --- | --- | --- |
| 缺 `title` | `required` | 必填字段列表 | 整个对象 | `[]` |
| `questions` 是字符串 | `type` | `"array"` | `"not-array"` | `["questions"]` |
| 第一项是空串 | `minLength` | `1` | `""` | `["questions", 0]` |

`message` 适合给人读。程序判断优先看结构化属性。比如求缺失的字段名，可在确认规则是 `required` 后，
用 `[k for k in err.validator_value if k not in err.instance]`。
多个缺失字段可能触发多条错误，汇总时按对象位置去重。

## 到子错误里看差异

普通顶层错误的 `path` 和 `absolute_path` 往往一样。
把原笔记的 `user.profile.age` 放进 `anyOf`，让 `profile` 可以是一个含整数年龄的对象，或者为空。
接着把年龄写成字符串，让两个分支都失败。

```python
from jsonschema import Draft202012Validator

profile = {
    "anyOf": [
        {
            "type": "object",
            "required": ["age"],
            "properties": {"age": {"type": "integer"}},
        },
        {"type": "null"},
    ]
}
rule = {"properties": {"user": {"properties": {"profile": profile}}}}
data = {"user": {"profile": {"age": "abc"}}}
parent = next(Draft202012Validator(rule).iter_errors(data))
child = next(e for e in parent.context if list(e.path) == ["age"])
print(list(parent.path))
print(list(child.path), list(child.absolute_path))
print(child.json_path)
```

```text
['user', 'profile']
['age'] ['user', 'profile', 'age']
$.user.profile.age
```

`path` 是 `relative_path` 的别名，类型是 `deque`。
子错误只记录从父错误到当前值的那段路。`absolute_path` 连同父级路径一起返回，`json_path` 适合直接显示。
`context` 收集组合规则产生的子错误，`parent` 反向指向父错误。

## 数据位置和规则位置

`schema` 是失败的那段规则，`schema_path` 给出相对当前错误上下文的规则路径，
要从根规则开始看用 `absolute_schema_path`。
`cause` 可以保留底层异常，常见于格式检查。`oneOf` 要求恰好一个分支匹配，多个分支同时成功也会使它失败，不能假定所有组合错误都有子错误。

[oneOf 的约束](https://json-schema.org/draft/2020-12/json-schema-core#section-10.2.1.3)
· [错误属性与上下文](https://python-jsonschema.readthedocs.io/en/stable/errors/)
