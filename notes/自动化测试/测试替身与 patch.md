---
aliases:
  - "Fake"
  - "Stub"
  - "Mock"
  - "Spy"
  - "patch"
  - "wraps"
  - "unittest.mock"
用途: 实验
cssclasses:
  - python-guide
---

# 为什么 patch 了模型函数，测试还在调用原实现？

[[自动化测试|← 自动化测试]]　/　[[验证异常与日志|观察失败时的记录 →]]

## 先把客户端当作参数传进来

原例问 `What is RAG?`。下面的函数只依赖客户端的 `generate` 方法。把代码放到 `test_answer.py`，可以在没有网络和模型服务的环境里测试。

```python
from unittest.mock import Mock


def answer_question(question, model_client):
    return model_client.generate(question)


class StubModelClient:
    def generate(self, question):
        return "fixed answer"


class FakeModelClient:
    def __init__(self, answers):
        self.answers = answers

    def generate(self, question):
        return self.answers[question]


def test_answer_with_stub():
    assert answer_question("What is RAG?", StubModelClient()) == "fixed answer"


def test_answer_with_fake():
    client = FakeModelClient({"What is RAG?": "Retrieval-augmented generation"})
    assert answer_question("What is RAG?", client) == "Retrieval-augmented generation"


def test_answer_calls_model_once():
    client = Mock()
    client.generate.return_value = "fixed answer"
    assert answer_question("What is RAG?", client) == "fixed answer"
    client.generate.assert_called_once_with("What is RAG?")
```

Stub 提供事先选定的结果。Fake 在内存里实际查表，不同问题能得到不同回答。Mock 还能记录调用。只有“原问题须原样传递且只调用一次”属于约定时，才值得检查次数和参数。

## 记录调用，同时执行原方法

`Mock(return_value="固定结果")` 可以像函数一样接收 `"hello"`，直接返回固定结果。
原笔记还想观察 `executor.execute_call(call)` 的真实执行过程，这种用法常称为 Spy。
用 `wraps` 包住已有方法，离开 `with` 后恢复。

```python
from unittest.mock import patch

client = FakeModelClient({"What is RAG?": "RAG"})
with patch.object(client, "generate", wraps=client.generate) as recorded:
    assert client.generate("What is RAG?") == "RAG"
    recorded.assert_called_once_with("What is RAG?")
```

`wraps` 会执行原逻辑。要隔离付费调用时改用固定返回值。标准库 `unittest.mock` 可以直接配合 pytest。
内置的 `monkeypatch` 适合临时改属性、字典和环境变量，`mocker` 则来自单独的 pytest-mock 插件。

## patch 的目标由查找位置决定

原项目的 `engineering_foundations.answering`
里写着 `from engineering_foundations.model_gateway import generate_answer`。
这一步已经把名字绑定到 `answering`。函数执行时查找的是本模块的 `generate_answer`，要替换这里的绑定。

下面保留原项目写法，需要能导入原模块。上面的独立练习已经显式传入客户端，无需这段替换。

```python
from unittest.mock import patch
from engineering_foundations.answering import answer_question

with patch(
    "engineering_foundations.answering.generate_answer",
    return_value="fixed answer",
) as generate:
    assert answer_question("What is RAG?") == "fixed answer"
    generate.assert_called_once_with("What is RAG?")
```

若函数改成通过 `model_gateway.generate_answer` 取属性，跟着它实际使用的模块对象查找。对照[[import 与名称绑定|两种导入写法]]，能看出只替换定义处为何有时无效。

[替换位置和调用断言](https://docs.python.org/3.13/library/unittest.mock.html#where-to-patch)
· [monkeypatch](https://docs.pytest.org/en/stable/how-to/monkeypatch.html)
