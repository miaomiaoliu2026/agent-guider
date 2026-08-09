# 自定义工具

除了现成的函数，你可以把任何能力封装成工具交给 Agent。

## 封装原则

1. 名字清晰、描述准确（模型靠描述决定是否调用）
2. 参数用 JSON Schema 约束
3. 函数体是纯执行，不掺推理

```python
def search_web(query: str) -> str:
    """调用搜索引擎，返回前 3 条结果摘要。"""
    results = do_search(query)
    return "\n".join(results[:3])
```

## 注册到 Agent

```python
agent.register_tool({
    "name": "search_web",
    "description": "联网搜索资料",
    "parameters": {...},
    "handler": search_web
})
```

> 小技巧：工具描述写得越具体，模型误调用的概率越低。
