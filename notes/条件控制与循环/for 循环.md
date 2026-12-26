---
aliases:
  - for
  - for 语句
  - for in
  - 遍历时删除元素
  - 循环体缩进
用途: 原理
cssclasses:
  - python-guide
---

# 遍历字典时，怎么删掉不活跃的用户？

[[条件控制与循环|← 条件控制与循环]]　/　[[遍历技巧|同时拿到编号和元素 →]]

## 每次拿到一个元素

```pycon
>>> for word in ["cat", "window", "defenestrate"]:
...     print(word, len(word))
...
cat 3
window 6
defenestrate 12
```

`word` 直接拿到单词。要看它排在第几个，可以加上 `enumerate`。

## 边遍历边删除，应该遍历哪一份

原笔记在这里提到了 Java 的 for-each 循环，也在 `user, status` 下面画了线。
看循环包含哪些语句，先看[[条件判断#缩进决定哪些行一起执行|循环体的缩进]]。
`users.items()` 每轮提供一个键值对，循环把它[[序列解包#几个名字接几个值|拆给两个名字]]。
如果直接在遍历过程中增删原字典的键，可能碰到 `RuntimeError`，也可能漏掉一些项。

要让原字典去掉不活跃的用户，可以遍历副本，删除原件里的键。

```pycon
>>> users = {"Hans": "active", "Éléonore": "inactive", "景太郎": "active"}
>>> for user, status in users.copy().items():
...     if status == "inactive":
...         del users[user]
...
>>> users
{'Hans': 'active', '景太郎': 'active'}
```

如果还要保留原字典，就另建一份。下面把同一段循环改写成[[字典推导式]]，再核对结果。

```pycon
>>> users = {"Hans": "active", "Éléonore": "inactive", "景太郎": "active"}
>>> active_users = {}
>>> for user, status in users.items():
...     if status == "active":
...         active_users[user] = status
...
>>> active_users == {u: s for u, s in users.items() if s == "active"}
True
>>> len(users), len(active_users)
(3, 2)
```

这两种做法在原例里留下相同的人。假如还有 `"pending"`，删除 `"inactive"` 会留下它，只收集 `"active"` 会略过它。
所以除了看是否保留原字典，还要看[[条件判断|筛选条件]]是否一致。

## 换个容器，循环变量会拿到什么

| 循环 | 每轮的值 |
| --- | --- |
| `for word in words` | 列表里下一个单词 |
| `for name in users` | 字典里的一个键 |
| `for status in users.values()` | 一个状态，可能和上一轮相同 |
| `for name, status in users.items()` | 同一条记录的键和值 |
| `for word in set(words)` | 一个去重后的单词，顺序没有保证 |

`for` 从可迭代对象取得[[迭代器与耗尽|迭代器]]，逐个取值，取完就正常结束。
如果只是要循环固定次数，可以用[[range 函数]]。结束时还要处理「始终没找到」的情况，见[[循环中的 else]]。

## 在项目里把推导式改回循环

在项目根目录运行下面的命令。进入交互窗口后，用普通循环重写[筛选管理员的推导式](https://github.com/FadeDemo/python-demo/blob/bb697037afbd7943b645392aa3ed059d5fd9eb48/list_example.py#L24-L33)。

![[列表推导式#^list-lab]]

```pycon
>>> names = []
>>> for user in users:
...     if user["role"] == "admin":
...         names.append(user["name"])
...
>>> names, names == admin_names
(['Alice', 'Charlie'], True)
```

这里的 `users` 来自脚本，是一份列表，每一项才是字典。统计同一个词出现几次时，还要把每次出现的次数加起来，
可以接着做[[键存在性判断#在项目里重算词频|词频实验]]。

[遍历时修改集合](https://docs.python.org/zh-cn/3.13/tutorial/controlflow.html#for-statements)
· [字典视图](https://docs.python.org/zh-cn/3.13/library/stdtypes.html#dictionary-view-objects)
