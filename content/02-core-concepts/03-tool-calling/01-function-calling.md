# 函数调用

**函数调用（Function Calling）** 是让模型"声明想调用哪个函数、参数是什么"，由你的代码真正执行。

## 声明一个工具

```python
tools = [{
    "type": "function",
    "function": {
        "name": "get_weather",
        "description": "查询某城市天气",
        "parameters": {
            "type": "object",
            "properties": {
                "city": {"type": "string", "description": "城市名"}
            },
            "required": ["city"]
        }
    }
}]
```

## 模型返回调用意图

模型不会自己执行，只返回结构化意图：

```json
{ "name": "get_weather", "arguments": "{ \"city\": \"北京\" }" }
```

你的代码解析后真正调用 `get_weather("北京")`，再把结果回传给模型。
