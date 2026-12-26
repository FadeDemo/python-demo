---
aliases:
  - "doctest"
  - "unittest"
  - "常用 self.assertxxx"
  - "assertRaises"
用途: 实验
cssclasses:
  - python-guide
---

# 文档里的平均值示例还算得对吗？

[[自动化测试|← 自动化测试]]　/　[[检索测试实验|对照 pytest 断言 →]]

## 让文档里的例子参与测试

将下面的代码保存为 `average_demo.py`。`doctest` 查找[[文档字符串]]中的交互片段，把实际显示的结果和示例逐行比较。

```python
def average(values):
    """计算算术平均值。

    >>> print(average([20, 30, 70]))
    40.0
    """
    return sum(values) / len(values)


if __name__ == "__main__":
    import doctest
    doctest.testmod()
```

在同一目录运行 `python -m doctest -v average_demo.py` 可以看到每次比较。直接运行文件也会由 `testmod()` 检查示例，默认通过时没有输出。

## 把边界条件放进测试文件

将下面的代码放进同目录的 `test_average.py`，运行 `python -m unittest -v test_average`。把正常值和异常拆开，能从失败名判断哪种输入出了问题。

```python
import unittest

from average_demo import average


class TestStatisticalFunctions(unittest.TestCase):
    def test_average(self):
        self.assertEqual(average([20, 30, 70]), 40.0)
        self.assertEqual(round(average([1, 5, 7]), 1), 4.3)

    def test_empty(self):
        with self.assertRaises(ZeroDivisionError):
            average([])

    def test_wrong_call(self):
        with self.assertRaises(TypeError):
            average(20, 30, 70)


if __name__ == "__main__":
    unittest.main()
```

空列表在除法时失败。传三个位置参数在进入函数前就失败。若日后决定为空列表主动抛 `ValueError`，相应的测试也要跟着约定一起改。

## 选哪一种断言

| 需要检查 | TestCase 方法 |
| --- | --- |
| 值相等，失败时查看差异 | `self.assertEqual(actual, expected)` |
| 指向同一个对象 | `self.assertIs(a, b)` |
| 属于某个类型，含子类 | `self.assertIsInstance(obj, cls)` |
| 出现指定异常 | `with self.assertRaises(ValueError):` |

普通 `assert` 在 Python 的 `-O` 模式下会被移除。`self.assertEqual` 等方法仍会调用。pytest 在收集测试时会对断言做额外处理。

[doctest](https://docs.python.org/3.13/library/doctest.html) · [TestCase 断言](https://docs.python.org/3.13/library/unittest.html#unittest.TestCase.assertEqual)
