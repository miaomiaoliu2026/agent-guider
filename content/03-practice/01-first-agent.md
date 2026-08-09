# 搭建第一个 Agent

把前面学的串起来，写一个能调用工具的 Agent。

## 完整骨架

```python
from openai import OpenAI

client = OpenAI()

def run_agent(messages, tools):
    while True:
        resp = client.chat.completions.create(
            model="gpt-4o-mini",
            messages=messages,
            tools=tools
        )
        msg = resp.choices[0].message
        if not msg.tool_calls:
            return msg.content          # 无需再调用工具，结束
        messages.append(msg)
        for call in msg.tool_calls:
            result = dispatch(call)    # 执行对应工具
            messages.append({
                "role": "tool",
                "tool_call_id": call.id,
                "content": result
            })
```

## 下一步

把这个骨架接入你自己的业务工具，它就成了一个真正能帮你干活的 Agent。

> 恭喜，你已经走完教程主线！后续可在 `content/` 继续扩展章节。
