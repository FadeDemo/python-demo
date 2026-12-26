---
aliases:
  - "csv"
  - "DictReader"
  - "newline"
用途: 实验
cssclasses:
  - python-guide
---

# 三条记录为什么占了五行？

[[文件与数据交换|← 文件与数据交换]]　/　[[JSON 与 JSON Lines|比较逐行读取的边界 →]]

## 给第二篇文章的标题加一个换行

```pycon
>>> import csv
>>> from io import StringIO
>>> text = 'title,id\r\n路径基础,1\r\n"文件\n读写",2\r\n"逗号,示例",3\r\n'
>>> rows = list(csv.DictReader(StringIO(text, newline="")))
>>> len(text.splitlines()), len(rows), rows[0]["title"]
(5, 3, '路径基础')
>>> rows[1], rows[2]
({'title': '文件\n读写', 'id': '2'}, {'title': '逗号,示例', 'id': '3'})
```

第一行是字段名，双引号里面的换行和逗号都属于标题。手动 `splitlines()` 或 `split(",")` 会切错位置。编号也还是字符串。

## 从文件读同一批记录

```python
import csv
from pathlib import Path


def titles(path: Path):
    with path.open("r", encoding="utf-8", newline="") as file:
        for row in csv.DictReader(file):
            yield row["title"]
```

有本地样本时用 `list(titles(Path("data/articles.csv")))`。
`newline=""` 让文本层保留原换行，由 CSV 解析器识别记录边界。写文件时也用这个设置，避免某些平台多写回车。
分隔符不一致时指定 `delimiter`，解码失败先核对实际编码。需要缺失值、类型转换和分组统计时，再把数据交给[[表格分析与建模|pandas]]。

[csv 文件的换行处理](https://docs.python.org/3.13/library/csv.html)
