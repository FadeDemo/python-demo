---
aliases:
  - "护盾"
  - "asyncio.shield"
  - "取消传播"
用途: 实验
cssclasses:
  - python-guide
---

# 外层等不及了，内层任务还在吗？

[[异步与线程|← 异步与线程]]　/　[[并发任务与结果顺序|管理一批任务 →]]

## 对同一个等待做两次实验

```python
import asyncio


async def trial(protect):
    ready = asyncio.Event()
    finish = asyncio.Event()

    async def save():
        ready.set()
        await finish.wait()
        return "写入成功"

    task = asyncio.create_task(save())
    await ready.wait()
    try:
        async with asyncio.timeout(0.01):
            await (asyncio.shield(task) if protect else task)
    except TimeoutError:
        print(protect, task.done(), task.cancelled())
    finish.set()
    if protect:
        assert await task == "写入成功"
    else:
        assert task.cancelled()


async def main():
    await trial(False)
    await trial(True)


asyncio.run(main())
```

| 包裹 shield | 外层收到 | 此时内部 done | 此时内部 cancelled |
| --- | --- | --- | --- |
| 否 | `TimeoutError` | 真 | 真 |
| 是 | `TimeoutError` | 假 | 假 |

外层的取消仍会结束这一次等待。`shield` 只隔开沿着这条等待关系传向内部任务的取消。直接调用 `task.cancel()`、任务本身出错或运行环境关闭，仍会影响内层任务。

## 谁负责拿到最后结果

原例用外层一秒、写入三秒说明差异。这里用两个事件固定先后次序，不依赖机器快慢。调用者始终保存 `task` 的强引用，并在超时之后再次等待它，才能知道写入结果。
如果是普通读取，通常可以随调用方一起取消。对于已开始的持久化操作，还要设计失败恢复和结果核对，不能只靠 `shield` 保证事务完成。

[防止等待者取消内部任务](https://docs.python.org/3.13/library/asyncio-task.html#shielding-from-cancellation)
