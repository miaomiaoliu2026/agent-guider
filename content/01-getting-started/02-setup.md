# 环境准备

只需 Python 3.10+，无需复杂构建工具。

## 安装依赖

```bash
pip install openai
```

## 配置密钥

把 API Key 写入环境变量，**不要硬编码到代码里**：

```bash
export OPENAI_API_KEY="sk-..."
```

> 注意：本教程站点本身不依赖任何密钥，密钥只用于你本地运行示例 Agent。

## 目录约定

教程内容都在 `content/` 下，菜单由根目录的 `sidebar.json` 管理。新增一篇文章 = 放一个 `.md` + 在 `sidebar.json` 加一条。
