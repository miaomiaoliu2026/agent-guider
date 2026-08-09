# 记忆与状态

没有记忆的 Agent 每次都像失忆——多轮对话和长任务都做不到。

## 两种记忆

- **短期记忆**：当前对话的历史消息，随会话存在。
- **长期记忆**：跨会话保留的知识，通常存入向量数据库。

```python
memory = []                 # 短期记忆
memory.append({"role": "user", "content": "你好"})
memory.append({"role": "assistant", "content": "你好！"})
```

> 实践建议：短期记忆控制长度（截断或摘要），长期记忆用检索增强（RAG）按需取回。
