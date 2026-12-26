---
aliases:
  - "httpx"
  - "AsyncClient"
  - "Timeout"
  - "ReadTimeout"
  - "PoolTimeout"
用途: 排错
cssclasses:
  - python-guide
---

# 设置 5 秒超时，为什么请求还能持续十分钟？

[[脚本与应用配置|← 脚本与应用配置]]　/　[[标准库网络接口|对照 urllib →]]

## 等不到的是哪一步

HTTPX 默认用 5 秒限制网络操作中的等待。原笔记里服务器每 4 秒发一小块数据，只要每次等下一块都没有超过 5 秒，持续十分钟也可能不触发 `ReadTimeout`。

| 设置 | 等待什么 | 对应异常 |
| --- | --- | --- |
| `pool` | 从连接池取得可用连接 | `PoolTimeout` |
| `connect` | 与目标建立连接 | `ConnectTimeout` |
| `write` | 发出一块请求体 | `WriteTimeout` |
| `read` | 收到下一块响应数据 | `ReadTimeout` |

大文件上传慢先查 `write`，等待模型首个输出查 `read`，高并发下还没拿到连接就失败查 `pool`。池等待发生在本地，延长响应读取时间帮不上忙。

## 核对实际传给请求的配置

单个数值如 `timeout=10.0` 同时指定四项。传 `None` 关闭相应限制，可能一直等下去。
要分别设置，传一个默认值再覆盖个别项，或者把四项都写全。下面用 HTTPX 0.28.1 的模拟传输层检查配置，不会发出网络请求。

```python
import httpx


def inspect_timeout(request):
    return httpx.Response(200, json=request.extensions["timeout"])


limits = httpx.Timeout(5.0, connect=3.0, read=60.0)
with httpx.Client(
    base_url="https://example.com",
    transport=httpx.MockTransport(inspect_timeout),
    timeout=limits,
) as client:
    chat = client.post("/v1/chat", json={"prompt": "hello"}).json()
    health = client.get("/health", timeout=2.0).json()
    assert chat == {"connect": 3.0, "read": 60.0, "write": 5.0, "pool": 5.0}
    assert set(health.values()) == {2.0}
```

`health` 只覆盖一次请求。这个实验检查参数传递，不模拟真实慢连接。`time.monotonic()` 能量出总耗时，单独调用它无法中断阻塞。
异步代码需要总时限时，可把等待过程放进 Python 3.11 起提供的 `asyncio.timeout`，还要考虑取消与清理耗时。

## 同步和异步接口

原笔记把 Requests、aiohttp、HTTPX 放在一起比较。
Requests 主要提供同步调用，默认没有请求超时。aiohttp 的 `ClientSession` 面向异步程序，有独立的总时限与分阶段设置。
HTTPX 用 `Client` 和 `AsyncClient` 区分调用方式。
`AsyncClient` 可以交给 `async with` 管理，也可以显式调用 `await client.aclose()`。发送请求用 `await`。[[异步上下文与提前关闭#流式读取和两层关闭|流式读取实验]]会依次关闭响应与客户端。见[异步客户端的关闭方式](https://www.python-httpx.org/async/#opening-and-closing-clients)。

HTTPX 提供类型注解、WSGI 和 ASGI 传输层，适合在进程内测试。原页还从 FastAPI 测试客户端和模型 SDK 追到 HTTPX。具体项目要看实际安装的版本和传输配置。

在目标环境安装普通版用 `python -m pip install httpx`。
HTTP/2 的可选依赖用 `python -m pip install "httpx[http2]"`，
还要在客户端设置 `http2=True`，最终协议取决于协商结果。若项目直接用到它，记得核对[[依赖快照与项目声明#哪些依赖需要主动声明|直接依赖]]。

[HTTPX 超时](https://www.python-httpx.org/advanced/timeouts/) · [传输层](https://www.python-httpx.org/advanced/transports/)
· [HTTP/2](https://www.python-httpx.org/http2/) · [Requests](https://requests.readthedocs.io/en/latest/user/quickstart/#timeouts)
· [aiohttp](https://docs.aiohttp.org/en/stable/client_reference.html) · [异步超时](https://docs.python.org/3.13/library/asyncio-task.html#asyncio.timeout)
