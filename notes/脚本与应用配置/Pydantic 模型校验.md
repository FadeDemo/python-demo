---
aliases:
  - "BaseModel"
  - "Field"
  - "StrictInt"
  - "field_validator"
  - "model_validator"
  - "pydantic-settings"
用途: 实验
cssclasses:
  - python-guide
---

# 外部 JSON 传来的 "101" 能当整数吗？

[[脚本与应用配置|← 脚本与应用配置]]　/　[[HTTPX 请求与超时|从接口获取数据 →]]

## 默认转换和严格校验

原图的用户记录带有字符串编号、邮箱、注册时间和标签。
以下用 Pydantic 2 演示，先让邮箱使用普通字符串，以便只装了基础包也能运行。日期沿用原图的 ISO 写法。

```python
from datetime import datetime

from pydantic import BaseModel, Field, ValidationError


class User(BaseModel):
    id: int
    name: str = Field(min_length=2, max_length=50)
    email: str
    age: int | None = Field(default=None, ge=0, le=150)
    signup_ts: datetime | None = None
    tags: list[str] = Field(default_factory=list)


external_data = {
    "id": "101",
    "name": "Alice",
    "email": "alice@example.com",
    "signup_ts": "2026-05-01T12:30:00",
    "tags": ["admin", "python"],
}
user = User.model_validate(external_data)
assert user.id == 101 and user.age is None
assert user.signup_ts == datetime(2026, 5, 1, 12, 30)
try:
    User.model_validate(external_data, strict=True)
except ValidationError as exc:
    print([e["loc"] for e in exc.errors()])
```

这里给 `model_validate` 传的是 Python 字典。
严格模式下编号和时间都还处在字符串形式，错误位置分别是 `('id',)` 和 `('signup_ts',)`。
直接校验 JSON 文本时，部分类型的严格规则有所不同。只想限制编号，用 `StrictInt`。

原图用 `EmailStr` 校验邮箱，需额外的 `email-validator`，可由 `pydantic[email]` 提供。
把上面的 `email: str` 改为 `email: EmailStr` 前先确认已安装并导入该类型。普通字符串声明不会检查邮箱格式。

## 在哪里写约束

| 约定 | 写法 |
| --- | --- |
| 年龄允许为空，也允许省略 | `int \| None` 允许空值，`default=None` 允许省略 |
| 数字范围 | `gt`、`lt` 是开边界，`ge`、`le` 包含端点 |
| 长度、格式或外部名字 | `Field` 的 `min_length`、`max_length`、`pattern` 和 `alias` |
| 单个字段先清理空格 | `@field_validator("name", mode="before")`，先确认输入是字符串 |
| 两次输入是否一致 | `@model_validator(mode="after")` 比较多个字段，成功返回实例 |

跨语言约定可以共享[[JSON Schema 校验|JSON Schema]]。需要应用内的属性访问和转换时再构造模型。
配置来源涉及[[环境变量与 dotenv|配置文件和环境变量]]时，`pydantic-settings` 单独提供来源管理。

[模型](https://docs.pydantic.dev/latest/concepts/models/)
· [字段](https://docs.pydantic.dev/latest/concepts/fields/) · [严格模式](https://docs.pydantic.dev/latest/concepts/strict_mode/)
· [校验器](https://docs.pydantic.dev/latest/concepts/validators/) · [EmailStr](https://docs.pydantic.dev/latest/api/networks/#pydantic.networks.EmailStr)
· [配置来源](https://docs.pydantic.dev/latest/concepts/pydantic_settings/)
