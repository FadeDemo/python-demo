---
aliases:
  - "json"
  - "JSONL"
  - "load 和 loads"
  - "dump 和 dumps"
  - "反序列化"
  - "ensure_ascii"
用途: 速查
cssclasses:
  - python-guide
---

# 手里有字符串、文件或一行记录，该用哪个函数？

[[文件与数据交换|← 文件与数据交换]]　/　[[JSON Schema 校验|检查数据结构 →]]

## 看输入是文本还是流

| 数据往哪走 | 函数 | 结果 |
| --- | --- | --- |
| JSON 文本到 Python | `json.loads(text)` | 根值对应的对象，也接受 `bytes` 和 `bytearray` |
| 已打开的文件到 Python | `json.load(f)` | 一个完整文档的根值 |
| Python 到字符串 | `json.dumps(data)` | `str` |
| Python 到文本流 | `json.dump(data, f)` | 写入 `f`，返回 `None` |

`json.loads('[1, "simple", "list"]')` 得到列表。
顶层也可以只有一个数或 `null`。默认转换时，对象变 `dict`，数组变 `list`，字符串变 `str`，整数字面量变 `int`，
带小数点或指数的数变 `float`，`true`、`false`、`null` 分别变成 `True`、`False`、`None`。

## 中文怎么变成了反斜杠

```pycon
>>> import json
>>> data = {"name": "御坂美琴", "level": 5}
>>> escaped = json.dumps(data)
>>> print(escaped)
{"name": "\u5fa1\u5742\u7f8e\u7434", "level": 5}
>>> print(json.dumps(data, ensure_ascii=False))
{"name": "御坂美琴", "level": 5}
>>> json.loads(escaped) == data
True
```

两份文本解出来相同。`ensure_ascii=False` 决定是否保留可读的非 ASCII 字符。
用 UTF-8 打开文本文件决定字符怎么存成字节。`indent=2` 方便人工检查。
自定义对象要先明确如何转换为 JSON 可以表达的值。原页提到的 `pickle` 适合 Python 对象，不能用来加载不可信的数据。

## 配置读完先看类型

原例从 `data/config.json` 取 `language`。当配置中有 `{"language": "zh-CN"}` 时得到 `zh-CN`。
运行前准备好输入，在仓库根目录执行。下面的输出用 `x` 防止误覆盖，同名文件存在会报 `FileExistsError`。

```python
import json
from pathlib import Path

with Path("data/config.json").open(encoding="utf-8") as f:
    config = json.load(f)
if isinstance(config, dict) and "language" in config:
    print(config["language"])

out = Path(".agent-tmp/python-file-handling/records.json")
out.parent.mkdir(parents=True, exist_ok=True)
records = [{"title": "向量检索", "status": "learning"}]
with out.open("x", encoding="utf-8") as f:
    json.dump(records, f, ensure_ascii=False, indent=2)
```

`json.loads('{"name": "Alice", "age": 25, "is_student": false}')` 返回字典，直接用 `data[key]` 访问不存在的键会抛出 `KeyError`；可选字段先用 `in` 检查或改用 `get`，见[[键存在性判断#缺键时要不要写回|缺键处理]]。
若要继续从 `user` 取 `email`，先区分[[键存在性判断#从 JSON 里连取两层|缺键、null 和类型不符]]。

## 一行一条的 JSON Lines

`.jsonl` 文件每行是一份完整的 JSON 值，常用对象。不能用一次 `load` 读取多个并排的根值。原例按物理行号从 1 开始，容忍空白行。

```python
import json
from pathlib import Path

with Path("data/documents.jsonl").open(encoding="utf-8") as f:
    for number, line in enumerate(f, start=1):
        if line.strip():
            print(number, json.loads(line))
```

原文件有三行有效记录，输出的行号是 1、2、3。若第 2 行是空行，后面的行号不会前移。严格的 JSON Lines 要求每行都是合法的 JSON 值，空行不合规。上面的跳过逻辑是读入时的容错策略。

[json 编解码](https://docs.python.org/3.13/library/json.html)
· [JSON Lines 格式](https://jsonlines.org/) · [pickle 警告](https://docs.python.org/3.13/library/pickle.html)
