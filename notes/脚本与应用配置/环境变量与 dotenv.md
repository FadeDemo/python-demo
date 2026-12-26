---
aliases:
  - "os.environ"
  - "os.getenv"
  - "load_dotenv"
  - "override"
  - "python-dotenv"
  - "操作环境变量"
用途: 实验
cssclasses:
  - python-guide
---

# 终端和 .env 都写了 MODEL，程序读到哪一个？

[[脚本与应用配置|← 脚本与应用配置]]　/　[[Pydantic 模型校验|把配置转成有类型的字段 →]]

## 先看进程里有没有值

`os.environ` 是当前进程里的环境映射。原页的 `os.environ["WORKON_HOME"] = "value"` 在本进程设置字符串。
`os.getenv("WORKON_HOME")` 和 `os.environ.get("WORKON_HOME")` 在缺键时默认返回 `None`。
`del os.environ["WORKON_HOME"]` 删除已存在的键。变量名沿用系统约定的大小写，例如 `PATH`。

原例还列出了 Windows 里的 `HOMEPATH`、`TEMP`、`PATHEXT`、
`SYSTEMROOT`、`LOGONSERVER` 和 `PROMPT`，分别涉及用户目录路径、临时目录、可执行扩展名、系统目录、登录服务器和命令提示符。
不同系统不保证都有这些变量。Windows 的 `setx` 会影响以后启动的进程，`/M` 指定系统范围，省略时默认用户范围。测试代码不需要持久修改它们。

## 只在内存里比较优先级

安装名为 `python-dotenv`，导入名是 `dotenv`。下面用模拟环境和字符串流代替真实的 `.env`，退出后恢复进程原来的值。

```python
import os
from io import StringIO
from unittest.mock import patch

from dotenv import load_dotenv

with patch.dict(os.environ, {"MODEL": "deployed"}):
    load_dotenv(stream=StringIO("MODEL=local\nPORT=8000\n"), override=False)
    assert os.getenv("MODEL") == "deployed"
    load_dotenv(stream=StringIO("MODEL=local\n"), override=True)
    assert os.getenv("MODEL") == "local"
```

`override=False` 是默认选择，已有值优先，即使它是空串。
`override=True` 允许文件覆盖同名变量。`PORT=8000` 和 `DEBUG=False` 读出来仍是字符串。
`bool("False")` 为真，见[[布尔值与整数#字符串转成布尔值|非空字符串的真值]]。

## 加载哪一份文件

指定文件用 `load_dotenv(dotenv_path=".env.prod")`。
相对路径从[[路径与工作目录|进程工作目录]]解释。省略路径且未传流时会自动查找，普通脚本通常从调用文件所在目录逐级向上找，交互窗口等会从工作目录开始。
找不到时通常返回 `False`，不能只靠这个返回值判断必填配置是否齐全。

原项目按 `Path(__file__).resolve().parents[2] / ".env"` 定位配置。先核对[[文件名与父路径|目录层数]]，再使用这个下标。下面改为由调用方传入具体路径，补上缺失检查，并避免把密钥放进配置对象的默认显示文本。

```python
from dataclasses import dataclass, field
from pathlib import Path


@dataclass
class ModelConfig:
    api_key: str = field(repr=False)
    base_url: str
    model: str


def load_model_config(env_file: Path) -> ModelConfig:
    load_dotenv(env_file, override=False)
    values = {}
    for name in ("API_KEY", "BASE_URL", "MODEL"):
        value = os.getenv(name)
        if not value:
            raise ValueError(f"缺少配置项 {name}")
        values[name.lower()] = value
    return ModelConfig(**values)
```

这段沿用上方的 `os` 和 `load_dotenv`。配置字段多时可以用单独的 `pydantic-settings` 做环境读取和校验。

[进程环境](https://docs.python.org/3.13/library/os.html#os.environ)
· [python-dotenv](https://pypi.org/project/python-dotenv/) · [查找起点的实现](https://github.com/theskumar/python-dotenv/blob/main/src/dotenv/main.py)
· [Windows setx](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/setx)
